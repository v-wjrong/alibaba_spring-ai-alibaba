# 基础信息

|      |      |
|------|------|
| 名称 | DefaultScheduledAgentManager |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/scheduling/DefaultScheduledAgentManager.java |
| 包名 | com.alibaba.cloud.ai.graph.scheduling |
| 依赖项 | ['java.util.concurrent.ConcurrentHashMap', 'java.util.concurrent.atomic.AtomicInteger', 'java.util.Map', 'java.util.Optional', 'java.util.Set', 'java.util.concurrent.locks.ReentrantReadWriteLock', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'org.springframework.scheduling.TaskScheduler', 'org.springframework.scheduling.concurrent.ThreadPoolTaskScheduler'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| DefaultScheduledAgentManager | class |  |



## 类 DefaultScheduledAgentManager

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | DefaultScheduledAgentManager |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| INSTANCE = new DefaultScheduledAgentManager() | DefaultScheduledAgentManager |  |
| activeTasks = new ConcurrentHashMap<>() | Map<String, ScheduledAgentTask> |  |
| log = LoggerFactory.getLogger(DefaultScheduledAgentManager.class) | Logger |  |
| shutdown = false | boolean |  |
| taskScheduler | TaskScheduler |  |
| lock = new ReentrantReadWriteLock() | ReentrantReadWriteLock |  |
| taskIdGenerator = new AtomicInteger(1) | AtomicInteger |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| registerTask | String |  |
| getTaskScheduler | TaskScheduler |  |
| getInstance | DefaultScheduledAgentManager |  |
| getActiveTaskCount | int |  |
| unregisterTask | boolean |  |
| getAllActiveTaskIds | Set<String> |  |
| getTask | Optional<ScheduledAgentTask> |  |
| shutdown | void |  |
| isShutdown | boolean |  |
| createTaskScheduler | TaskScheduler |  |




