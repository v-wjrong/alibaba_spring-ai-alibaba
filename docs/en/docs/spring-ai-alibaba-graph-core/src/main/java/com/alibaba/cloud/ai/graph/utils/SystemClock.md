# Basic Information

|      |      |
|------|------|
| Name | SystemClock |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/utils/SystemClock.java |
| Package Name | com.alibaba.cloud.ai.graph.utils |
| Dependencies | ['java.sql.Timestamp', 'java.util.concurrent.Executors', 'java.util.concurrent.ScheduledExecutorService', 'java.util.concurrent.TimeUnit', 'java.util.concurrent.atomic.AtomicLong'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| SystemClock | class |  |



## Class SystemClock

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | SystemClock |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| now | AtomicLong |  |
| period | long |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| scheduleClockUpdating | void |  |
| currentTimeMillis | long |  |
| now | long |  |
| nowDate | String |  |
| instance | SystemClock |  |




