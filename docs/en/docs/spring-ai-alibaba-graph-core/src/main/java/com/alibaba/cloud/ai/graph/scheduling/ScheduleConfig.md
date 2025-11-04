# Basic Information

|      |      |
|------|------|
| Name | ScheduleConfig |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/scheduling/ScheduleConfig.java |
| Package Name | com.alibaba.cloud.ai.graph.scheduling |
| Dependencies | ['java.time.Duration', 'java.util.ArrayList', 'java.util.HashMap', 'java.util.List', 'java.util.Map', 'java.util.function.Function', 'com.alibaba.cloud.ai.graph.RunnableConfig', 'org.springframework.scheduling.Trigger'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| ScheduleConfig | class |  |



## Class ScheduleConfig

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | ScheduleConfig |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| retryPredicate | Function<Exception, Boolean> |  |
| listeners | List<ScheduleLifecycleListener> |  |
| fixedRate | Long |  |
| mode | ScheduleMode |  |
| fixedDelay | Long |  |
| trigger | Trigger |  |
| maxRetries | int |  |
| cronExpression | String |  |
| initialDelay | Long |  |
| runnableConfig | RunnableConfig |  |
| inputs | Map<String, Object> |  |
| retryDelay | Duration |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getMaxRetries | int |  |
| getRetryDelay | Duration |  |
| getRetryPredicate | Function<Exception, Boolean> |  |
| getListeners | List<ScheduleLifecycleListener> |  |
| builder | Builder |  |
| getFixedRate | Long |  |
| getFixedDelay | Long |  |
| getMode | ScheduleMode |  |
| getInputs | Map<String, Object> |  |
| getRunnableConfig | RunnableConfig |  |
| getInitialDelay | Long |  |
| getTrigger | Trigger |  |
| getCronExpression | String |  |




