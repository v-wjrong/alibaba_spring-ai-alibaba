# 基础信息

|      |      |
|------|------|
| 名称 | ScheduleConfig |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/scheduling/ScheduleConfig.java |
| 包名 | com.alibaba.cloud.ai.graph.scheduling |
| 依赖项 | ['java.time.Duration', 'java.util.ArrayList', 'java.util.HashMap', 'java.util.List', 'java.util.Map', 'java.util.function.Function', 'com.alibaba.cloud.ai.graph.RunnableConfig', 'org.springframework.scheduling.Trigger'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| ScheduleConfig | class |  |



## 类 ScheduleConfig

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | ScheduleConfig |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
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

### 方法列表

| 名称  | 类型  | 说明 |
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




