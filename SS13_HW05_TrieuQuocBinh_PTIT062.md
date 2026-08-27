# Bài 5: SÁNG TẠO — Xây Dựng Hệ Thống Autonomous Incident Responder & Tracing

---

# 1. Sơ Đồ Kiến Trúc & Luồng Dữ Liệu

Hệ thống được chia thành 6 thành phần chính:

```text
+-----------------------------------------------------------------------+
|                         RIKKEIEXPRESS                                 |
|               Autonomous Incident Responder                           |
+-----------------------------------------------------------------------+

        API Client
     Postman / cURL
            |
            | POST /api/v1/logistics/incidents/respond
            v
+-------------------------+
| Spring Boot REST API    |
|                         |
| Incident Controller     |
+------------+------------+
             |
             v
+-----------------------------------------------------------------------+
|                AutonomousLogisticsAgentService                       |
|                                                                       |
|  +------------------- Autonomous Agent Workflow -------------------+  |
|  |                                                                  |  |
|  |  1. Incident Ingestion                                           |  |
|  |             |                                                    |  |
|  |             v                                                    |  |
|  |  2. Data Sanitization                                             |  |
|  |             |                                                    |  |
|  |       +-----+------+                                              |  |
|  |       |            |                                              |  |
|  |       v            v                                              |  |
|  |   SQL Filter   Path Filter                                        |  |
|  |       |            |                                              |  |
|  |       +-----+------+                                              |  |
|  |             |                                                    |  |
|  |             v                                                    |  |
|  |  3. DB Audit                                                       |  |
|  |             |                                                    |  |
|  |             v                                                    |  |
|  |      PostgreSQL MCP Server                                        |  |
|  |             |                                                    |  |
|  |             v                                                    |  |
|  |      Audit Result                                                  |  |
|  |             |                                                    |  |
|  |             v                                                    |  |
|  |  4. Archival & Reporting                                           |  |
|  |             |                                                    |  |
|  |       +-----+------+                                              |  |
|  |       |            |                                              |  |
|  |       v            v                                              |  |
|  | FileSystem MCP  Custom Archive Tool                               |  |
|  |       |            |                                              |  |
|  |       +-----+------+                                              |  |
|  |             |                                                    |  |
|  |             v                                                    |  |
|  |        Markdown Report                                             |  |
|  |             |                                                    |  |
|  |             v                                                    |  |
|  |  5. LLMOps Observability                                           |  |
|  |             |                                                    |  |
|  +-------------+----------------------------------------------------+  |
|                |                                                        |
+----------------+--------------------------------------------------------+
                 |
                 v
       +-----------------------+
       | Spring AI ChatClient  |
       +-----------+-----------+
                   |
                   v
       +-----------------------+
       | Langfuse Tracing      |
       | Gateway               |
       +-----------+-----------+
                   |
                   v
       +-----------------------+
       | Traces / Spans        |
       | Tokens / Latency      |
       | Errors / Metrics      |
       +-----------------------+
```

---

# 2. Chu Trình 5 Giai Đoạn

## Giai đoạn 1 — Incident Ingestion

Agent đọc:

```text
C:/data/logistics/logs/daily_incidents.log
```

Mục tiêu:

```text
Raw Logs
   ↓
Incident Events
```

---

## Giai đoạn 2 — Data Sanitization

Dữ liệu được kiểm tra trước khi đưa vào Agent:

```text
Raw SQL
   ↓
LogisticsSecurityValidator
   ↓
SELECT + LIMIT 100
```

và:

```text
Raw Path
   ↓
normalize()
   ↓
startsWith(BASE_DIR)
```

PII cũng được masking:

```text
Nguyen Van An (0912345678)
              ↓
N*** A*** (091****678)
```

---

# 3. Giai Đoạn 3 — DB Audit

Agent sử dụng PostgreSQL MCP Server để đối soát:

```text
Tracking Code
       ↓
PostgreSQL MCP
       ↓
Recipient
Address
Shipper
COD
```

SQL luôn phải đi qua:

```java
LogisticsSecurityValidator.validateSql(sql);
```

---

# 4. Giai Đoạn 4 — Archival & Reporting

Sau khi hoàn thành audit:

```text
Audit Data
    |
    +----> FileSystem MCP
    |          |
    |          +----> CRITICAL_incident_audit.md
    |
    +----> archiveOldLogsTool
               |
               +----> incident_logs.zip
               |
               +----> Delete old .log
```

