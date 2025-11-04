# Basic Information

|      |      |
|------|------|
| Name | A2aClientAgentCardProviderAutoConfiguration |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-boot-starters/spring-ai-alibaba-starter-a2a-nacos/src/main/java/com/alibaba/cloud/ai/a2a/autoconfigure/client/A2aClientAgentCardProviderAutoConfiguration.java |
| Package Name | com.alibaba.cloud.ai.a2a.autoconfigure.client |
| Dependencies | ['com.alibaba.cloud.ai.a2a.autoconfigure.A2aClientAgentCardProperties', 'com.alibaba.cloud.ai.a2a.autoconfigure.client.condition.A2aClientAgentCardWellKnownCondition', 'com.alibaba.cloud.ai.graph.agent.a2a.AgentCardProvider', 'com.alibaba.cloud.ai.graph.agent.a2a.AgentCardWrapper', 'com.alibaba.cloud.ai.graph.agent.a2a.RemoteAgentCardProvider', 'io.a2a.spec.AgentCard', 'org.springframework.boot.autoconfigure.AutoConfiguration', 'org.springframework.boot.autoconfigure.condition.ConditionalOnClass', 'org.springframework.boot.autoconfigure.condition.ConditionalOnProperty', 'org.springframework.boot.context.properties.EnableConfigurationProperties', 'org.springframework.context.annotation.Bean', 'org.springframework.context.annotation.Conditional'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| A2aClientAgentCardProviderAutoConfiguration | class |  |



## Class A2aClientAgentCardProviderAutoConfiguration

|      |      |
|------|------|
| Access Modifier | @AutoConfiguration;@EnableConfigurationProperties({ A2aClientAgentCardProperties.class });public |
| Type | class |
| Name | A2aClientAgentCardProviderAutoConfiguration |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| localAgentCardProvider | AgentCardProvider |  |
| remoteAgentCardProvider | AgentCardProvider |  |




