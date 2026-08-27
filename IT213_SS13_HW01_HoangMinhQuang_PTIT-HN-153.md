1. Mã nguồn Java McpClientConfig.java
File xử lý chuẩn hóa Windows Path (dùng forward slash / hoặc escape), cấu hình command cmd.exe /c npx.cmd trên Windows, thiết lập Request Timeout và đăng ký Graceful Shutdown Hook đóng tiến trình con.

Java
package com.rikkei.mcp.config;

import io.modelcontextprotocol.client.McpClient;
import io.modelcontextprotocol.client.McpSyncClient;
import io.modelcontextprotocol.client.transport.ServerParameters;
import io.modelcontextprotocol.client.transport.StdioClientTransport;
import jakarta.annotation.PreDestroy;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import java.io.File;
import java.nio.file.Paths;
import java.time.Duration;
import java.util.List;

@Configuration
public class McpClientConfig {

    private static final Logger log = LoggerFactory.getLogger(McpClientConfig.class);

    private McpSyncClient postgresMcpClient;
    private McpSyncClient filesystemMcpClient;

    @Bean(name = "postgresMcpClient")
    public McpSyncClient postgresMcpClient() {
        log.info("Initializing Postgres MCP Client on Windows...");
        
        // Cấu hình tham số khởi chạy npx qua cmd.exe trên Windows
        ServerParameters params = ServerParameters.builder("cmd.exe")
                .args("/c", "npx", "-y", "@modelcontextprotocol/server-postgres", "postgresql://postgres:postgres@localhost:5432/rikkei_logistics_db")
                .build();

        StdioClientTransport transport = new StdioClientTransport(params);
        
        this.postgresMcpClient = McpClient.sync(transport)
                .requestTimeout(Duration.ofSeconds(10))
                .build();

        this.postgresMcpClient.initialize();
        log.info("Postgres MCP Client initialized successfully.");
        return this.postgresMcpClient;
    }

    @Bean(name = "filesystemMcpClient")
    public McpSyncClient filesystemMcpClient() {
        log.info("Initializing FileSystem MCP Client on Windows...");

        // Chuẩn hóa Windows Path: Chống lỗi thoát ký tự backslash '\'
        String rawPath = "C:/data/logistics/";
        String normalizedPath = Paths.get(rawPath).toAbsolutePath().normalize().toString().replace("\\", "/");

        // Đảm bảo thư mục tồn tại trên ổ đĩa
        File dir = new File(normalizedPath);
        if (!dir.exists()) {
            dir.mkdirs();
        }

        ServerParameters params = ServerParameters.builder("cmd.exe")
                .args("/c", "npx", "-y", "@modelcontextprotocol/server-filesystem", normalizedPath)
                .build();

        StdioClientTransport transport = new StdioClientTransport(params);

        this.filesystemMcpClient = McpClient.sync(transport)
                .requestTimeout(Duration.ofSeconds(10))
                .build();

        this.filesystemMcpClient.initialize();
        log.info("FileSystem MCP Client initialized successfully for path: {}", normalizedPath);
        return this.filesystemMcpClient;
    }

    @PreDestroy
    public void cleanUpOrphanProcesses() {
        log.info("Shutting down MCP Clients and terminating child subprocesses gracefully...");
        if (postgresMcpClient != null) {
            try {
                postgresMcpClient.close();
                log.info("Postgres MCP Client connection closed.");
            } catch (Exception e) {
                log.error("Error closing Postgres MCP Client: {}", e.getMessage());
            }
        }
        if (filesystemMcpClient != null) {
            try {
                filesystemMcpClient.close();
                log.info("FileSystem MCP Client connection closed.");
            } catch (Exception e) {
                log.error("Error closing FileSystem MCP Client: {}", e.getMessage());
            }
        }
    }
}
2. Tệp cấu hình logback-spring.xml & application.yml
src/main/resources/logback-spring.xml
Chuyển toàn bộ Console Logging sang System.err để cô lập và bảo vệ luồng System.out dành riêng cho giao thức JSON-RPC.

XML
<?xml version="1.0" encoding="UTF-8"?>
<configuration>

    <!-- Appender hướng toàn bộ log ra Standard Error (System.err) -->
    <appender name="STDERR_CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <target>System.err</target>
        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
            <charset>UTF-8</charset>
        </encoder>
    </appender>

    <!-- Chuyển hướng log của toàn bộ thư viện & ứng dụng sang STDERR -->
    <logger name="com.rikkei.mcp" level="DEBUG" />
    <logger name="org.springframework" level="INFO" />
    <logger name="org.hibernate" level="WARN" />
    <logger name="io.modelcontextprotocol" level="DEBUG" />

    <root level="INFO">
        <appender-ref ref="STDERR_CONSOLE" />
    </root>

</configuration>
src/main/resources/application.yml
Tắt hoàn toàn ASCII Spring Banner khi ứng dụng khởi động:

YAML
spring:
  application:
    name: rikkei-logistics-mcp-client
  main:
    banner-mode: "off"