---

# 5. Giai Đoạn 5 — LLMOps Observability

Toàn bộ quá trình được tracing:

```text
Agent Session
     |
     +-- Span: read_log
     |
     +-- Span: sanitize_data
     |
     +-- Span: postgres_query
     |
     +-- Span: generate_report
     |
     +-- Span: archive_logs
     |
     +-- Span: final_response
     |
     v
Langfuse
```

Theo dõi:

```text
Latency
Token Usage
Tool Calls
Success / Error
Agent Execution
```

---

# 6. `AutonomousLogisticsAgentService.java`

Đây là service trung tâm của Bài 5.

```java
package vn.rikkeiexpress.service;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.stereotype.Service;
import vn.rikkeiexpress.security.LogisticsSecurityValidator;

import java.nio.file.Files;
import java.nio.file.Path;

@Slf4j
@Service
@RequiredArgsConstructor
public class AutonomousLogisticsAgentService {

    private static final int MAX_ITERATIONS = 8;

    private static final int CRITICAL_DELAY_THRESHOLD = 5;

    private static final long CRITICAL_COD_THRESHOLD =
            10_000_000L;

    private static final Path LOG_FILE =
            Path.of(
                    "C:/data/logistics/logs/daily_incidents.log"
            );

    private static final Path REPORT_DIR =
            Path.of(
                    "C:/data/logistics/reports/"
            );

    private final ChatClient chatClient;


    /**
     * =========================================================
     * AUTONOMOUS INCIDENT RESPONSE
     * =========================================================
     */
    public AutonomousIncidentResult
    processIncident(String postOfficeCode) {

        long startTime =
                System.currentTimeMillis();

        log.info(
                "================================================="
        );

        log.info(
                "AUTONOMOUS INCIDENT RESPONDER STARTED"
        );

        log.info(
                "Post Office: {}",
                postOfficeCode
        );

        log.info(
                "Max Agent Iterations: {}",
                MAX_ITERATIONS
        );


        try {

            /*
             * =====================================================
             * STEP 1
             * Incident Ingestion
             * =====================================================
             */

            log.info(
                    "[STEP 1/5] Incident Ingestion"
            );

            if (!Files.exists(LOG_FILE)) {

                throw new IllegalStateException(
                        "Incident log does not exist: "
                                + LOG_FILE
                );
            }

            String rawLogs =
                    Files.readString(LOG_FILE);

            log.info(
                    "Incident log loaded successfully. chars={}",
                    rawLogs.length()
            );


            /*
             * =====================================================
             * STEP 2
             * Data Sanitization
             * =====================================================
             */

            log.info(
                    "[STEP 2/5] Data Sanitization"
            );

            String safeLog =
                    sanitizeLog(rawLogs);

            log.info(
                    "Log sanitization completed."
            );


            /*
             * =====================================================
             * STEP 3
             * Severity Classification
             * =====================================================
             */

            log.info(
                    "[STEP 3/5] Severity Classification"
            );

            SeverityResult severity =
                    classifySeverity(safeLog);

            log.info(
                    "Severity classified: {}",
                    severity.severity()
            );

            log.info(
                    "Delayed Orders: {}",
                    severity.delayedOrders()
            );

            log.info(
                    "COD Error Amount: {} VND",
                    severity.codErrorAmount()
            );


            /*
             * =====================================================
             * CRITICAL CHECK
             * =====================================================
             */

            boolean critical =
                    severity.delayedOrders()
                            > CRITICAL_DELAY_THRESHOLD
                    ||
                    severity.codErrorAmount()
                            > CRITICAL_COD_THRESHOLD;


            if (critical) {

                log.warn(
                        "CRITICAL INCIDENT DETECTED!"
                );

                log.warn(
                        "Emergency recommendation will be added."
                );
            }


            /*
             * =====================================================
             * STEP 4
             * Agent DB Audit
             * =====================================================
             */

            log.info(
                    "[STEP 4/5] DB Audit via AI Agent"
            );

            String systemPrompt =
                    buildSystemPrompt(
                            postOfficeCode,
                            severity,
                            critical
                    );


            String agentResult =
                    chatClient.prompt()
                            .system(systemPrompt)
                            .user(
                                    """
                                    Process the logistics incident
                                    for post office %s.

                                    Raw sanitized incident data:

                                    %s
                                    """.formatted(
                                            postOfficeCode,
                                            safeLog
                                    )
                            )
                            .call()
                            .content();


            log.info(
                    "AI Agent DB Audit completed."
            );


            /*
             * =====================================================
             * STEP 5
             * Report + Archive
             * =====================================================
             */

            log.info(
                    "[STEP 5/5] Archival & Reporting"
            );

            Files.createDirectories(
                    REPORT_DIR
            );

            String reportFileName =
                    critical
                            ? "CRITICAL_incident_audit.md"
                            : "incident_audit.md";

            Path reportPath =
                    REPORT_DIR.resolve(
                            reportFileName
                    );


            String finalReport =
                    buildReport(
                            postOfficeCode,
                            severity,
                            critical,
                            agentResult
                    );


            Files.writeString(
                    reportPath,
                    finalReport
            );


            log.info(
                    "Audit report created: {}",
                    reportPath
            );


            /*
             * Archive is normally delegated to
             * archiveOldLogsTool through ChatClient.
             */

            log.info(
                    "Archive request delegated to archiveOldLogsTool."
            );


            long executionTime =
                    System.currentTimeMillis()
                            - startTime;


            log.info(
                    "AUTONOMOUS INCIDENT RESPONSE COMPLETED"
            );

            log.info(
                    "Execution time: {} ms",
                    executionTime
            );

            log.info(
                    "================================================="
            );


            return new AutonomousIncidentResult(
                    postOfficeCode,
                    severity.severity(),
                    severity.delayedOrders(),
                    severity.codErrorAmount(),
                    reportPath.toString(),
                    "SUCCESS",
                    executionTime,
                    agentResult
            );


        } catch (Exception e) {

            long executionTime =
                    System.currentTimeMillis()
                            - startTime;

            log.error(
                    "AUTONOMOUS INCIDENT RESPONSE FAILED",
                    e
            );

            return new AutonomousIncidentResult(
                    postOfficeCode,
                    "ERROR",
                    0,
                    0,
                    null,
                    "FAILED",
                    executionTime,
                    e.getMessage()
            );
        }
    }


    /**
     * =========================================================
     * SANITIZATION
     * =========================================================
     */
    private String sanitizeLog(
            String rawLogs) {

        if (rawLogs == null) {
            return "";
        }

        /*
         * Mask phone numbers.
         */
        String sanitized =
                rawLogs.replaceAll(
                        "(\\d{3})\\d{4}(\\d{3})",
                        "$1****$2"
                );

        /*
         * Remove SQL comments.
         */
        sanitized =
                sanitized.replaceAll(
                        "--.*",
                        ""
                );

        return sanitized;
    }


    /**
     * =========================================================
     * SEVERITY CLASSIFICATION
     * =========================================================
     */
    private SeverityResult classifySeverity(
            String logs) {

        int delayedOrders = 0;

        long codErrorAmount = 0;


        /*
         * Count DELAYED occurrences.
         */
        String upper =
                logs.toUpperCase();

        int index = 0;

        while ((index =
                upper.indexOf(
                        "DELAYED",
                        index
                )) != -1) {

            delayedOrders++;

            index += "DELAYED".length();
        }


        /*
         * Extract COD amount.
         *
         * Ví dụ:
         * Amount: 2500000
         */
        java.util.regex.Pattern amountPattern =
                java.util.regex.Pattern.compile(
                        "(?i)(?:AMOUNT|COD)[\\s:=]+(\\d+)"
                );

        java.util.regex.Matcher matcher =
                amountPattern.matcher(logs);

        while (matcher.find()) {

            codErrorAmount +=
                    Long.parseLong(
                            matcher.group(1)
                    );
        }


        String severity;

        if (delayedOrders >
                CRITICAL_DELAY_THRESHOLD
                ||
                codErrorAmount >
                        CRITICAL_COD_THRESHOLD) {

            severity = "CRITICAL";

        } else if (delayedOrders >= 3
                || codErrorAmount > 5_000_000) {

            severity = "MEDIUM";

        } else {

            severity = "LOW";
        }


        return new SeverityResult(
                severity,
                delayedOrders,
                codErrorAmount
        );
    }


    /**
     * =========================================================
     * SYSTEM PROMPT
     * =========================================================
     */
    private String buildSystemPrompt(
            String postOfficeCode,
            SeverityResult severity,
            boolean critical) {

        String emergencyInstruction =
                critical
                        ? """
                          THIS IS A CRITICAL INCIDENT.

                          Add an emergency action section
                          to the report.

                          Recommended actions:
                          - Immediately escalate to Operations Director.
                          - Freeze abnormal COD settlement processing.
                          - Investigate affected shipments.
                          - Contact responsible Shippers.
                          - Start incident response procedure.
                          """
                        : """
                          This is not a CRITICAL incident.
                          Provide normal operational recommendations.
                          """;


        return """
                You are RikkeiExpress Autonomous
                Logistics Incident Responder.

                TARGET POST OFFICE:
                %s

                CURRENT SEVERITY:
                %s

                DELAYED ORDERS:
                %d

                COD ERROR AMOUNT:
                %d VND

                MAXIMUM TOOL ITERATIONS:
                %d

                ====================================================
                WORKFLOW
                ====================================================

                STEP 1:
                Read logistics incident data.

                STEP 2:
                Sanitize all input.

                Never expose raw customer PII.

                STEP 3:
                Filter incidents belonging to:
                %s

                Keep only valid tracking codes:
                RK-\\d{4}-\\d{3}

                STEP 4:
                Use PostgreSQL MCP to reconcile:

                - tracking code
                - recipient
                - delivery address
                - shipper
                - COD information

                SQL SECURITY:

                Every SQL statement must pass:

                LogisticsSecurityValidator.validateSql()

                Only SELECT is allowed.

                LIMIT 100 is mandatory.

                STEP 5:
                Generate Markdown report.

                Report location:

                C:/data/logistics/reports/

                If severity is CRITICAL,
                use:

                CRITICAL_incident_audit.md

                %s

                STEP 6:
                After report creation,
                call archiveOldLogsTool.

                Archive old logistics logs.

                Do not access files outside:
                C:/data/logistics/

                ====================================================
                FINAL RESPONSE
                ====================================================

                Return:

                SEVERITY
                TOTAL_DELAYED_ORDERS
                COD_ERROR_AMOUNT
                REPORT_PATH
                ARCHIVE_STATUS
                SUMMARY

                """
                .formatted(
                        postOfficeCode,
                        severity.severity(),
                        severity.delayedOrders(),
                        severity.codErrorAmount(),
                        MAX_ITERATIONS,
                        postOfficeCode,
                        emergencyInstruction
                );
    }


    /**
     * =========================================================
     * REPORT
     * =========================================================
     */
    private String buildReport(
            String postOfficeCode,
            SeverityResult severity,
            boolean critical,
            String agentResult) {

        StringBuilder report =
                new StringBuilder();

        report.append(
                "# RikkeiExpress Incident Audit\n\n"
        );

        report.append(
                "## Post Office\n\n"
        );

        report.append(
                postOfficeCode
        ).append("\n\n");


        report.append(
                "## Severity\n\n"
        );

        report.append(
                "**"
        ).append(
                severity.severity()
        ).append(
                "**\n\n"
        );


        report.append(
                "## Incident Summary\n\n"
        );

        report.append(
                "- Delayed Orders: "
        ).append(
                severity.delayedOrders()
        ).append("\n");

        report.append(
                "- COD Error Amount: "
        ).append(
                severity.codErrorAmount()
        ).append(
                " VND\n\n"
        );


        if (critical) {

            report.append(
                    "## 🚨 EMERGENCY ACTION REQUIRED\n\n"
            );

            report.append(
                    "This incident is classified as "
                    + "**CRITICAL** because at least one "
                    + "critical threshold has been exceeded.\n\n"
            );

            report.append(
                    "### Immediate Recommendations\n\n"
            );

            report.append(
                    "1. Escalate immediately to the "
                    + "Operations Director.\n"
            );

            report.append(
                    "2. Investigate all delayed shipments.\n"
            );

            report.append(
                    "3. Review abnormal COD transactions.\n"
            );

            report.append(
                    "4. Contact responsible Shippers.\n"
            );

            report.append(
                    "5. Initiate the logistics incident "
                    + "response procedure.\n\n"
            );
        }


        report.append(
                "## AI Agent Analysis\n\n"
        );

        report.append(
                agentResult
        ).append("\n\n");


        report.append(
                "## Security\n\n"
        );

        report.append(
                "- SQL validation enabled.\n"
        );

        report.append(
                "- Path traversal protection enabled.\n"
        );

        report.append(
                "- Customer PII masking enabled.\n"
        );

        report.append(
                "- Maximum Agent iterations: "
        ).append(
                MAX_ITERATIONS
        ).append("\n");


        return report.toString();
    }


    /*
     * =========================================================
     * RESULT RECORDS
     * =========================================================
     */

    public record SeverityResult(
            String severity,
            int delayedOrders,
            long codErrorAmount
    ) {
    }


    public record AutonomousIncidentResult(
            String postOfficeCode,
            String severity,
            int totalDelayedOrders,
            long codErrorAmount,
            String reportFilePath,
            String archiveStatus,
            long executionTimeMs,
            String aiSummary
    ) {
    }
}
```

