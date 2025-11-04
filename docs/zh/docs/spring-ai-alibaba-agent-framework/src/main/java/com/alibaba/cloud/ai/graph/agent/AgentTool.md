# 基础信息

|      |      |
|------|------|
| 名称 | AgentTool |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/AgentTool.java |
| 包名 | com.alibaba.cloud.ai.graph.agent |
| 依赖项 | ['java.util.List', 'java.util.Map', 'java.util.Optional', 'java.util.function.BiFunction', 'com.alibaba.cloud.ai.graph.OverAllState', 'com.alibaba.cloud.ai.graph.serializer.AgentInstructionMessage', 'org.springframework.ai.chat.messages.AssistantMessage', 'org.springframework.ai.chat.messages.Message', 'org.springframework.ai.chat.messages.UserMessage', 'org.springframework.ai.chat.model.ToolContext', 'org.springframework.ai.tool.ToolCallback', 'org.springframework.ai.tool.execution.ToolCallResultConverter', 'org.springframework.ai.tool.function.FunctionToolCallback', 'org.springframework.ai.util.json.schema.JsonSchemaGenerator', 'org.springframework.util.StringUtils'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| AgentTool | class |  |



## 类 AgentTool

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | AgentTool |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| agent | ReactAgent |  |
| CONVERTER = new MessageToolCallResultConverter() | ToolCallResultConverter |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getFunctionToolCallback | ToolCallback |  |
| create | AgentTool |  |
| apply | AssistantMessage |  |




