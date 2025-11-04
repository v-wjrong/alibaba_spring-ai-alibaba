# 基础信息

|      |      |
|------|------|
| 名称 | GeneratorSubscriber |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/async/internal/reactive/GeneratorSubscriber.java |
| 包名 | com.alibaba.cloud.ai.graph.async.internal.reactive |
| 依赖项 | ['com.alibaba.cloud.ai.graph.async.AsyncGenerator', 'com.alibaba.cloud.ai.graph.async.AsyncGeneratorQueue', 'java.util.Optional', 'java.util.concurrent.BlockingQueue', 'java.util.concurrent.Flow', 'java.util.function.Supplier'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| GeneratorSubscriber | class |  |



## 类 GeneratorSubscriber

|      |      |
|------|------|
| 访问范围 | @Deprecated;public |
| 类型 | class |
| 名称 | GeneratorSubscriber |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| mapResult | Supplier<Object> |  |
| delegate | AsyncGeneratorQueue.Generator<T> |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| mapResult | Optional<Supplier<Object>> |  |
| onNext | void |  |
| onSubscribe | void |  |
| onError | void |  |
| onComplete | void |  |
| next | Data<T> |  |




