# 基础信息

|      |      |
|------|------|
| 名称 | NacosA2aProperties |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-boot-starters/spring-ai-alibaba-starter-a2a-nacos/src/main/java/com/alibaba/cloud/ai/a2a/registry/nacos/properties/NacosA2aProperties.java |
| 包名 | com.alibaba.cloud.ai.a2a.registry.nacos.properties |
| 依赖项 | ['org.springframework.boot.context.properties.ConfigurationProperties', 'org.springframework.context.EnvironmentAware', 'org.springframework.core.env.ConfigurableEnvironment', 'org.springframework.core.env.EnumerablePropertySource', 'org.springframework.core.env.Environment', 'org.springframework.core.env.PropertyResolver', 'org.springframework.core.env.PropertySource', 'org.springframework.core.env.PropertySources', 'java.util.Collections', 'java.util.LinkedHashMap', 'java.util.Map', 'java.util.Objects', 'java.util.Properties', 'java.util.regex.Matcher', 'java.util.regex.Pattern', 'com.alibaba.nacos.api.PropertyKeyConst', 'com.alibaba.nacos.common.utils.StringUtils', 'com.fasterxml.jackson.annotation.JsonIgnore'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| NacosA2aProperties | class |  |



## 类 NacosA2aProperties

|      |      |
|------|------|
| 访问范围 | @ConfigurationProperties(prefix = NacosA2aProperties.PREFIX);public |
| 类型 | class |
| 名称 | NacosA2aProperties |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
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

### 方法列表

| 名称  | 类型  | 说明 |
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