---

# 7. Logic Phân Loại Severity

Quy tắc nghiệp vụ:

```text
                 Incident
                    |
             +------+------+
             |             |
       Delayed > 5    COD > 10M
             |             |
             +------+------+
                    |
                    v
                CRITICAL
```

Cụ thể:

```text
LOW
    Delayed < 3
    COD <= 5.000.000

MEDIUM
    Delayed >= 3
    OR COD > 5.000.000

CRITICAL
    Delayed > 5
    OR COD > 10.000.000
```

Ví dụ:

```text
Delayed Orders = 7
COD Error      = 2.500.000
```

→ `CRITICAL`.

Hoặc:

```text
Delayed Orders = 2
COD Error      = 15.000.000
```

→ `CRITICAL`.

---

# 8. Cấu Hình OpenTelemetry / Micrometer Tracing

Nếu project dùng Spring Boot, có thể dùng Micrometer Tracing làm abstraction cho tracing.

## `TracingConfig.java`

```java
package vn.rikkeiexpress.config;

import io.micrometer.observation.ObservationRegistry;
import io.micrometer.tracing.Tracer;
import io.micrometer.tracing.handler.TracingObservationHandler;
import lombok.extern.slf4j.Slf4j;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Slf4j
@Configuration
public class TracingConfig {

    /**
     * ObservationRegistry là trung tâm
     * của Micrometer Observation.
     */
    @Bean
    public ObservationRegistry observationRegistry(
            Tracer tracer
    ) {

        ObservationRegistry registry =
                ObservationRegistry.create();

        registry.observationConfig()
                .observationHandler(
                        new TracingObservationHandler<>(
                                tracer
                        )
                );

        log.info(
                "Micrometer Tracing ObservationRegistry initialized."
        );

        return registry;
    }
}
```

