# Basic Information

|      |      |
|------|------|
| Name | DefaultScheduledAgentManager |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/scheduling/DefaultScheduledAgentManager.java |
| Package Name | com.alibaba.cloud.ai.graph.scheduling |
| Dependencies | ['java.util.concurrent.ConcurrentHashMap', 'java.util.concurrent.atomic.AtomicInteger', 'java.util.Map', 'java.util.Optional', 'java.util.Set', 'java.util.concurrent.locks.ReentrantReadWriteLock', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'org.springframework.scheduling.TaskScheduler', 'org.springframework.scheduling.concurrent.ThreadPoolTaskScheduler'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| DefaultScheduledAgentManager | class |  |



## Class DefaultScheduledAgentManager

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | DefaultScheduledAgentManager |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| INSTANCE = new DefaultScheduledAgentManager() | DefaultScheduledAgentManager |  |
| activeTasks = new ConcurrentHashMap<>() | Map<String, ScheduledAgentTask> |  |
| log = LoggerFactory.getLogger(DefaultScheduledAgentManager.class) | Logger |  |
| shutdown = false | boolean |  |
| taskScheduler | TaskScheduler |  |
| lock = new ReentrantReadWriteLock() | ReentrantReadWriteLock |  |
| taskIdGenerator = new AtomicInteger(1) | AtomicInteger |  |

### Method List

| Name  | Type  | Description |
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




