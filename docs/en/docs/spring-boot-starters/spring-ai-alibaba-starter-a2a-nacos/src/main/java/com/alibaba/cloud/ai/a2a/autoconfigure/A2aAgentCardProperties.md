# Basic Information

|      |      |
|------|------|
| Name | A2aAgentCardProperties |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-boot-starters/spring-ai-alibaba-starter-a2a-nacos/src/main/java/com/alibaba/cloud/ai/a2a/autoconfigure/A2aAgentCardProperties.java |
| Package Name | com.alibaba.cloud.ai.a2a.autoconfigure |
| Dependencies | ['java.util.List', 'java.util.Map', 'io.a2a.spec.AgentCapabilities', 'io.a2a.spec.AgentInterface', 'io.a2a.spec.AgentProvider', 'io.a2a.spec.AgentSkill', 'io.a2a.spec.SecurityScheme'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| A2aAgentCardProperties | class |  |



## Class A2aAgentCardProperties

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | A2aAgentCardProperties |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| description | String |  |
| defaultOutputModes | List<String> |  |
| additionalInterfaces | List<AgentInterface> |  |
| skills | List<AgentSkill> |  |
| url | String |  |
| supportsAuthenticatedExtendedCard = false | boolean |  |
| name | String |  |
| provider | AgentProvider |  |
| iconUrl | String |  |
| documentationUrl | String |  |
| capabilities | AgentCapabilities |  |
| security | List<Map<String, List<String>>> |  |
| defaultInputModes | List<String> |  |
| securitySchemes | Map<String, SecurityScheme> |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| setDefaultOutputModes | void |  |
| getName | String |  |
| isSupportsAuthenticatedExtendedCard | boolean |  |
| setSupportsAuthenticatedExtendedCard | void |  |
| getUrl | String |  |
| setDocumentationUrl | void |  |
| setProvider | void |  |
| setName | void |  |
| getDefaultInputModes | List<String> |  |
| getSkills | List<AgentSkill> |  |
| getSecuritySchemes | Map<String, SecurityScheme> |  |
| getProvider | AgentProvider |  |
| setUrl | void |  |
| getDefaultOutputModes | List<String> |  |
| getCapabilities | AgentCapabilities |  |
| getDocumentationUrl | String |  |
| setDescription | void |  |
| setDefaultInputModes | void |  |
| setSkills | void |  |
| getDescription | String |  |
| setCapabilities | void |  |
| setSecuritySchemes | void |  |
| getSecurity | List<Map<String, List<String>>> |  |
| setSecurity | void |  |
| getIconUrl | String |  |
| setIconUrl | void |  |
| getAdditionalInterfaces | List<AgentInterface> |  |
| setAdditionalInterfaces | void |  |