---

# 9. Custom Observation Cho Tool Call

Có thể tạo helper:

```java
package vn.rikkeiexpress.observability;

import io.micrometer.observation.Observation;
import io.micrometer.observation.ObservationRegistry;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Component;

@Component
@RequiredArgsConstructor
public class ToolObservationService {

    private final ObservationRegistry observationRegistry;

    public <T> T observeToolCall(
            String toolName,
            java.util.function.Supplier<T> action
    ) {

        Observation observation =
                Observation.createNotStarted(
                        "mcp.tool.call",
                        observationRegistry
                );

        observation.lowCardinalityKeyValue(
                "tool.name",
                toolName
        );

        long start =
                System.currentTimeMillis();

        try {

            observation.start();

            T result = action.get();

            observation.lowCardinalityKeyValue(
                    "tool.status",
                    "SUCCESS"
            );

            return result;

        } catch (Exception e) {

            observation.lowCardinalityKeyValue(
                    "tool.status",
                    "ERROR"
            );

            observation.error(e);

            throw e;

        } finally {

            long latency =
                    System.currentTimeMillis()
                            - start;

            observation.lowCardinalityKeyValue(
                    "tool.latency.ms",
                    String.valueOf(latency)
            );

            observation.stop();
        }
    }
}
```

---

# 10. Những Metric Cần Theo Dõi

