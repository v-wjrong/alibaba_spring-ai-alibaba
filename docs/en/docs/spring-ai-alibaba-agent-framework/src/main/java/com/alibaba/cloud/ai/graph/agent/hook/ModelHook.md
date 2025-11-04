# Basic Information

|      |      |
|------|------|
| Name | ModelHook |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/hook/ModelHook.java |
| Package Name | com.alibaba.cloud.ai.graph.agent.hook |
| Dependencies | ['com.alibaba.cloud.ai.graph.OverAllState', 'com.alibaba.cloud.ai.graph.RunnableConfig', 'java.util.Map', 'java.util.concurrent.CompletableFuture'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| ModelHook | interface |  |



## Class ModelHook

|      |      |
|------|------|
| Access Modifier | public |
| Type | interface |
| Name | ModelHook |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| beforeModel | CompletableFuture<Map<String, Object>> |  |
| getHookType | HookType |  |
| afterModel | CompletableFuture<Map<String, Object>> |  |




