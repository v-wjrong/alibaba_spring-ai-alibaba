# 基础信息

|      |      |
|------|------|
| 名称 | StudioObservabilityServiceImpl |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-studio/src/main/java/com/alibaba/cloud/ai/agent/service/StudioObservabilityServiceImpl.java |
| 包名 | com.alibaba.cloud.ai.agent.service |
| 依赖项 | ['com.alibaba.cloud.ai.agent.oltp.StudioObservabilityProperties', 'com.alibaba.cloud.ai.agent.utils.FileUtils', 'com.alibaba.cloud.ai.agent.utils.JsonUtil', 'java.io.BufferedWriter', 'java.io.IOException', 'java.nio.file.Files', 'java.nio.file.Path', 'java.nio.file.StandardOpenOption', 'java.util.ArrayList', 'java.util.Collection', 'java.util.List', 'java.util.logging.Level', 'java.util.logging.Logger', 'com.fasterxml.jackson.annotation.JsonInclude', 'com.fasterxml.jackson.annotation.JsonProperty', 'com.fasterxml.jackson.core.JsonGenerator', 'com.fasterxml.jackson.core.io.SegmentedStringWriter', 'com.fasterxml.jackson.databind.JsonNode', 'com.fasterxml.jackson.databind.ObjectMapper', 'com.fasterxml.jackson.databind.node.ArrayNode', 'io.opentelemetry.exporter.internal.otlp.traces.ResourceSpansMarshaler', 'io.opentelemetry.sdk.common.CompletableResultCode'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| StudioObservabilityServiceImpl | class |  |



## 类 StudioObservabilityServiceImpl

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | StudioObservabilityServiceImpl |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| outputPath | Path |  |
| LINE_SEPARATOR = System.lineSeparator() | String |  |
| objectMapper | ObjectMapper |  |
| keyPrefixes = List.of("gen_ai.operation", "spring.ai") | List<String> |  |
| logger = Logger.getLogger(StudioObservabilityServiceImpl.class.getName()) | Logger |  |
| studioObservabilityProperties | StudioObservabilityProperties |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getTraceByTraceId | JsonNode |  |
| getAITraceInfo | ArrayNode |  |
| export | CompletableResultCode |  |
| generateJson | String |  |
| readObservabilityFile | ArrayNode |  |
| extractSpansWithoutParentSpanId | List<ListResponse> |  |
| clearExportContent | String |  |