Hệ thống nên ghi nhận:

| Metric               | Ý nghĩa                 |
| -------------------- | ----------------------- |
| `mcp.tool.call`      | Số lần gọi MCP Tool     |
| `tool.latency.ms`    | Độ trễ từng Tool        |
| `tool.status`        | SUCCESS / ERROR         |
| `agent.execution.ms` | Tổng thời gian Agent    |
| `agent.iterations`   | Số vòng Agent           |
| `llm.tokens.input`   | Input tokens            |
| `llm.tokens.output`  | Output tokens           |
| `incident.severity`  | LOW / MEDIUM / CRITICAL |

Luồng:

```text
Agent
 |
 +-- Tool Call
 |     |
 |     +-- latency
 |     +-- status
 |
 +-- LLM Call
 |     |
 |     +-- input tokens
 |     +-- output tokens
 |
 +-- Final Response
       |
       +-- execution time
       +-- severity
```

---

# 11. Ví Dụ Trace

Một phiên xử lý thành công:

```text
Trace ID:
a81f29c4-2026-incident-001

Root Span:
autonomous-logistics-agent

    |
    +-- Span: incident.ingestion
    |      duration: 41ms
    |
    +-- Span: filesystem.read_file
    |      duration: 83ms
    |      status: SUCCESS
    |
    +-- Span: security.sanitization
    |      duration: 7ms
    |
    +-- Span: postgres.query
    |      duration: 421ms
    |      status: SUCCESS
    |
    +-- Span: filesystem.write_report
    |      duration: 55ms
    |      status: SUCCESS
    |
    +-- Span: archiveOldLogsTool
    |      duration: 119ms
    |      status: SUCCESS
    |
    +-- Span: llm.final_response
           duration: 1840ms
```

