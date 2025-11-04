# 基础信息

|      |      |
|------|------|
| 名称 | ShellSessionManager |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/tools/ShellSessionManager.java |
| 包名 | com.alibaba.cloud.ai.graph.agent.tools |
| 依赖项 | ['org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'java.io', 'java.nio.file.Files', 'java.nio.file.Path', 'java.util', 'java.util.concurrent', 'java.util.regex.Pattern'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| ShellSessionManager | class |  |



## 类 ShellSessionManager

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | ShellSessionManager |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| startupTimeout | long |  |
| startupCommands | List<String> |  |
| shellCommand | List<String> |  |
| redactionRules | List<RedactionRule> |  |
| workspaceRoot | Path |  |
| maxOutputLines | int |  |
| environment | Map<String, String> |  |
| terminationTimeout | long |  |
| useTemporaryWorkspace | boolean |  |
| log = LoggerFactory.getLogger(ShellSessionManager.class) | Logger |  |
| sessionHolder = new ThreadLocal<>() | ThreadLocal<ShellSession> |  |
| shutdownCommands | List<String> |  |
| maxOutputBytes | Long |  |
| commandTimeout | long |  |
| DONE_MARKER_PREFIX = "__LC_SHELL_DONE__" | String |  |
| tempDirHolder = new ThreadLocal<>() | ThreadLocal<Path> |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getMaxOutputLines | int |  |
| getMaxOutputBytes | Long |  |
| executeCommand | CommandResult |  |
| deleteDirectory | void |  |
| restartSession | void |  |
| cleanup | void |  |
| initialize | void |  |
| builder | Builder |  |
| doCleanup | void |  |




