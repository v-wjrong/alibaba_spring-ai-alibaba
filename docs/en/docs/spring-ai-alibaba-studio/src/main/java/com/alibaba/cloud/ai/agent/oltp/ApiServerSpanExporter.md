# Basic Information

|      |      |
|------|------|
| Name | ApiServerSpanExporter |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-studio/src/main/java/com/alibaba/cloud/ai/agent/oltp/ApiServerSpanExporter.java |
| Package Name | com.alibaba.cloud.ai.agent.oltp |
| Dependencies | ['org.springframework.stereotype.Component', 'java.util.ArrayList', 'java.util.Collection', 'java.util.Collections', 'java.util.HashMap', 'java.util.List', 'java.util.Map', 'java.util.concurrent.ConcurrentHashMap', 'io.opentelemetry.api.common.AttributeKey', 'io.opentelemetry.sdk.common.CompletableResultCode', 'io.opentelemetry.sdk.trace.data.SpanData', 'io.opentelemetry.sdk.trace.export.SpanExporter', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| ApiServerSpanExporter | class |  |



## Class ApiServerSpanExporter

|      |      |
|------|------|
| Access Modifier | @Component;public |
| Type | class |
| Name | ApiServerSpanExporter |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| sessionToTraceIdsMap = new ConcurrentHashMap<>() | Map<String, List<String>> |  |
| allExportedSpans = Collections.synchronizedList(new ArrayList<>()) | List<SpanData> |  |
| exporterLog = LoggerFactory.getLogger(ApiServerSpanExporter.class) | Logger |  |
| eventIdTraceStorage = new ConcurrentHashMap<>() | Map<String, Map<String, Object>> |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| export | CompletableResultCode |  |
| getAllExportedSpans | List<SpanData> |  |
| flush | CompletableResultCode |  |
| shutdown | CompletableResultCode |  |
| getSessionToTraceIdsMap | Map<String, List<String>> |  |
| getEventTraceAttributes | Map<String, Object> |  |




