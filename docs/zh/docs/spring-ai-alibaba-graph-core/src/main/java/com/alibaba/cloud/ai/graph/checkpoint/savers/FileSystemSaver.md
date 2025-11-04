# 基础信息

|      |      |
|------|------|
| 名称 | FileSystemSaver |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/checkpoint/savers/FileSystemSaver.java |
| 包名 | com.alibaba.cloud.ai.graph.checkpoint.savers |
| 依赖项 | ['com.alibaba.cloud.ai.graph.RunnableConfig', 'com.alibaba.cloud.ai.graph.checkpoint.Checkpoint', 'com.alibaba.cloud.ai.graph.serializer.Serializer', 'com.alibaba.cloud.ai.graph.serializer.StateSerializer', 'com.alibaba.cloud.ai.graph.serializer.check_point.CheckPointSerializer', 'java.io.File', 'java.io.IOException', 'java.io.ObjectInputStream', 'java.io.ObjectOutputStream', 'java.nio.file.Files', 'java.nio.file.Path', 'java.nio.file.Paths', 'java.nio.file.StandardCopyOption', 'java.util.LinkedList', 'java.util.Objects', 'java.util.regex.Matcher', 'java.util.regex.Pattern', 'java.lang.String.format'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| FileSystemSaver | class |  |



## 类 FileSystemSaver

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | FileSystemSaver |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| log = org.slf4j.LoggerFactory.getLogger(FileSystemSaver.class) | org.slf4j.Logger |  |
| serializer | Serializer<Checkpoint> |  |
| EXTENSION = ".saver" | String |  |
| targetFolder | Path |  |

### 方法列表

| 名称  | 类型  | 说明 |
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




