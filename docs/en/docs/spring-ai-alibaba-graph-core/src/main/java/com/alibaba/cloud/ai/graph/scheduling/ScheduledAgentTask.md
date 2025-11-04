# Basic Information

|      |      |
|------|------|
| Name | ScheduledAgentTask |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/scheduling/ScheduledAgentTask.java |
| Package Name | com.alibaba.cloud.ai.graph.scheduling |
| Dependencies | ['java.time.Duration', 'java.time.Instant', 'java.util.Map', 'java.util.Optional', 'java.util.concurrent.ScheduledFuture', 'com.alibaba.cloud.ai.graph.CompiledGraph', 'com.alibaba.cloud.ai.graph.OverAllState', 'com.alibaba.cloud.ai.graph.OverAllStateBuilder', 'com.alibaba.cloud.ai.graph.RunnableConfig', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'org.springframework.scheduling.TaskScheduler', 'org.springframework.scheduling.support.CronTrigger'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| ScheduledAgentTask | class |  |



## Class ScheduledAgentTask

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | ScheduledAgentTask |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| started = false | boolean |  |
| taskScheduler | TaskScheduler |  |
| taskId | String |  |
| stopped = false | boolean |  |
| graph | CompiledGraph |  |
| config | ScheduleConfig |  |
| scheduledFuture | ScheduledFuture<?> |  |
| log = LoggerFactory.getLogger(CompiledGraph.class) | Logger |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| createInitialState | OverAllState |  |
| start | ScheduledAgentTask |  |
| executeGraph | void |  |
| execute | void |  |
| notifyListeners | void |  |
| stop | void |  |
| notifyListeners | void |  |
| isStarted | boolean |  |
| isStopped | boolean |  |
| getTaskId | String |  |
| getName | String |  |




