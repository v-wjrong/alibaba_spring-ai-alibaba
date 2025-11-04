# Basic Information

|      |      |
|------|------|
| Name | ObservationApiController |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-studio/src/main/java/com/alibaba/cloud/ai/agent/controller/ObservationApiController.java |
| Package Name | com.alibaba.cloud.ai.agent.controller |
| Dependencies | ['com.alibaba.cloud.ai.agent.oltp.StudioObservabilityProperties', 'com.alibaba.cloud.ai.agent.service.StudioObservabilityService', 'com.alibaba.cloud.ai.agent.service.StudioObservabilityServiceImpl', 'org.springframework.ai.chat.client.ChatClient', 'org.springframework.ai.chat.model.ChatModel', 'org.springframework.ai.chat.prompt.Prompt', 'org.springframework.web.bind.annotation.CrossOrigin', 'org.springframework.web.bind.annotation.GetMapping', 'org.springframework.web.bind.annotation.RequestMapping', 'org.springframework.web.bind.annotation.RestController', 'java.util.logging.Logger', 'com.fasterxml.jackson.databind.JsonNode', 'com.fasterxml.jackson.databind.node.ArrayNode'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| ObservationApiController | class |  |



## Class ObservationApiController

|      |      |
|------|------|
| Access Modifier | @CrossOrigin;@RestController;@RequestMapping("studio/api/observation");public |
| Type | class |
| Name | ObservationApiController |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| studioObservabilityService | StudioObservabilityService |  |
| logger = Logger.getLogger(ObservationApiController.class.getName()) | Logger |  |
| chatClient | ChatClient |  |
| chatModel | ChatModel |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| chatClient | R<String> |  |
| detail | R<JsonNode> |  |
| getAITraceInfo | R<ArrayNode> |  |
| getAll | R<ArrayNode> |  |
| clearAll | R<String> |  |
| chatModel | R<String> |  |




