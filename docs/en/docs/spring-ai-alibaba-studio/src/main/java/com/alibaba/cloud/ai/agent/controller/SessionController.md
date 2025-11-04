# Basic Information

|      |      |
|------|------|
| Name | SessionController |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-studio/src/main/java/com/alibaba/cloud/ai/agent/controller/SessionController.java |
| Package Name | com.alibaba.cloud.ai.agent.controller |
| Dependencies | ['com.alibaba.cloud.ai.agent.dto.ListSessionsResponse', 'com.alibaba.cloud.ai.agent.dto.Session', 'com.alibaba.cloud.ai.agent.service.SessionService', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.http.HttpStatus', 'org.springframework.http.ResponseEntity', 'org.springframework.web.bind.annotation.DeleteMapping', 'org.springframework.web.bind.annotation.GetMapping', 'org.springframework.web.bind.annotation.PathVariable', 'org.springframework.web.bind.annotation.PostMapping', 'org.springframework.web.bind.annotation.RequestBody', 'org.springframework.web.bind.annotation.RestController', 'org.springframework.web.server.ResponseStatusException', 'java.util.Collections', 'java.util.List', 'java.util.Map', 'java.util.Objects', 'java.util.Optional', 'java.util.concurrent.ConcurrentHashMap', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'java.util.stream.Collectors.toList'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| SessionController | class |  |



## Class SessionController

|      |      |
|------|------|
| Access Modifier | @RestController;public |
| Type | class |
| Name | SessionController |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| EVAL_SESSION_ID_PREFIX = "ADK_EVAL_" | String |  |
| sessionService | SessionService |  |
| log = LoggerFactory.getLogger(SessionController.class) | Logger |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| deleteSession | ResponseEntity<Void> |  |
| createSession | Session |  |
| getSession | Session |  |
| listSessions | List<Session> |  |
| findSessionOrThrow | Session |  |
| createSessionWithId | Session |  |