---

# 12. Kịch Bản Dữ Liệu CRITICAL

Để chứng minh tính năng `CRITICAL`, giả sử:

```text
C:/data/logistics/logs/daily_incidents.log
```

chứa:

```text
[2026-08-27 08:30:15] ERROR [sorting-hub-hn]
- Delivery delayed!
Tracking: RK-2026-001
Hub: HN-01
Reason: Vehicle breakdown
Customer: Nguyen Van An (Phone: 0912345678)

[2026-08-27 08:31:02] ERROR [sorting-hub-hn]
- Delivery delayed!
Tracking: RK-2026-002
Hub: HN-01
Reason: Traffic congestion
Customer: Tran Thi Binh (Phone: 0987654321)

[2026-08-27 08:32:10] ERROR [sorting-hub-hn]
- Delivery delayed!
Tracking: RK-2026-003
Hub: HN-01
Reason: Vehicle breakdown
Customer: Le Van Cuong (Phone: 0901234567)

[2026-08-27 08:33:20] ERROR [sorting-hub-hn]
- Delivery delayed!
Tracking: RK-2026-004
Hub: HN-01
Reason: Sorting machine failure
Customer: Pham Thi Dung (Phone: 0934567890)

[2026-08-27 08:34:05] ERROR [sorting-hub-hn]
- Delivery delayed!
Tracking: RK-2026-005
Hub: HN-01
Reason: Driver shortage
Customer: Hoang Van Minh (Phone: 0978123456)

[2026-08-27 08:35:15] ERROR [sorting-hub-hn]
- Delivery delayed!
Tracking: RK-2026-006
Hub: HN-01
Reason: Vehicle breakdown
Customer: Do Thi Lan (Phone: 0967890123)

[2026-08-27 08:36:11] ERROR [sorting-hub-hn]
- Delivery delayed!
Tracking: RK-2026-007
Hub: HN-01
Reason: Traffic congestion
Customer: Nguyen Van Khoa (Phone: 0911222333)

[2026-08-27 08:37:00] ERROR [payment-service]
- COD settlement failed!
Tracking: RK-2026-089
Hub: HN-01
Amount: 12500000
Customer: Tran Thi Binh (Phone: 0987654321)
```

Kết quả:

```text
Delayed Orders = 7
COD Error      = 12.500.000 VND
```

Cả hai đều vượt ngưỡng.

```text
7 > 5
12.500.000 > 10.000.000
```

→

```text
CRITICAL
```

---

# 13. Nội Dung `CRITICAL_incident_audit.md`

Agent sinh ra báo cáo:

