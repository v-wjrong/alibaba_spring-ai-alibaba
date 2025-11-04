# 基础信息

|      |      |
|------|------|
| 名称 | A2aServerAutoConfiguration |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-boot-starters/spring-ai-alibaba-starter-a2a-nacos/src/main/java/com/alibaba/cloud/ai/a2a/autoconfigure/server/A2aServerAutoConfiguration.java |
| 包名 | com.alibaba.cloud.ai.a2a.autoconfigure.server |
| 依赖项 | ['com.alibaba.cloud.ai.a2a.autoconfigure.A2aServerProperties', 'com.alibaba.cloud.ai.a2a.core.route.JsonRpcA2aRouterProvider', 'com.alibaba.cloud.ai.a2a.core.server.JsonRpcA2aRequestHandler', 'org.springframework.boot.autoconfigure.AutoConfiguration', 'org.springframework.boot.autoconfigure.condition.ConditionalOnBean', 'org.springframework.boot.context.properties.EnableConfigurationProperties', 'org.springframework.context.annotation.Bean', 'org.springframework.web.servlet.function.RouterFunction', 'org.springframework.web.servlet.function.ServerResponse'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| A2aServerAutoConfiguration | class |  |



## 类 A2aServerAutoConfiguration

|      |      |
|------|------|
| 访问范围 | @AutoConfiguration(after = A2aServerHandlerAutoConfiguration.class);@EnableConfigurationProperties({ A2aServerProperties.class });public |
| 类型 | class |
| 名称 | A2aServerAutoConfiguration |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| a2aRouterFunction | RouterFunction<ServerResponse> |  |




