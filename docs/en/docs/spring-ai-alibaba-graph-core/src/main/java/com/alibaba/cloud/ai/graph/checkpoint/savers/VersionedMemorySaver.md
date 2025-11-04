# Basic Information

|      |      |
|------|------|
| Name | VersionedMemorySaver |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/checkpoint/savers/VersionedMemorySaver.java |
| Package Name | com.alibaba.cloud.ai.graph.checkpoint.savers |
| Dependencies | ['com.alibaba.cloud.ai.graph.RunnableConfig', 'com.alibaba.cloud.ai.graph.checkpoint.BaseCheckpointSaver', 'com.alibaba.cloud.ai.graph.checkpoint.Checkpoint', 'com.alibaba.cloud.ai.graph.checkpoint.HasVersions', 'java.util.Collection', 'java.util.Collections', 'java.util.HashMap', 'java.util.Map', 'java.util.Optional', 'java.util.TreeMap', 'java.util.concurrent.locks.ReentrantLock', 'java.lang.String.format', 'java.util.Optional.ofNullable'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| VersionedMemorySaver | class |  |



## Class VersionedMemorySaver

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | VersionedMemorySaver |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| _lock = new ReentrantLock() | ReentrantLock |  |
| _checkpointsHistoryByThread = new HashMap<>() | Map<String, TreeMap<Integer, Tag>> |  |
| noVersionSaver = new MemorySaver() | MemorySaver |  |

### Method List

| Name  | Type  | Description |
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




