# 基础信息

|      |      |
|------|------|
| 名称 | AsyncGenerator |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/async/AsyncGenerator.java |
| 包名 | com.alibaba.cloud.ai.graph.async |
| 依赖项 | ['com.alibaba.cloud.ai.graph.async.internal.UnmodifiableDeque', 'java.util', 'java.util.concurrent.CompletableFuture', 'java.util.concurrent.Executor', 'java.util.concurrent.atomic.AtomicReference', 'java.util.function.BiConsumer', 'java.util.function.Consumer', 'java.util.function.Function', 'java.util.stream.Stream', 'java.util.stream.StreamSupport', 'java.util.Optional.ofNullable', 'java.util.concurrent.CompletableFuture.completedFuture'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| InternalIterator | class |  |
| AsyncGenerator | interface |  |



## 类 InternalIterator

|      |      |
|------|------|
| 访问范围 | @Deprecated |
| 类型 | class |
| 名称 | InternalIterator |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| delegate | AsyncGenerator<E> |  |
| currentFetchedData | AtomicReference<AsyncGenerator.Data<E>> |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| resultValue | Optional<Object> |  |
| hasNext | boolean |  |
| next | E |  |



## 类 AsyncGenerator

|      |      |
|------|------|
| 访问范围 | @Deprecated;public |
| 类型 | interface |
| 名称 | AsyncGenerator |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| empty | AsyncGenerator<E> |  |
| iterator | Iterator<E> |  |
| toCompletableFuture | CompletableFuture<Object> |  |
| next | Data<E> |  |
| async | AsyncGeneratorOperators<E> |  |
| resultValue | Optional<Object> |  |
| stream | Stream<E> |  |
| resultValue | Optional<Object> |  |
| map | AsyncGenerator<U> |  |
| collect | AsyncGenerator<U> |  |
| map | AsyncGenerator<U> |  |
| collect | AsyncGenerator<U> |  |
| fromFlux | AsyncGenerator<E> |  |




