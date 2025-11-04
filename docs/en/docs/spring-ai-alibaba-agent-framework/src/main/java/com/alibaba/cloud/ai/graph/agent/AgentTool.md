# Basic Information

|      |      |
|------|------|
| Name | AgentTool |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/AgentTool.java |
| Package Name | com.alibaba.cloud.ai.graph.agent |
| Dependencies | ['java.util.List', 'java.util.Map', 'java.util.Optional', 'java.util.function.BiFunction', 'com.alibaba.cloud.ai.graph.OverAllState', 'com.alibaba.cloud.ai.graph.serializer.AgentInstructionMessage', 'org.springframework.ai.chat.messages.AssistantMessage', 'org.springframework.ai.chat.messages.Message', 'org.springframework.ai.chat.messages.UserMessage', 'org.springframework.ai.chat.model.ToolContext', 'org.springframework.ai.tool.ToolCallback', 'org.springframework.ai.tool.execution.ToolCallResultConverter', 'org.springframework.ai.tool.function.FunctionToolCallback', 'org.springframework.ai.util.json.schema.JsonSchemaGenerator', 'org.springframework.util.StringUtils'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| AgentTool | class |  |



## Class AgentTool

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | AgentTool |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| agent | ReactAgent |  |
| CONVERTER = new MessageToolCallResultConverter() | ToolCallResultConverter |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getFunctionToolCallback | ToolCallback |  |
| create | AgentTool |  |
| apply | AssistantMessage |  |




