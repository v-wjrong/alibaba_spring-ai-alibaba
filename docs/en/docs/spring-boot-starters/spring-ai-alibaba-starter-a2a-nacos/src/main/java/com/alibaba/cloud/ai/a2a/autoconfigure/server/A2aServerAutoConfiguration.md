# Basic Information

|      |      |
|------|------|
| Name | A2aServerAutoConfiguration |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-boot-starters/spring-ai-alibaba-starter-a2a-nacos/src/main/java/com/alibaba/cloud/ai/a2a/autoconfigure/server/A2aServerAutoConfiguration.java |
| Package Name | com.alibaba.cloud.ai.a2a.autoconfigure.server |
| Dependencies | ['com.alibaba.cloud.ai.a2a.autoconfigure.A2aServerProperties', 'com.alibaba.cloud.ai.a2a.core.route.JsonRpcA2aRouterProvider', 'com.alibaba.cloud.ai.a2a.core.server.JsonRpcA2aRequestHandler', 'org.springframework.boot.autoconfigure.AutoConfiguration', 'org.springframework.boot.autoconfigure.condition.ConditionalOnBean', 'org.springframework.boot.context.properties.EnableConfigurationProperties', 'org.springframework.context.annotation.Bean', 'org.springframework.web.servlet.function.RouterFunction', 'org.springframework.web.servlet.function.ServerResponse'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| A2aServerAutoConfiguration | class |  |



## Class A2aServerAutoConfiguration

|      |      |
|------|------|
| Access Modifier | @AutoConfiguration(after = A2aServerHandlerAutoConfiguration.class);@EnableConfigurationProperties({ A2aServerProperties.class });public |
| Type | class |
| Name | A2aServerAutoConfiguration |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| a2aRouterFunction | RouterFunction<ServerResponse> |  |




