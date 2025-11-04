# 基础信息

|      |      |
|------|------|
| 名称 | ScheduledAgentTask |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/scheduling/ScheduledAgentTask.java |
| 包名 | com.alibaba.cloud.ai.graph.scheduling |
| 依赖项 | ['java.time.Duration', 'java.time.Instant', 'java.util.Map', 'java.util.Optional', 'java.util.concurrent.ScheduledFuture', 'com.alibaba.cloud.ai.graph.CompiledGraph', 'com.alibaba.cloud.ai.graph.OverAllState', 'com.alibaba.cloud.ai.graph.OverAllStateBuilder', 'com.alibaba.cloud.ai.graph.RunnableConfig', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'org.springframework.scheduling.TaskScheduler', 'org.springframework.scheduling.support.CronTrigger'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| ScheduledAgentTask | class |  |



## 类 ScheduledAgentTask

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | ScheduledAgentTask |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| started = false | boolean |  |
| taskScheduler | TaskScheduler |  |
| taskId | String |  |
| stopped = false | boolean |  |
| graph | CompiledGraph |  |
| config | ScheduleConfig |  |
| scheduledFuture | ScheduledFuture<?> |  |
| log = LoggerFactory.getLogger(CompiledGraph.class) | Logger |  |

### 方法列表

| 名称  | 类型  | 说明 |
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




