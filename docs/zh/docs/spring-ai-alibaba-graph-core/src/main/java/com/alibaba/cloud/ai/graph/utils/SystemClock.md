# 基础信息

|      |      |
|------|------|
| 名称 | SystemClock |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/utils/SystemClock.java |
| 包名 | com.alibaba.cloud.ai.graph.utils |
| 依赖项 | ['java.sql.Timestamp', 'java.util.concurrent.Executors', 'java.util.concurrent.ScheduledExecutorService', 'java.util.concurrent.TimeUnit', 'java.util.concurrent.atomic.AtomicLong'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| SystemClock | class |  |



## 类 SystemClock

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | SystemClock |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| now | AtomicLong |  |
| period | long |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| scheduleClockUpdating | void |  |
| currentTimeMillis | long |  |
| now | long |  |
| nowDate | String |  |
| instance | SystemClock |  |




