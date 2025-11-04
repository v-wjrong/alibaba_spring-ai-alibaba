# 基础信息

|      |      |
|------|------|
| 名称 | DebugController |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-studio/src/main/java/com/alibaba/cloud/ai/agent/controller/DebugController.java |
| 包名 | com.alibaba.cloud.ai.agent.controller |
| 依赖项 | ['com.alibaba.cloud.ai.agent.oltp.ApiServerSpanExporter', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.http.HttpStatus', 'org.springframework.http.ResponseEntity', 'org.springframework.web.bind.annotation.GetMapping', 'org.springframework.web.bind.annotation.PathVariable', 'org.springframework.web.bind.annotation.RestController', 'java.util.ArrayList', 'java.util.Collections', 'java.util.HashMap', 'java.util.HashSet', 'java.util.List', 'java.util.Map', 'java.util.Set', 'io.opentelemetry.api.trace.SpanId', 'io.opentelemetry.sdk.trace.data.SpanData', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| DebugController | class |  |



## 类 DebugController

|      |      |
|------|------|
| 访问范围 | @RestController;public |
| 类型 | class |
| 名称 | DebugController |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| apiServerSpanExporter | ApiServerSpanExporter |  |
| log = LoggerFactory.getLogger(DebugController.class) | Logger |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getTraceDict | ResponseEntity<?> |  |
| getSessionTrace | ResponseEntity<Object> |  |




