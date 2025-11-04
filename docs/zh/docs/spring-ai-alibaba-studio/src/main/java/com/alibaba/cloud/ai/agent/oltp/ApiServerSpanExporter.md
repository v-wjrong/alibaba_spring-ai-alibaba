# 基础信息

|      |      |
|------|------|
| 名称 | ApiServerSpanExporter |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-studio/src/main/java/com/alibaba/cloud/ai/agent/oltp/ApiServerSpanExporter.java |
| 包名 | com.alibaba.cloud.ai.agent.oltp |
| 依赖项 | ['org.springframework.stereotype.Component', 'java.util.ArrayList', 'java.util.Collection', 'java.util.Collections', 'java.util.HashMap', 'java.util.List', 'java.util.Map', 'java.util.concurrent.ConcurrentHashMap', 'io.opentelemetry.api.common.AttributeKey', 'io.opentelemetry.sdk.common.CompletableResultCode', 'io.opentelemetry.sdk.trace.data.SpanData', 'io.opentelemetry.sdk.trace.export.SpanExporter', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| ApiServerSpanExporter | class |  |



## 类 ApiServerSpanExporter

|      |      |
|------|------|
| 访问范围 | @Component;public |
| 类型 | class |
| 名称 | ApiServerSpanExporter |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| sessionToTraceIdsMap = new ConcurrentHashMap<>() | Map<String, List<String>> |  |
| allExportedSpans = Collections.synchronizedList(new ArrayList<>()) | List<SpanData> |  |
| exporterLog = LoggerFactory.getLogger(ApiServerSpanExporter.class) | Logger |  |
| eventIdTraceStorage = new ConcurrentHashMap<>() | Map<String, Map<String, Object>> |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| export | CompletableResultCode |  |
| getAllExportedSpans | List<SpanData> |  |
| flush | CompletableResultCode |  |
| shutdown | CompletableResultCode |  |
| getSessionToTraceIdsMap | Map<String, List<String>> |  |
| getEventTraceAttributes | Map<String, Object> |  |




