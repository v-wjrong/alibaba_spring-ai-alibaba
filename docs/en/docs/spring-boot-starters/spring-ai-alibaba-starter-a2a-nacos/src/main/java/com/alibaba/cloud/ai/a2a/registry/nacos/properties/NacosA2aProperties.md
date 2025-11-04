# Basic Information

|      |      |
|------|------|
| Name | NacosA2aProperties |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-boot-starters/spring-ai-alibaba-starter-a2a-nacos/src/main/java/com/alibaba/cloud/ai/a2a/registry/nacos/properties/NacosA2aProperties.java |
| Package Name | com.alibaba.cloud.ai.a2a.registry.nacos.properties |
| Dependencies | ['org.springframework.boot.context.properties.ConfigurationProperties', 'org.springframework.context.EnvironmentAware', 'org.springframework.core.env.ConfigurableEnvironment', 'org.springframework.core.env.EnumerablePropertySource', 'org.springframework.core.env.Environment', 'org.springframework.core.env.PropertyResolver', 'org.springframework.core.env.PropertySource', 'org.springframework.core.env.PropertySources', 'java.util.Collections', 'java.util.LinkedHashMap', 'java.util.Map', 'java.util.Objects', 'java.util.Properties', 'java.util.regex.Matcher', 'java.util.regex.Pattern', 'com.alibaba.nacos.api.PropertyKeyConst', 'com.alibaba.nacos.common.utils.StringUtils', 'com.fasterxml.jackson.annotation.JsonIgnore'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| NacosA2aProperties | class |  |



## Class NacosA2aProperties

|      |      |
|------|------|
| Access Modifier | @ConfigurationProperties(prefix = NacosA2aProperties.PREFIX);public |
| Type | class |
| Name | NacosA2aProperties |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| DEFAULT_ADDRESS = "127.0.0.1:8848" | String |  |
| secretKey | String |  |
| username | String |  |
| accessKey | String |  |
| endpoint | String |  |
| environment | Environment |  |
| PATTERN = Pattern.compile("-(\\w)") | Pattern |  |
| PREFIX = "spring.ai.alibaba.a2a.nacos" | String |  |
| serverAddr | String |  |
| namespace = "public" | String |  |
| password | String |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| setNamespace | void |  |
| setSecretKey | void |  |
| resolveKey | String |  |
| getSubProperties | Map<String, Object> |  |
| getPropertyNames | String[] |  |
| setEnvironment | void |  |
| enrichNacosConfigProperties | void |  |
| setUsername | void |  |
| getAccessKey | String |  |
| setAccessKey | void |  |
| getPassword | String |  |
| getUsername | String |  |
| setServerAddr | void |  |
| getServerAddr | String |  |
| getSecretKey | String |  |
| getEndpoint | String |  |
| getNamespace | String |  |
| getNacosProperties | Properties |  |
| setEndpoint | void |  |
| setPassword | void |  |




