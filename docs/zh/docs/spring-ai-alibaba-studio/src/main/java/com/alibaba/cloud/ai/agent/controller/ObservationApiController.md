# 基础信息

|      |      |
|------|------|
| 名称 | ObservationApiController |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-studio/src/main/java/com/alibaba/cloud/ai/agent/controller/ObservationApiController.java |
| 包名 | com.alibaba.cloud.ai.agent.controller |
| 依赖项 | ['com.alibaba.cloud.ai.agent.oltp.StudioObservabilityProperties', 'com.alibaba.cloud.ai.agent.service.StudioObservabilityService', 'com.alibaba.cloud.ai.agent.service.StudioObservabilityServiceImpl', 'org.springframework.ai.chat.client.ChatClient', 'org.springframework.ai.chat.model.ChatModel', 'org.springframework.ai.chat.prompt.Prompt', 'org.springframework.web.bind.annotation.CrossOrigin', 'org.springframework.web.bind.annotation.GetMapping', 'org.springframework.web.bind.annotation.RequestMapping', 'org.springframework.web.bind.annotation.RestController', 'java.util.logging.Logger', 'com.fasterxml.jackson.databind.JsonNode', 'com.fasterxml.jackson.databind.node.ArrayNode'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| ObservationApiController | class |  |



## 类 ObservationApiController

|      |      |
|------|------|
| 访问范围 | @CrossOrigin;@RestController;@RequestMapping("studio/api/observation");public |
| 类型 | class |
| 名称 | ObservationApiController |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| studioObservabilityService | StudioObservabilityService |  |
| logger = Logger.getLogger(ObservationApiController.class.getName()) | Logger |  |
| chatClient | ChatClient |  |
| chatModel | ChatModel |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| chatClient | R<String> |  |
| detail | R<JsonNode> |  |
| getAITraceInfo | R<ArrayNode> |  |
| getAll | R<ArrayNode> |  |
| clearAll | R<String> |  |
| chatModel | R<String> |  |




