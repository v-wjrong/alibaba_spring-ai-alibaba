# 基础信息

|      |      |
|------|------|
| 名称 | OtlpFileSpanExporter |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-studio/src/main/java/com/alibaba/cloud/ai/agent/oltp/OtlpFileSpanExporter.java |
| 包名 | com.alibaba.cloud.ai.agent.oltp |
| 依赖项 | ['com.alibaba.cloud.ai.agent.service.StudioObservabilityService', 'com.alibaba.cloud.ai.agent.service.StudioObservabilityServiceImpl', 'java.util.Collection', 'java.util.List', 'java.util.concurrent.atomic.AtomicBoolean', 'java.util.logging.Level', 'java.util.logging.Logger', 'io.opentelemetry.exporter.internal.otlp.traces.ResourceSpansMarshaler', 'io.opentelemetry.sdk.common.CompletableResultCode', 'io.opentelemetry.sdk.trace.data.SpanData', 'io.opentelemetry.sdk.trace.export.SpanExporter'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| OtlpFileSpanExporter | class |  |



## 类 OtlpFileSpanExporter

|      |      |
|------|------|
| 访问范围 | public final |
| 类型 | class |
| 名称 | OtlpFileSpanExporter |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| studioObservabilityService | StudioObservabilityService |  |
| studioObservabilityProperties | StudioObservabilityProperties |  |
| logger = Logger.getLogger(OtlpFileSpanExporter.class.getName()) | Logger |  |
| isShutdown = new AtomicBoolean() | AtomicBoolean |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| create | SpanExporter |  |
| export | CompletableResultCode |  |
| flush | CompletableResultCode |  |
| shutdown | CompletableResultCode |  |




