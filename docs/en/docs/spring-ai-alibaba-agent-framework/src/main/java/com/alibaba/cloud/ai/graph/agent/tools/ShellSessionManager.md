# Basic Information

|      |      |
|------|------|
| Name | ShellSessionManager |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/tools/ShellSessionManager.java |
| Package Name | com.alibaba.cloud.ai.graph.agent.tools |
| Dependencies | ['org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'java.io', 'java.nio.file.Files', 'java.nio.file.Path', 'java.util', 'java.util.concurrent', 'java.util.regex.Pattern'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| ShellSessionManager | class |  |



## Class ShellSessionManager

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | ShellSessionManager |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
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

### Method List

| Name  | Type  | Description |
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




