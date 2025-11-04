# Basic Information

|      |      |
|------|------|
| Name | ConfigAgentWatcher |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-studio/src/main/java/com/alibaba/cloud/ai/agent/loader/ConfigAgentWatcher.java |
| Package Name | com.alibaba.cloud.ai.agent.loader |
| Dependencies | ['java.io.IOException', 'java.nio.file.Files', 'java.nio.file.Path', 'java.util.HashMap', 'java.util.Map', 'java.util.concurrent.ConcurrentHashMap', 'java.util.concurrent.Executors', 'java.util.concurrent.ScheduledExecutorService', 'java.util.concurrent.TimeUnit', 'java.util.stream.Stream', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| ConfigAgentWatcher | class |  |



## Class ConfigAgentWatcher

|      |      |
|------|------|
| Access Modifier |  |
| Type | class |
| Name | ConfigAgentWatcher |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| logger = LoggerFactory.getLogger(ConfigAgentWatcher.class) | Logger |  |
| started = false | boolean |  |
| watchedYamlFiles = new ConcurrentHashMap<>() | Map<Path, Map<Path, Long>> |  |
| watchedFolders = new ConcurrentHashMap<>() | Map<Path, ChangeCallback> |  |
| fileWatcher = Executors.newSingleThreadScheduledExecutor() | ScheduledExecutorService |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| handleDirectoryDeleted | void |  |
| stop | void |  |
| watch | void |  |
| isStarted | boolean |  |
| scanYamlFiles | Map<Path, Long> |  |
| checkForChanges | void |  |
| start | void |  |
| getLastModified | long |  |
| checkDirectoryForChanges | void |  |




