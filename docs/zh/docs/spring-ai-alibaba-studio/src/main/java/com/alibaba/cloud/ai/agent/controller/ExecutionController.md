# 基础信息

|      |      |
|------|------|
| 名称 | ExecutionController |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-studio/src/main/java/com/alibaba/cloud/ai/agent/controller/ExecutionController.java |
| 包名 | com.alibaba.cloud.ai.agent.controller |
| 依赖项 | ['com.alibaba.cloud.ai.agent.agui.AGUIAgent', 'com.alibaba.cloud.ai.agent.agui.AGUIType', 'com.alibaba.cloud.ai.agent.dto.AgentRunRequest', 'com.alibaba.cloud.ai.agent.loader.AgentLoader', 'com.alibaba.cloud.ai.graph.NodeOutput', 'com.alibaba.cloud.ai.graph.OverAllStateBuilder', 'com.alibaba.cloud.ai.graph.RunnableConfig', 'com.alibaba.cloud.ai.graph.agent.BaseAgent', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.http.HttpStatus', 'org.springframework.http.MediaType', 'org.springframework.http.codec.ServerSentEvent', 'org.springframework.util.StringUtils', 'org.springframework.web.bind.annotation.PostMapping', 'org.springframework.web.bind.annotation.RequestBody', 'org.springframework.web.bind.annotation.RestController', 'org.springframework.web.server.ResponseStatusException', 'java.util.Optional', 'com.fasterxml.jackson.databind.ObjectMapper', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'reactor.core.publisher.Flux'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| ExecutionController | class |  |



## 类 ExecutionController

|      |      |
|------|------|
| 访问范围 | @RestController;public |
| 类型 | class |
| 名称 | ExecutionController |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| uiAgent = new AGUIAgent() | AGUIAgent |  |
| log = LoggerFactory.getLogger(ExecutionController.class) | Logger |  |
| agentLoader | AgentLoader |  |
| mapper = new ObjectMapper() | ObjectMapper |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| agentRun | NodeOutput |  |
| copilotKit | Flux<ServerSentEvent<String>> |  |
| agentRunSse | Flux<NodeOutput> |  |




