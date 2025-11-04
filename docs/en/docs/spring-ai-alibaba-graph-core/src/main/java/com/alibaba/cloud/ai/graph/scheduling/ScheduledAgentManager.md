# Basic Information

|      |      |
|------|------|
| Name | ScheduledAgentManager |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/scheduling/ScheduledAgentManager.java |
| Package Name | com.alibaba.cloud.ai.graph.scheduling |
| Dependencies | ['java.util.Optional', 'java.util.Set', 'org.springframework.scheduling.TaskScheduler'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| ScheduledAgentManager | interface |  |



## Class ScheduledAgentManager

|      |      |
|------|------|
| Access Modifier | public |
| Type | interface |
| Name | ScheduledAgentManager |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| isShutdown | boolean |  |
| shutdown | void |  |
| getAllActiveTaskIds | Set<String> |  |
| getTask | Optional<ScheduledAgentTask> |  |
| unregisterTask | boolean |  |
| getActiveTaskCount | int |  |
| registerTask | String |  |
| getTaskScheduler | TaskScheduler |  |




