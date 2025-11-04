# 基础信息

|      |      |
|------|------|
| 名称 | MemorySaver |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/checkpoint/savers/MemorySaver.java |
| 包名 | com.alibaba.cloud.ai.graph.checkpoint.savers |
| 依赖项 | ['com.alibaba.cloud.ai.graph.RunnableConfig', 'com.alibaba.cloud.ai.graph.checkpoint.BaseCheckpointSaver', 'com.alibaba.cloud.ai.graph.checkpoint.Checkpoint', 'com.alibaba.cloud.ai.graph.utils.TryFunction', 'java.util', 'java.util.concurrent.locks.ReentrantLock', 'java.util.stream.IntStream', 'java.lang.String.format'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| MemorySaver | class |  |



## 类 MemorySaver

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | MemorySaver |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| _lock = new ReentrantLock() | ReentrantLock |  |
| _checkpointsByThread = new HashMap<>() | Map<String, LinkedList<Checkpoint>> |  |

### 方法列表

| 名称  | 类型  | 说明 |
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




