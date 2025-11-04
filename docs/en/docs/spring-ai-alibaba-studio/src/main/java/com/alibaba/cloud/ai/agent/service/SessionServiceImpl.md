# Basic Information

|      |      |
|------|------|
| Name | SessionServiceImpl |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-studio/src/main/java/com/alibaba/cloud/ai/agent/service/SessionServiceImpl.java |
| Package Name | com.alibaba.cloud.ai.agent.service |
| Dependencies | ['com.alibaba.cloud.ai.agent.dto.ListSessionsResponse', 'com.alibaba.cloud.ai.agent.dto.Session', 'org.springframework.stereotype.Service', 'java.time.Instant', 'java.util.List', 'java.util.Map', 'java.util.Optional', 'java.util.UUID', 'java.util.concurrent.ConcurrentHashMap', 'java.util.stream.Collectors', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'reactor.core.publisher.Mono'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| SessionServiceImpl | class |  |



## Class SessionServiceImpl

|      |      |
|------|------|
| Access Modifier | @Service;public |
| Type | class |
| Name | SessionServiceImpl |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| sessionStates = new ConcurrentHashMap<>() | Map<String, Map<String, Object>> |  |
| sessions = new ConcurrentHashMap<>() | Map<String, Session> |  |
| log = LoggerFactory.getLogger(SessionServiceImpl.class) | Logger |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| createSession | Mono<Session> |  |
| getSessionState | Map<String, Object> |  |
| updateSessionState | void |  |
| getSession | Mono<Optional<Session>> |  |
| listSessions | Mono<ListSessionsResponse> |  |
| deleteSession | Mono<Void> |  |
| buildKey | String |  |
| buildKeyPrefix | String |  |
| generateSessionId | String |  |




