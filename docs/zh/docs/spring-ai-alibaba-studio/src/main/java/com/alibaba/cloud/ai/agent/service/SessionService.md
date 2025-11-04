# 基础信息

|      |      |
|------|------|
| 名称 | SessionService |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-studio/src/main/java/com/alibaba/cloud/ai/agent/service/SessionService.java |
| 包名 | com.alibaba.cloud.ai.agent.service |
| 依赖项 | ['com.alibaba.cloud.ai.agent.dto.ListSessionsResponse', 'com.alibaba.cloud.ai.agent.dto.Session', 'java.util.Map', 'java.util.Optional', 'reactor.core.publisher.Mono'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| SessionService | interface |  |



## 类 SessionService

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | interface |
| 名称 | SessionService |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getSession | Mono<Optional<Session>> |  |
| createSession | Mono<Session> |  |
| deleteSession | Mono<Void> |  |
| listSessions | Mono<ListSessionsResponse> |  |




