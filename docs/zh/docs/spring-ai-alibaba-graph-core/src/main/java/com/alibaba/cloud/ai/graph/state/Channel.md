# 基础信息

|      |      |
|------|------|
| 名称 | Channel |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/state/Channel.java |
| 包名 | com.alibaba.cloud.ai.graph.state |
| 依赖项 | ['java.util.Optional', 'java.util.function.Supplier', 'java.util.Optional.ofNullable'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| BaseChannel | class |  |
| Channel | interface |  |



## 类 BaseChannel

|      |      |
|------|------|
| 访问范围 |  |
| 类型 | class |
| 名称 | BaseChannel |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| reducer | Reducer<T> |  |
| defaultProvider | Supplier<T> |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getDefault | Optional<Supplier<T>> |  |
| getReducer | Optional<Reducer<T>> |  |



## 类 Channel

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | interface |
| 名称 | Channel |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| update | Object |  |
| getDefault | Optional<Supplier<T>> |  |
| of | Channel<T> |  |
| of | Channel<T> |  |
| of | Channel<T> |  |
| getReducer | Optional<Reducer<T>> |  |




