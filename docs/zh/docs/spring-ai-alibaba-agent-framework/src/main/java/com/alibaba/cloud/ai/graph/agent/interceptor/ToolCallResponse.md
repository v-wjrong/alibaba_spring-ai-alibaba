# 基础信息

|      |      |
|------|------|
| 名称 | ToolCallResponse |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/interceptor/ToolCallResponse.java |
| 包名 | com.alibaba.cloud.ai.graph.agent.interceptor |
| 依赖项 | ['org.springframework.ai.chat.messages.ToolResponseMessage', 'java.util.Collections', 'java.util.HashMap', 'java.util.Map'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| ToolCallResponse | class |  |



## 类 ToolCallResponse

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | ToolCallResponse |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| metadata | Map<String, Object> |  |
| toolCallId | String |  |
| toolName | String |  |
| status | String |  |
| result | String |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getToolName | String |  |
| getResult | String |  |
| builder | Builder |  |
| of | ToolCallResponse |  |
| getToolCallId | String |  |
| getStatus | String |  |
| getMetadata | Map<String, Object> |  |
| toToolResponse | ToolResponseMessage.ToolResponse |  |




