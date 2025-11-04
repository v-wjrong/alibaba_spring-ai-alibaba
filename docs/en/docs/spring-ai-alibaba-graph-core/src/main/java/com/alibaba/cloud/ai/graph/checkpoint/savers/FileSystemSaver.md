# Basic Information

|      |      |
|------|------|
| Name | FileSystemSaver |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/checkpoint/savers/FileSystemSaver.java |
| Package Name | com.alibaba.cloud.ai.graph.checkpoint.savers |
| Dependencies | ['com.alibaba.cloud.ai.graph.RunnableConfig', 'com.alibaba.cloud.ai.graph.checkpoint.Checkpoint', 'com.alibaba.cloud.ai.graph.serializer.Serializer', 'com.alibaba.cloud.ai.graph.serializer.StateSerializer', 'com.alibaba.cloud.ai.graph.serializer.check_point.CheckPointSerializer', 'java.io.File', 'java.io.IOException', 'java.io.ObjectInputStream', 'java.io.ObjectOutputStream', 'java.nio.file.Files', 'java.nio.file.Path', 'java.nio.file.Paths', 'java.nio.file.StandardCopyOption', 'java.util.LinkedList', 'java.util.Objects', 'java.util.regex.Matcher', 'java.util.regex.Pattern', 'java.lang.String.format'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| FileSystemSaver | class |  |



## Class FileSystemSaver

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | FileSystemSaver |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| log = org.slf4j.LoggerFactory.getLogger(FileSystemSaver.class) | org.slf4j.Logger |  |
| serializer | Serializer<Checkpoint> |  |
| EXTENSION = ".saver" | String |  |
| targetFolder | Path |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| loadedCheckpoints | LinkedList<Checkpoint> |  |
| getFile | File |  |
| getBaseName | String |  |
| serialize | void |  |
| getPath | Path |  |
| deleteFile | boolean |  |
| releasedCheckpoints | void |  |
| updatedCheckpoint | void |  |
| insertedCheckpoint | void |  |
| deserialize | void |  |




