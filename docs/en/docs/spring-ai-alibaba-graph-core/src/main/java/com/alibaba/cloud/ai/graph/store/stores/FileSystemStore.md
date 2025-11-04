# Basic Information

|      |      |
|------|------|
| Name | FileSystemStore |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/store/stores/FileSystemStore.java |
| Package Name | com.alibaba.cloud.ai.graph.store.stores |
| Dependencies | ['com.alibaba.cloud.ai.graph.store', 'com.fasterxml.jackson.databind.ObjectMapper', 'java.io.IOException', 'java.nio.file', 'java.util', 'java.util.concurrent.locks.ReadWriteLock', 'java.util.concurrent.locks.ReentrantReadWriteLock', 'java.util.stream.Collectors'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| FileSystemStore | class |  |



## Class FileSystemStore

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | FileSystemStore |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| lock = new ReentrantReadWriteLock() | ReadWriteLock |  |
| rootPath | Path |  |
| objectMapper | ObjectMapper |  |

### Method List

| Name  | Type  | Description |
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




