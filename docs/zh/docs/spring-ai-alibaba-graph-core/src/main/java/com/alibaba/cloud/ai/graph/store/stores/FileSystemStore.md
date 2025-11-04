# 基础信息

|      |      |
|------|------|
| 名称 | FileSystemStore |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/store/stores/FileSystemStore.java |
| 包名 | com.alibaba.cloud.ai.graph.store.stores |
| 依赖项 | ['com.alibaba.cloud.ai.graph.store', 'com.fasterxml.jackson.databind.ObjectMapper', 'java.io.IOException', 'java.nio.file', 'java.util', 'java.util.concurrent.locks.ReadWriteLock', 'java.util.concurrent.locks.ReentrantReadWriteLock', 'java.util.stream.Collectors'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| FileSystemStore | class |  |



## 类 FileSystemStore

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | FileSystemStore |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| lock = new ReentrantReadWriteLock() | ReadWriteLock |  |
| rootPath | Path |  |
| objectMapper | ObjectMapper |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| deleteItem | boolean |  |
| matchesNamespacePrefix | boolean |  |
| listNamespaces | List<String> |  |
| clear | void |  |
| ensureDirectoryExists | void |  |
| matchesMaxDepth | boolean |  |
| getItem | Optional<StoreItem> |  |
| createItemPath | Path |  |
| searchItems | StoreSearchResult |  |
| isDirectoryEmpty | boolean |  |
| cleanupEmptyDirectories | void |  |
| isEmpty | boolean |  |
| initializeRootDirectory | void |  |
| scanDirectoriesForNamespaces | void |  |
| size | long |  |
| getAllItems | List<StoreItem> |  |
| putItem | void |  |
| deleteDirectoryRecursively | void |  |




