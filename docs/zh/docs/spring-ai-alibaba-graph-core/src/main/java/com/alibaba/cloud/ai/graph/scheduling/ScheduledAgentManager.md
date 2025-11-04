# 基础信息

|      |      |
|------|------|
| 名称 | ScheduledAgentManager |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/scheduling/ScheduledAgentManager.java |
| 包名 | com.alibaba.cloud.ai.graph.scheduling |
| 依赖项 | ['java.util.Optional', 'java.util.Set', 'org.springframework.scheduling.TaskScheduler'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| ScheduledAgentManager | interface |  |



## 类 ScheduledAgentManager

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | interface |
| 名称 | ScheduledAgentManager |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| isShutdown | boolean |  |
| shutdown | void |  |
| getAllActiveTaskIds | Set<String> |  |
| getTask | Optional<ScheduledAgentTask> |  |
| unregisterTask | boolean |  |
| getActiveTaskCount | int |  |
| registerTask | String |  |
| getTaskScheduler | TaskScheduler |  |




