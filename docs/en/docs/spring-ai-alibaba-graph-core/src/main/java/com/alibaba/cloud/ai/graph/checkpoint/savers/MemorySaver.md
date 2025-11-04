# Basic Information

|      |      |
|------|------|
| Name | MemorySaver |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/checkpoint/savers/MemorySaver.java |
| Package Name | com.alibaba.cloud.ai.graph.checkpoint.savers |
| Dependencies | ['com.alibaba.cloud.ai.graph.RunnableConfig', 'com.alibaba.cloud.ai.graph.checkpoint.BaseCheckpointSaver', 'com.alibaba.cloud.ai.graph.checkpoint.Checkpoint', 'com.alibaba.cloud.ai.graph.utils.TryFunction', 'java.util', 'java.util.concurrent.locks.ReentrantLock', 'java.util.stream.IntStream', 'java.lang.String.format'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| MemorySaver | class |  |



## Class MemorySaver

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | MemorySaver |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| _lock = new ReentrantLock() | ReentrantLock |  |
| _checkpointsByThread = new HashMap<>() | Map<String, LinkedList<Checkpoint>> |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| insertedCheckpoint | void |  |
| loadedCheckpoints | LinkedList<Checkpoint> |  |
| get | Optional<Checkpoint> |  |
| releasedCheckpoints | void |  |
| remove | Collection<Checkpoint> |  |
| get_checkpointsByThread | Map<String, LinkedList<Checkpoint>> |  |
| clear | boolean |  |
| put | RunnableConfig |  |
| release | Tag |  |
| loadOrInitCheckpoints | T |  |
| updatedCheckpoint | void |  |
| list | Collection<Checkpoint> |  |




