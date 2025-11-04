# 基础信息

|      |      |
|------|------|
| 名称 | DatabaseStore |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/store/stores/DatabaseStore.java |
| 包名 | com.alibaba.cloud.ai.graph.store.stores |
| 依赖项 | ['com.alibaba.cloud.ai.graph.store', 'com.fasterxml.jackson.databind.ObjectMapper', 'javax.sql.DataSource', 'java.sql', 'java.util', 'java.util.concurrent.locks.ReadWriteLock', 'java.util.concurrent.locks.ReentrantReadWriteLock', 'java.util.stream.Collectors'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| DatabaseStore | class |  |



## 类 DatabaseStore

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | DatabaseStore |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| lock = new ReentrantReadWriteLock() | ReadWriteLock |  |
| dataSource | DataSource |  |
| objectMapper | ObjectMapper |  |
| tableName | String |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| isEmpty | boolean |  |
| initializeTable | void |  |
| listNamespaces | List<String> |  |
| size | long |  |
| createItemId | String |  |
| putItem | void |  |
| searchItems | StoreSearchResult |  |
| deleteItem | boolean |  |
| clear | void |  |
| getItem | Optional<StoreItem> |  |
| getAllItems | List<StoreItem> |  |
| resultSetToStoreItem | StoreItem |  |