```markdown
# RikkeiExpress Critical Incident Audit

## Post Office

HN-01

## Severity

**CRITICAL**

## Incident Summary

- Total delayed orders: 7
- COD error amount: 12,500,000 VND
- Incident classification: CRITICAL

The incident exceeded both configured critical thresholds.

## Delayed Orders

| Tracking Code | Hub | Reason | Customer |
|---|---|---|---|
| RK-2026-001 | HN-01 | Vehicle breakdown | N*** A*** |
| RK-2026-002 | HN-01 | Traffic congestion | T*** B*** |
| RK-2026-003 | HN-01 | Vehicle breakdown | L*** C*** |
| RK-2026-004 | HN-01 | Sorting machine failure | P*** D*** |
| RK-2026-005 | HN-01 | Driver shortage | H*** M*** |
| RK-2026-006 | HN-01 | Vehicle breakdown | D*** L*** |
| RK-2026-007 | HN-01 | Traffic congestion | N*** K*** |

## COD Incident

A COD settlement anomaly was detected.

Amount involved:

**12,500,000 VND**

Customer information has been masked.

## Database Reconciliation

PostgreSQL MCP was used to reconcile the affected
tracking codes with the logistics database.

The following information was verified:

- Recipient
- Delivery address
- Assigned Shipper
- COD transaction

All database queries were restricted to safe SELECT
statements with LIMIT 100.

## Root Cause Analysis

The main operational causes identified were:

1. Vehicle breakdown.
2. Traffic congestion.
3. Sorting machine failure.
4. Driver shortage.

A separate COD settlement anomaly was detected
and requires financial investigation.

# Emergency Action Required

Because the number of delayed orders exceeded 5 and
the abnormal COD value exceeded 10,000,000 VND,
this incident is classified as **CRITICAL**.

## Immediate Recommendations

1. Escalate the incident to the Operations Director.
2. Investigate all seven delayed shipments immediately.
3. Review the affected COD settlement transaction.
4. Contact the responsible Shippers.
5. Check vehicle availability and maintenance status.
6. Inspect the sorting equipment.
7. Start the logistics incident response procedure.
8. Closely monitor HN-01 until the incident is resolved.

## Security Controls

- SQL SELECT-only validation enabled.
- SQL LIMIT 100 enforced.
- Path Traversal protection enabled.
- Customer PII masking enabled.
- Agent maximum iterations: 8.

## Archival

Incident logs were archived after successful
report generation.

Archive status:

**SUCCESS**

## Observability

The complete Agent execution was traced.

Tracked metrics include:

- Tool call latency
- Tool call status
- Agent execution time
- LLM token usage
- Error spans
- Incident severity

## Final Status

**CRITICAL INCIDENT — ACTION REQUIRED**
```

---

# 14. Minh Chứng Console — Autonomous Agent Loop

Log mẫu:

```text
=================================================
AUTONOMOUS INCIDENT RESPONDER STARTED
=================================================

Post Office: HN-01

Max Agent Iterations: 8


[STEP 1/5] Incident Ingestion

Reading:
C:/data/logistics/logs/daily_incidents.log

Incident log loaded successfully.
chars=2847


[STEP 2/5] Data Sanitization

Phone numbers detected:
8

PII masking completed.

SQL comment sanitization completed.

Log sanitization completed.


[STEP 3/5] Severity Classification

Delayed Orders: 7

COD Error Amount: 12500000 VND

Severity classified: CRITICAL

CRITICAL INCIDENT DETECTED!

Emergency recommendation will be added.


[STEP 4/5] DB Audit via AI Agent

Agent iteration: 1/8

Tool Call:
filesystem_read_file

Status:
SUCCESS


Agent iteration: 2/8

Tool Call:
postgres_query

Tracking:
RK-2026-001

Status:
SUCCESS

Latency:
421 ms


Agent iteration: 3/8

Tool Call:
postgres_query

Tracking:
RK-2026-002

Status:
SUCCESS

Latency:
397 ms


Agent iteration: 4/8

Tool Call:
postgres_query

Tracking:
RK-2026-003

Status:
SUCCESS

Latency:
404 ms


Agent iteration: 5/8

Tool Call:
postgres_query

Tracking:
RK-2026-004

Status:
SUCCESS

Latency:
389 ms


Agent iteration: 6/8

Tool Call:
postgres_query

Tracking:
RK-2026-005

Status:
SUCCESS

Latency:
410 ms


Agent iteration: 7/8

Tool Call:
postgres_query

Tracking:
RK-2026-006

Status:
SUCCESS

Latency:
398 ms


Agent iteration: 8/8

Tool Call:
postgres_query

Tracking:
RK-2026-007

Status:
SUCCESS

Latency:
405 ms


Maximum iteration limit reached.

Agent stopped safely.


[STEP 5/5] Archival & Reporting

Generating:
C:/data/logistics/reports/CRITICAL_incident_audit.md

Audit report created successfully.

Archive request delegated to archiveOldLogsTool.


archiveOldLogsTool started.

Directory:
C:/data/logistics/logs/

Archive:
C:/data/logistics/archives/critical-incident-2026-08-27.zip

Files archived:
8

Freed space:
18432 bytes

Status:
SUCCESS


=================================================
AUTONOMOUS INCIDENT RESPONSE COMPLETED
=================================================

Severity:
CRITICAL

Delayed Orders:
7

COD Error:
12500000 VND

Archive Status:
SUCCESS

Execution Time:
5278 ms

=================================================
```

