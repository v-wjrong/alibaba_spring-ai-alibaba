# 基础信息

|      |      |
|------|------|
| 名称 | ModelHook |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/hook/ModelHook.java |
| 包名 | com.alibaba.cloud.ai.graph.agent.hook |
| 依赖项 | ['com.alibaba.cloud.ai.graph.OverAllState', 'com.alibaba.cloud.ai.graph.RunnableConfig', 'java.util.Map', 'java.util.concurrent.CompletableFuture'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| ModelHook | interface |  |



## 类 ModelHook

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | interface |
| 名称 | ModelHook |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| beforeModel | CompletableFuture<Map<String, Object>> |  |
| getHookType | HookType |  |
| afterModel | CompletableFuture<Map<String, Object>> |  |




