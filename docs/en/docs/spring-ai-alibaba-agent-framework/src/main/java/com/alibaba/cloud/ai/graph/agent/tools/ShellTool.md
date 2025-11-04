# Basic Information

|      |      |
|------|------|
| Name | ShellTool |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/tools/ShellTool.java |
| Package Name | com.alibaba.cloud.ai.graph.agent.tools |
| Dependencies | ['com.fasterxml.jackson.annotation.JsonProperty', 'com.fasterxml.jackson.annotation.JsonPropertyDescription', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'org.springframework.ai.chat.model.ToolContext', 'org.springframework.ai.tool.ToolCallback', 'org.springframework.ai.tool.function.FunctionToolCallback', 'java.nio.file.Path', 'java.util.List', 'java.util.Map', 'java.util.function.BiFunction'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| ShellTool | class |  |



## Class ShellTool

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | ShellTool |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| sessionManager | ShellSessionManager |  |
| log = LoggerFactory.getLogger(ShellTool.class) | Logger |  |
| DEFAULT_TOOL_DESCRIPTION =			"Execute a shell command inside a persistent session. Before running a command, "					+ "confirm the working directory is correct (e.g., inspect with `ls` or `pwd`) and ensure "					+ "any parent directories exist. Prefer absolute paths and quote paths containing spaces, "					+ "such as `cd \"/path/with spaces\"`. Chain multiple commands with `&&` or `;` instead of "					+ "embedding newlines. Avoid unnecessary `cd` usage unless explicitly required so the "					+ "session remains stable. Outputs may be truncated when they become very large, and long "					+ "running commands will be terminated once their configured timeout elapses." | String |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getSessionManager | ShellSessionManager |  |
| builder | Builder |  |
| apply | String |  |
| formatResult | String |  |




