# 基础信息

|      |      |
|------|------|
| 名称 | A2aServerRegistryAutoConfiguration |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-boot-starters/spring-ai-alibaba-starter-a2a-nacos/src/main/java/com/alibaba/cloud/ai/a2a/autoconfigure/server/A2aServerRegistryAutoConfiguration.java |
| 包名 | com.alibaba.cloud.ai.a2a.autoconfigure.server |
| 依赖项 | ['com.alibaba.cloud.ai.a2a.core.registry.AgentRegistry', 'com.alibaba.cloud.ai.a2a.core.registry.AgentRegistryService', 'org.springframework.boot.autoconfigure.AutoConfiguration', 'org.springframework.boot.autoconfigure.condition.ConditionalOnBean', 'org.springframework.context.annotation.Bean', 'io.a2a.spec.AgentCard'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| A2aServerRegistryAutoConfiguration | class |  |



## 类 A2aServerRegistryAutoConfiguration

|      |      |
|------|------|
| 访问范围 | @AutoConfiguration(after = { A2aServerAgentCardAutoConfiguration.class, A2aServerAutoConfiguration.class });@ConditionalOnBean({ AgentCard.class });public |
| 类型 | class |
| 名称 | A2aServerRegistryAutoConfiguration |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| agentRegistryService | AgentRegistryService |  |




