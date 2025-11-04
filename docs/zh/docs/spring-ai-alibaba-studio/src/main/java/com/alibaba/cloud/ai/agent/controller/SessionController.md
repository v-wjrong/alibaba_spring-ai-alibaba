# 基础信息

|      |      |
|------|------|
| 名称 | SessionController |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-studio/src/main/java/com/alibaba/cloud/ai/agent/controller/SessionController.java |
| 包名 | com.alibaba.cloud.ai.agent.controller |
| 依赖项 | ['com.alibaba.cloud.ai.agent.dto.ListSessionsResponse', 'com.alibaba.cloud.ai.agent.dto.Session', 'com.alibaba.cloud.ai.agent.service.SessionService', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.http.HttpStatus', 'org.springframework.http.ResponseEntity', 'org.springframework.web.bind.annotation.DeleteMapping', 'org.springframework.web.bind.annotation.GetMapping', 'org.springframework.web.bind.annotation.PathVariable', 'org.springframework.web.bind.annotation.PostMapping', 'org.springframework.web.bind.annotation.RequestBody', 'org.springframework.web.bind.annotation.RestController', 'org.springframework.web.server.ResponseStatusException', 'java.util.Collections', 'java.util.List', 'java.util.Map', 'java.util.Objects', 'java.util.Optional', 'java.util.concurrent.ConcurrentHashMap', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'java.util.stream.Collectors.toList'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| SessionController | class |  |



## 类 SessionController

|      |      |
|------|------|
| 访问范围 | @RestController;public |
| 类型 | class |
| 名称 | SessionController |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| EVAL_SESSION_ID_PREFIX = "ADK_EVAL_" | String |  |
| sessionService | SessionService |  |
| log = LoggerFactory.getLogger(SessionController.class) | Logger |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| deleteSession | ResponseEntity<Void> |  |
| createSession | Session |  |
| getSession | Session |  |
| listSessions | List<Session> |  |
| findSessionOrThrow | Session |  |
| createSessionWithId | Session |  |




