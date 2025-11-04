# Basic Information

|      |      |
|------|------|
| Name | ExecutionController |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-studio/src/main/java/com/alibaba/cloud/ai/agent/controller/ExecutionController.java |
| Package Name | com.alibaba.cloud.ai.agent.controller |
| Dependencies | ['com.alibaba.cloud.ai.agent.agui.AGUIAgent', 'com.alibaba.cloud.ai.agent.agui.AGUIType', 'com.alibaba.cloud.ai.agent.dto.AgentRunRequest', 'com.alibaba.cloud.ai.agent.loader.AgentLoader', 'com.alibaba.cloud.ai.graph.NodeOutput', 'com.alibaba.cloud.ai.graph.OverAllStateBuilder', 'com.alibaba.cloud.ai.graph.RunnableConfig', 'com.alibaba.cloud.ai.graph.agent.BaseAgent', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.http.HttpStatus', 'org.springframework.http.MediaType', 'org.springframework.http.codec.ServerSentEvent', 'org.springframework.util.StringUtils', 'org.springframework.web.bind.annotation.PostMapping', 'org.springframework.web.bind.annotation.RequestBody', 'org.springframework.web.bind.annotation.RestController', 'org.springframework.web.server.ResponseStatusException', 'java.util.Optional', 'com.fasterxml.jackson.databind.ObjectMapper', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'reactor.core.publisher.Flux'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| ExecutionController | class |  |



## Class ExecutionController

|      |      |
|------|------|
| Access Modifier | @RestController;public |
| Type | class |
| Name | ExecutionController |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| uiAgent = new AGUIAgent() | AGUIAgent |  |
| log = LoggerFactory.getLogger(ExecutionController.class) | Logger |  |
| agentLoader | AgentLoader |  |
| mapper = new ObjectMapper() | ObjectMapper |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| agentRun | NodeOutput |  |
| copilotKit | Flux<ServerSentEvent<String>> |  |
| agentRunSse | Flux<NodeOutput> |  |




