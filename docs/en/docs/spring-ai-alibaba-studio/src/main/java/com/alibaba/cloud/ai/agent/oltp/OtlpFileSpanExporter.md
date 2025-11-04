# Basic Information

|      |      |
|------|------|
| Name | OtlpFileSpanExporter |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-studio/src/main/java/com/alibaba/cloud/ai/agent/oltp/OtlpFileSpanExporter.java |
| Package Name | com.alibaba.cloud.ai.agent.oltp |
| Dependencies | ['com.alibaba.cloud.ai.agent.service.StudioObservabilityService', 'com.alibaba.cloud.ai.agent.service.StudioObservabilityServiceImpl', 'java.util.Collection', 'java.util.List', 'java.util.concurrent.atomic.AtomicBoolean', 'java.util.logging.Level', 'java.util.logging.Logger', 'io.opentelemetry.exporter.internal.otlp.traces.ResourceSpansMarshaler', 'io.opentelemetry.sdk.common.CompletableResultCode', 'io.opentelemetry.sdk.trace.data.SpanData', 'io.opentelemetry.sdk.trace.export.SpanExporter'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| OtlpFileSpanExporter | class |  |



## Class OtlpFileSpanExporter

|      |      |
|------|------|
| Access Modifier | public final |
| Type | class |
| Name | OtlpFileSpanExporter |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| studioObservabilityService | StudioObservabilityService |  |
| studioObservabilityProperties | StudioObservabilityProperties |  |
| logger = Logger.getLogger(OtlpFileSpanExporter.class.getName()) | Logger |  |
| isShutdown = new AtomicBoolean() | AtomicBoolean |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| create | SpanExporter |  |
| export | CompletableResultCode |  |
| flush | CompletableResultCode |  |
| shutdown | CompletableResultCode |  |




