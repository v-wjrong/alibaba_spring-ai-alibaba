# Basic Information

|      |      |
|------|------|
| Name | SessionService |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-studio/src/main/java/com/alibaba/cloud/ai/agent/service/SessionService.java |
| Package Name | com.alibaba.cloud.ai.agent.service |
| Dependencies | ['com.alibaba.cloud.ai.agent.dto.ListSessionsResponse', 'com.alibaba.cloud.ai.agent.dto.Session', 'java.util.Map', 'java.util.Optional', 'reactor.core.publisher.Mono'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| SessionService | interface |  |



## Class SessionService

|      |      |
|------|------|
| Access Modifier | public |
| Type | interface |
| Name | SessionService |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getSession | Mono<Optional<Session>> |  |
| createSession | Mono<Session> |  |
| deleteSession | Mono<Void> |  |
| listSessions | Mono<ListSessionsResponse> |  |




