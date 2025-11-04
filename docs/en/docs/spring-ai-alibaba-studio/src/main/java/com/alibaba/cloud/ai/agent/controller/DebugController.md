# Basic Information

|      |      |
|------|------|
| Name | DebugController |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-studio/src/main/java/com/alibaba/cloud/ai/agent/controller/DebugController.java |
| Package Name | com.alibaba.cloud.ai.agent.controller |
| Dependencies | ['com.alibaba.cloud.ai.agent.oltp.ApiServerSpanExporter', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.http.HttpStatus', 'org.springframework.http.ResponseEntity', 'org.springframework.web.bind.annotation.GetMapping', 'org.springframework.web.bind.annotation.PathVariable', 'org.springframework.web.bind.annotation.RestController', 'java.util.ArrayList', 'java.util.Collections', 'java.util.HashMap', 'java.util.HashSet', 'java.util.List', 'java.util.Map', 'java.util.Set', 'io.opentelemetry.api.trace.SpanId', 'io.opentelemetry.sdk.trace.data.SpanData', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| DebugController | class |  |



## Class DebugController

|      |      |
|------|------|
| Access Modifier | @RestController;public |
| Type | class |
| Name | DebugController |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| apiServerSpanExporter | ApiServerSpanExporter |  |
| log = LoggerFactory.getLogger(DebugController.class) | Logger |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getTraceDict | ResponseEntity<?> |  |
| getSessionTrace | ResponseEntity<Object> |  |




