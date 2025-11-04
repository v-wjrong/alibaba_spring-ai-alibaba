# Basic Information

|      |      |
|------|------|
| Name | AsyncGenerator |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/async/AsyncGenerator.java |
| Package Name | com.alibaba.cloud.ai.graph.async |
| Dependencies | ['com.alibaba.cloud.ai.graph.async.internal.UnmodifiableDeque', 'java.util', 'java.util.concurrent.CompletableFuture', 'java.util.concurrent.Executor', 'java.util.concurrent.atomic.AtomicReference', 'java.util.function.BiConsumer', 'java.util.function.Consumer', 'java.util.function.Function', 'java.util.stream.Stream', 'java.util.stream.StreamSupport', 'java.util.Optional.ofNullable', 'java.util.concurrent.CompletableFuture.completedFuture'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| InternalIterator | class |  |
| AsyncGenerator | interface |  |



## Class InternalIterator

|      |      |
|------|------|
| Access Modifier | @Deprecated |
| Type | class |
| Name | InternalIterator |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| delegate | AsyncGenerator<E> |  |
| currentFetchedData | AtomicReference<AsyncGenerator.Data<E>> |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| resultValue | Optional<Object> |  |
| hasNext | boolean |  |
| next | E |  |



## Class AsyncGenerator

|      |      |
|------|------|
| Access Modifier | @Deprecated;public |
| Type | interface |
| Name | AsyncGenerator |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|

### Method List

| Name  | Type  | Description |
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




