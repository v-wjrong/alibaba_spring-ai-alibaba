# 基础信息

|      |      |
|------|------|
| 名称 | AppenderChannel |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/state/AppenderChannel.java |
| 包名 | com.alibaba.cloud.ai.graph.state |
| 依赖项 | ['org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'java.util.ArrayList', 'java.util.Arrays', 'java.util.List', 'java.util.Optional', 'java.util.function.Supplier', 'java.util.Collections.unmodifiableList', 'java.util.Optional.ofNullable'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| AppenderChannel | class |  |



## 类 AppenderChannel

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | AppenderChannel |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| log = LoggerFactory.getLogger(AppenderChannel.class) | Logger |  |
| defaultProvider | Supplier<List<T>> |  |
| reducer | Reducer<List<T>> |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| evaluateRemoval | RemoveData<T> |  |
| removeFromList | void |  |
| getReducer | Optional<Reducer<List<T>>> |  |
| remove | List<T> |  |
| of | AppenderChannel<T> |  |
| getDefault | Optional<Supplier<List<T>>> |  |
| update | Object |  |




