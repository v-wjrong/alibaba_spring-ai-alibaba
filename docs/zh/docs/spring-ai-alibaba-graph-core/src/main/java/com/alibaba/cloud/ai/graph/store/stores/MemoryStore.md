# 基础信息

|      |      |
|------|------|
| 名称 | MemoryStore |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/store/stores/MemoryStore.java |
| 包名 | com.alibaba.cloud.ai.graph.store.stores |
| 依赖项 | ['com.alibaba.cloud.ai.graph.store', 'java.util', 'java.util.concurrent.ConcurrentHashMap', 'java.util.concurrent.locks.ReadWriteLock', 'java.util.concurrent.locks.ReentrantReadWriteLock', 'java.util.stream.Collectors'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| MemoryStore | class |  |



## 类 MemoryStore

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | MemoryStore |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| storage = new ConcurrentHashMap<>() | Map<String, StoreItem> |  |
| lock = new ReentrantReadWriteLock() | ReadWriteLock |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getItem | Optional<StoreItem> |  |
| size | long |  |
| searchItems | StoreSearchResult |  |
| clear | void |  |
| putItem | void |  |
| deleteItem | boolean |  |
| listNamespaces | List<String> |  |
| isEmpty | boolean |  |




