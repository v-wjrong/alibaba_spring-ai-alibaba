# 基础信息

|      |      |
|------|------|
| 名称 | GraphRunner |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/GraphRunner.java |
| 包名 | com.alibaba.cloud.ai.graph |
| 依赖项 | ['com.alibaba.cloud.ai.graph.executor.MainGraphExecutor', 'reactor.core.publisher.Flux', 'java.util.Optional', 'java.util.concurrent.atomic.AtomicReference'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| GraphRunner | class |  |



## 类 GraphRunner

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | GraphRunner |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| config | RunnableConfig |  |
| mainGraphExecutor | MainGraphExecutor |  |
| resultValue = new AtomicReference<>() | AtomicReference<Object> |  |
| compiledGraph | CompiledGraph |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| run | Flux<GraphResponse<NodeOutput>> |  |
| resultValue | Optional<Object> |  |




