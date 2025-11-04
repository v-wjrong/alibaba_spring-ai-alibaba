# Basic Information

|      |      |
|------|------|
| Name | StudioObservabilityServiceImpl |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-studio/src/main/java/com/alibaba/cloud/ai/agent/service/StudioObservabilityServiceImpl.java |
| Package Name | com.alibaba.cloud.ai.agent.service |
| Dependencies | ['com.alibaba.cloud.ai.agent.oltp.StudioObservabilityProperties', 'com.alibaba.cloud.ai.agent.utils.FileUtils', 'com.alibaba.cloud.ai.agent.utils.JsonUtil', 'java.io.BufferedWriter', 'java.io.IOException', 'java.nio.file.Files', 'java.nio.file.Path', 'java.nio.file.StandardOpenOption', 'java.util.ArrayList', 'java.util.Collection', 'java.util.List', 'java.util.logging.Level', 'java.util.logging.Logger', 'com.fasterxml.jackson.annotation.JsonInclude', 'com.fasterxml.jackson.annotation.JsonProperty', 'com.fasterxml.jackson.core.JsonGenerator', 'com.fasterxml.jackson.core.io.SegmentedStringWriter', 'com.fasterxml.jackson.databind.JsonNode', 'com.fasterxml.jackson.databind.ObjectMapper', 'com.fasterxml.jackson.databind.node.ArrayNode', 'io.opentelemetry.exporter.internal.otlp.traces.ResourceSpansMarshaler', 'io.opentelemetry.sdk.common.CompletableResultCode'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| StudioObservabilityServiceImpl | class |  |



## Class StudioObservabilityServiceImpl

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | StudioObservabilityServiceImpl |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| outputPath | Path |  |
| LINE_SEPARATOR = System.lineSeparator() | String |  |
| objectMapper | ObjectMapper |  |
| keyPrefixes = List.of("gen_ai.operation", "spring.ai") | List<String> |  |
| logger = Logger.getLogger(StudioObservabilityServiceImpl.class.getName()) | Logger |  |
| studioObservabilityProperties | StudioObservabilityProperties |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getTraceByTraceId | JsonNode |  |
| getAITraceInfo | ArrayNode |  |
| export | CompletableResultCode |  |
| generateJson | String |  |
| readObservabilityFile | ArrayNode |  |
| extractSpansWithoutParentSpanId | List<ListResponse> |  |
| clearExportContent | String |  |