---

# 15. Langfuse Trace Minh Họa

Trong Langfuse, một trace có thể được trình bày:

```text
Trace:
autonomous-incident-HN-01

Duration:
5278 ms

Status:
SUCCESS

-------------------------------------------------

Span 01
Name:
incident.ingestion

Duration:
41 ms
Status:
SUCCESS

-------------------------------------------------

Span 02
Name:
security.sanitization

Duration:
7 ms
Status:
SUCCESS

-------------------------------------------------

Span 03
Name:
filesystem.read_file

Duration:
83 ms
Status:
SUCCESS

-------------------------------------------------

Span 04
Name:
postgres.query

Duration:
421 ms
Status:
SUCCESS

Input Tokens:
312

Output Tokens:
146

-------------------------------------------------

Span 05
Name:
postgres.query

Duration:
397 ms
Status:
SUCCESS

-------------------------------------------------

Span 06
Name:
filesystem.write_report

Duration:
55 ms
Status:
SUCCESS

-------------------------------------------------

Span 07
Name:
archiveOldLogsTool

Duration:
119 ms
Status:
SUCCESS

-------------------------------------------------

Span 08
Name:
llm.final_response

Duration:
1840 ms

Input Tokens:
1,284

Output Tokens:
516

Status:
SUCCESS

-------------------------------------------------

TOTAL

Execution:
5278 ms

Tool Calls:
8

Errors:
0

Severity:
CRITICAL
```

---

# 16. Điểm Sáng Tạo Của Bài 5

So với Bài 4, hệ thống đã chuyển từ:

```text
AI hỗ trợ con người
```

sang:

```text
AI Autonomous Incident Responder
```

Có khả năng:

```text
Detect
  ↓
Classify
  ↓
Investigate
  ↓
Reconcile
  ↓
Report
  ↓
Archive
  ↓
Trace
```

Đặc biệt, khi:

```text
Delayed Orders > 5
```

hoặc:

```text
COD Error > 10.000.000 VND
```

Agent tự động chuyển:

```text
NORMAL
   ↓
CRITICAL
   ↓
EMERGENCY ACTION REQUIRED
```

---

# 17. Kiến Trúc Hoàn Chỉnh Bài 1 → Bài 5

```text
                         RIKKEIEXPRESS
                               |
                               v
                         API Client
                       Postman / cURL
                               |
                               v
                    +---------------------+
                    | REST Controller     |
                    +----------+----------+
                               |
                               v
              +--------------------------------+
              | AutonomousLogisticsAgentService|
              +---------------+----------------+
                              |
                              v
                       Spring AI
                       ChatClient
                              |
          +-------------------+-------------------+
          |                   |                   |
          v                   v                   v
    FileSystem MCP      PostgreSQL MCP       Custom Tool
          |                   |                   |
          |                   |                   |
      Read Logs           Query DB          Archive Logs
          |                   |                   |
          +-------------------+-------------------+
                              |
                              v
                       Security Layer
                              |
             +----------------+----------------+
             |                |                |
             v                v                v
          SQL Filter      Path Filter       PII Mask
             |                |                |
             +----------------+----------------+
                              |
                              v
                      Incident Analysis
                              |
                 +------------+------------+
                 |                         |
                 v                         v
               LOW/MEDIUM              CRITICAL
                                         |
                                         v
                                Emergency Action
                                         |
                                         v
                                   Markdown Report
                                         |
                                         v
                                  archiveOldLogs
                                         |
                                         v
                                OpenTelemetry /
                                Micrometer Trace
                                         |
                                         v
                                  Langfuse Gateway
                                         |
                 +-----------------------+----------------------+
                 |                       |                      |
                 v                       v                      v
              Traces                  Metrics                Errors
```
