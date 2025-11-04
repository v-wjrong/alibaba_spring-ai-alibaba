# 基础信息

|      |      |
|------|------|
| 名称 | AgentRunRequest |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-studio/src/main/java/com/alibaba/cloud/ai/agent/dto/AgentRunRequest.java |
| 包名 | com.alibaba.cloud.ai.agent.dto |
| 依赖项 | ['org.springframework.ai.chat.messages.UserMessage', 'java.util.Map', 'com.fasterxml.jackson.annotation.JsonProperty'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| AgentRunRequest | class |  |



## 类 AgentRunRequest

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | AgentRunRequest |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| userId | String |  |
| appName | String |  |
| streaming = false | boolean |  |
| stateDelta | Map<String, Object> |  |
| newMessage | UserMessage |  |
| sessionId | String |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getUserId | String |  |
| getAppName | String |  |
| getNewMessage | UserMessage |  |
| getSessionId | String |  |
| getStreaming | boolean |  |
| getStateDelta | Map<String, Object> |  |




