# 基础信息

|      |      |
|------|------|
| 名称 | ConfigAgentWatcher |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-studio/src/main/java/com/alibaba/cloud/ai/agent/loader/ConfigAgentWatcher.java |
| 包名 | com.alibaba.cloud.ai.agent.loader |
| 依赖项 | ['java.io.IOException', 'java.nio.file.Files', 'java.nio.file.Path', 'java.util.HashMap', 'java.util.Map', 'java.util.concurrent.ConcurrentHashMap', 'java.util.concurrent.Executors', 'java.util.concurrent.ScheduledExecutorService', 'java.util.concurrent.TimeUnit', 'java.util.stream.Stream', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| ConfigAgentWatcher | class |  |



## 类 ConfigAgentWatcher

|      |      |
|------|------|
| 访问范围 |  |
| 类型 | class |
| 名称 | ConfigAgentWatcher |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| logger = LoggerFactory.getLogger(ConfigAgentWatcher.class) | Logger |  |
| started = false | boolean |  |
| watchedYamlFiles = new ConcurrentHashMap<>() | Map<Path, Map<Path, Long>> |  |
| watchedFolders = new ConcurrentHashMap<>() | Map<Path, ChangeCallback> |  |
| fileWatcher = Executors.newSingleThreadScheduledExecutor() | ScheduledExecutorService |  |

### 方法列表

| 名称  | 类型  | 说明 |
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