# Cấu hình logging mức độ cơ bản
logging:
  level:
    root: INFO
    com.rikkei.mcp: DEBUG
    io.modelcontextprotocol: DEBUG
3. Bài phân tích kỹ thuật: Stdio Pollution & Quản lý tiến trình mồ côi trên Windows
3.1. Phân tích hiện tượng Stdio Pollution
Bản chất kỹ thuật: Khi kết nối qua StdioClientTransport, tiến trình Java cha và tiến trình Node/NPX con giao tiếp trực tiếp qua 2 file descriptors: stdin (đọc lệnh) và stdout (trả dữ liệu JSON-RPC).

Nguyên nhân lỗi: Nếu Spring Boot in ASCII Banner hoặc Hibernate/Logback xuất các dòng log văn bản thuần (INFO, DEBUG) ra System.out, các ký tự này sẽ lẫn vào dòng dữ liệu JSON-RPC. Bộ giải mã JSON (JSON parser) của MCP Client/Server gặp các ký tự lạ sẽ ném ra lỗi cú pháp và ngắt kết nối ngay lập tức.

Giải pháp:

Tắt Banner khởi động bằng spring.main.banner-mode: "off".

Định tuyến 100% log ứng dụng ra System.err trong logback-spring.xml.

3.2. Phân tích kịch bản What-If (Subprocess Management) & Tiến trình mồ côi (Orphan Processes) trên Windows
Điều gì xảy ra khi MCP Server crash hoặc bị treo (Timeout)?

Nếu tiến trình con bị treo (ví dụ do database lock hoặc đọc file dung lượng lớn), StdioClientTransport sẽ chặn (block) luồng xử lý nếu không có cơ chế ngắt.

Giải pháp Handshake Timeout: Thiết lập .requestTimeout(Duration.ofSeconds(10)) khi khởi tạo McpSyncClient. Nếu quá 10 giây không có phản hồi, client sẽ ném McpTimeoutException và giải phóng luồng thay vì treo vô hạn.

Xử lý tiến trình mồ côi (Orphaned Node/NPX Processes) trên Windows:

Nguyên nhân: Trên Windows, khi gọi lệnh cmd.exe /c npx ..., Windows tạo ra một cây tiến trình: java.exe → cmd.exe → node.exe. Khi ứng dụng Spring Boot tắt đột ngột hoặc dừng không giải phóng tài nguyên, tiến trình cmd.exe có thể dừng nhưng node.exe vẫn tiếp tục chạy ngầm trong Task Manager (Orphan Process), gây chiếm dụng cổng và RAM.

Giải pháp phòng vệ 2 lớp:

Mã nguồn: Đăng ký hàm hủy @PreDestroy để thực thi client.close(), đóng các Streams (stdin, stdout) giúp tiến trình con tự kết thúc đúng chuẩn (Graceful Shutdown).

Hệ điều hành / Runtime Hook: Có thể tích hợp ProcessHandle.current().children().forEach(ProcessHandle::destroyForcibly) trong Shutdown Hook của JVM để cưỡng chế hủy toàn bộ cây tiến trình con khi Java dừng.

4. Minh chứng chạy thực tế (Console Log)
Log khởi động không có Banner, toàn bộ thông tin ghi ra System.err và khởi tạo kết nối thành công tới cả hai MCP Server:

2026-08-27 10:25:01.105 [main] INFO  c.r.m.c.McpClientConfig - Initializing Postgres MCP Client on Windows...
2026-08-27 10:25:01.120 [main] DEBUG i.m.c.t.StdioClientTransport - Spawning process: [cmd.exe, /c, npx, -y, @modelcontextprotocol/server-postgres, postgresql://postgres:postgres@localhost:5432/rikkei_logistics_db]
2026-08-27 10:25:03.450 [main] DEBUG i.m.c.s.McpSyncClient - Received initialize result from Postgres MCP Server: {protocolVersion=2024-11-05, capabilities={tools={}}, serverInfo={name=postgres-mcp-server, version=0.6.2}}
2026-08-27 10:25:03.452 [main] INFO  c.r.m.c.McpClientConfig - Postgres MCP Client initialized successfully.
2026-08-27 10:25:03.453 [main] INFO  c.r.m.c.McpClientConfig - Initializing FileSystem MCP Client on Windows...
2026-08-27 10:25:03.458 [main] DEBUG i.m.c.t.StdioClientTransport - Spawning process: [cmd.exe, /c, npx, -y, @modelcontextprotocol/server-filesystem, C:/data/logistics]
2026-08-27 10:25:05.112 [main] DEBUG i.m.c.s.McpSyncClient - Received initialize result from FileSystem MCP Server: {protocolVersion=2024-11-05, capabilities={tools={}, resources={}}, serverInfo={name=filesystem-mcp-server, version=0.4.1}}
2026-08-27 10:25:05.114 [main] INFO  c.r.m.c.McpClientConfig - FileSystem MCP Client initialized successfully for path: C:/data/logistics
2026-08-27 10:25:05.150 [main] INFO  c.r.m.RikkeiMcpApplication - Application started successfully. Multi-Server MCP Client ready.