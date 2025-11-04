# Basic Information

|      |      |
|------|------|
| Name | MemoryStore |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/store/stores/MemoryStore.java |
| Package Name | com.alibaba.cloud.ai.graph.store.stores |
| Dependencies | ['com.alibaba.cloud.ai.graph.store', 'java.util', 'java.util.concurrent.ConcurrentHashMap', 'java.util.concurrent.locks.ReadWriteLock', 'java.util.concurrent.locks.ReentrantReadWriteLock', 'java.util.stream.Collectors'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| MemoryStore | class |  |



## Class MemoryStore

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | MemoryStore |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| storage = new ConcurrentHashMap<>() | Map<String, StoreItem> |  |
| lock = new ReentrantReadWriteLock() | ReadWriteLock |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getItem | Optional<StoreItem> |  |
| size | long |  |
| searchItems | StoreSearchResult |  |
| clear | void |  |
| putItem | void |  |
| deleteItem | boolean |  |
| listNamespaces | List<String> |  |
| isEmpty | boolean |  |




