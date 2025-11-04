# Basic Information

|      |      |
|------|------|
| Name | A2aServerHandlerAutoConfiguration |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-boot-starters/spring-ai-alibaba-starter-a2a-nacos/src/main/java/com/alibaba/cloud/ai/a2a/autoconfigure/server/A2aServerHandlerAutoConfiguration.java |
| Package Name | com.alibaba.cloud.ai.a2a.autoconfigure.server |
| Dependencies | ['com.alibaba.cloud.ai.a2a.autoconfigure.A2aServerProperties', 'com.alibaba.cloud.ai.graph.agent.Agent', 'com.alibaba.cloud.ai.graph.agent.ReactAgent', 'com.alibaba.cloud.ai.graph.agent.a2a.A2aRemoteAgent', 'com.alibaba.cloud.ai.a2a.core.server.A2aServerExecutorProvider', 'com.alibaba.cloud.ai.a2a.core.server.DefaultA2aServerExecutorProvider', 'com.alibaba.cloud.ai.a2a.core.server.GraphAgentExecutor', 'com.alibaba.cloud.ai.a2a.core.server.JsonRpcA2aRequestHandler', 'com.alibaba.cloud.ai.a2a.core.server.ServerTypeEnum', 'org.springframework.boot.autoconfigure.AutoConfiguration', 'org.springframework.boot.autoconfigure.condition.ConditionalOnBean', 'org.springframework.boot.autoconfigure.condition.ConditionalOnMissingBean', 'org.springframework.boot.autoconfigure.condition.ConditionalOnProperty', 'org.springframework.boot.context.properties.EnableConfigurationProperties', 'org.springframework.context.annotation.Bean', 'io.a2a.server.agentexecution.AgentExecutor', 'io.a2a.server.events.InMemoryQueueManager', 'io.a2a.server.events.QueueManager', 'io.a2a.server.requesthandlers.DefaultRequestHandler', 'io.a2a.server.requesthandlers.JSONRPCHandler', 'io.a2a.server.requesthandlers.RequestHandler', 'io.a2a.server.tasks.BasePushNotificationSender', 'io.a2a.server.tasks.InMemoryPushNotificationConfigStore', 'io.a2a.server.tasks.InMemoryTaskStore', 'io.a2a.server.tasks.PushNotificationConfigStore', 'io.a2a.server.tasks.PushNotificationSender', 'io.a2a.server.tasks.TaskStore', 'io.a2a.spec.AgentCard'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| A2aServerHandlerAutoConfiguration | class |  |



## Class A2aServerHandlerAutoConfiguration

|      |      |
|------|------|
| Access Modifier | @AutoConfiguration(after = A2aServerAgentCardAutoConfiguration.class);@EnableConfigurationProperties({ A2aServerProperties.class });@ConditionalOnBean({ AgentCard.class, Agent.class });public |
| Type | class |
| Name | A2aServerHandlerAutoConfiguration |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| pushConfigStore | PushNotificationConfigStore |  |
| a2aServerExecutorProvider | A2aServerExecutorProvider |  |
| jsonrpcHandler | JSONRPCHandler |  |
| taskStore | TaskStore |  |
| agentExecutor | AgentExecutor |  |
| requestHandler | RequestHandler |  |
| pushSender | PushNotificationSender |  |
| jsonRpcA2aRequestHandler | JsonRpcA2aRequestHandler |  |
| queueManager | QueueManager |  |




