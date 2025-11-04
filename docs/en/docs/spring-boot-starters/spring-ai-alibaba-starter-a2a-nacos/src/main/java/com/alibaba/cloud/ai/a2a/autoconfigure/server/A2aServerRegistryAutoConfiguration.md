# Basic Information

|      |      |
|------|------|
| Name | A2aServerRegistryAutoConfiguration |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-boot-starters/spring-ai-alibaba-starter-a2a-nacos/src/main/java/com/alibaba/cloud/ai/a2a/autoconfigure/server/A2aServerRegistryAutoConfiguration.java |
| Package Name | com.alibaba.cloud.ai.a2a.autoconfigure.server |
| Dependencies | ['com.alibaba.cloud.ai.a2a.core.registry.AgentRegistry', 'com.alibaba.cloud.ai.a2a.core.registry.AgentRegistryService', 'org.springframework.boot.autoconfigure.AutoConfiguration', 'org.springframework.boot.autoconfigure.condition.ConditionalOnBean', 'org.springframework.context.annotation.Bean', 'io.a2a.spec.AgentCard'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| A2aServerRegistryAutoConfiguration | class |  |



## Class A2aServerRegistryAutoConfiguration

|      |      |
|------|------|
| Access Modifier | @AutoConfiguration(after = { A2aServerAgentCardAutoConfiguration.class, A2aServerAutoConfiguration.class });@ConditionalOnBean({ AgentCard.class });public |
| Type | class |
| Name | A2aServerRegistryAutoConfiguration |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| agentRegistryService | AgentRegistryService |  |




