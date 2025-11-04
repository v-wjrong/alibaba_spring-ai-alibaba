# 基础信息

|      |      |
|------|------|
| 名称 | VersionedMemorySaver |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/checkpoint/savers/VersionedMemorySaver.java |
| 包名 | com.alibaba.cloud.ai.graph.checkpoint.savers |
| 依赖项 | ['com.alibaba.cloud.ai.graph.RunnableConfig', 'com.alibaba.cloud.ai.graph.checkpoint.BaseCheckpointSaver', 'com.alibaba.cloud.ai.graph.checkpoint.Checkpoint', 'com.alibaba.cloud.ai.graph.checkpoint.HasVersions', 'java.util.Collection', 'java.util.Collections', 'java.util.HashMap', 'java.util.Map', 'java.util.Optional', 'java.util.TreeMap', 'java.util.concurrent.locks.ReentrantLock', 'java.lang.String.format', 'java.util.Optional.ofNullable'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| VersionedMemorySaver | class |  |



## 类 VersionedMemorySaver

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | VersionedMemorySaver |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| _lock = new ReentrantLock() | ReentrantLock |  |
| _checkpointsHistoryByThread = new HashMap<>() | Map<String, TreeMap<Integer, Tag>> |  |
| noVersionSaver = new MemorySaver() | MemorySaver |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getTagByVersion | Optional<Tag> |  |
| getCheckpointsByVersion | Collection<Checkpoint> |  |
| list | Collection<Checkpoint> |  |
| getCheckpointHistoryByThread | Optional<TreeMap<Integer, Tag>> |  |
| get | Optional<Checkpoint> |  |
| put | RunnableConfig |  |
| clear | boolean |  |
| release | Tag |  |
| lastVersionByThreadId | Optional<Integer> |  |
| versionsByThreadId | Collection<Integer> |  |




