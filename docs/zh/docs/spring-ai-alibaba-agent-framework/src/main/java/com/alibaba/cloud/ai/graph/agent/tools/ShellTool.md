# 基础信息

|      |      |
|------|------|
| 名称 | ShellTool |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/tools/ShellTool.java |
| 包名 | com.alibaba.cloud.ai.graph.agent.tools |
| 依赖项 | ['com.fasterxml.jackson.annotation.JsonProperty', 'com.fasterxml.jackson.annotation.JsonPropertyDescription', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'org.springframework.ai.chat.model.ToolContext', 'org.springframework.ai.tool.ToolCallback', 'org.springframework.ai.tool.function.FunctionToolCallback', 'java.nio.file.Path', 'java.util.List', 'java.util.Map', 'java.util.function.BiFunction'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| ShellTool | class |  |



## 类 ShellTool

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | ShellTool |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| sessionManager | ShellSessionManager |  |
| log = LoggerFactory.getLogger(ShellTool.class) | Logger |  |
| DEFAULT_TOOL_DESCRIPTION =			"Execute a shell command inside a persistent session. Before running a command, "					+ "confirm the working directory is correct (e.g., inspect with `ls` or `pwd`) and ensure "					+ "any parent directories exist. Prefer absolute paths and quote paths containing spaces, "					+ "such as `cd \"/path/with spaces\"`. Chain multiple commands with `&&` or `;` instead of "					+ "embedding newlines. Avoid unnecessary `cd` usage unless explicitly required so the "					+ "session remains stable. Outputs may be truncated when they become very large, and long "					+ "running commands will be terminated once their configured timeout elapses." | String |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getSessionManager | ShellSessionManager |  |
| builder | Builder |  |
| apply | String |  |
| formatResult | String |  |




