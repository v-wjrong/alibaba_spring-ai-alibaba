# 基础信息

|      |      |
|------|------|
| 名称 | NacosAgentConfig |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-boot-starters/spring-ai-alibaba-starter-config-nacos/src/main/java/com/alibaba/cloud/ai/agent/nacos/config/NacosAgentConfig.java |
| 包名 | com.alibaba.cloud.ai.agent.nacos.config |
| 依赖项 | ['java.util.Arrays', 'java.util.Map', 'java.util.Properties', 'java.util.stream.Collectors', 'com.alibaba.cloud.ai.agent.nacos.NacosOptions', 'com.alibaba.cloud.ai.agent.nacos.ObservationConfiguration', 'com.alibaba.nacos.api.exception.NacosException', 'io.micrometer.observation.ObservationRegistry', 'org.springframework.ai.chat.client.observation.ChatClientObservationConvention', 'org.springframework.ai.chat.observation.ChatModelObservationConvention', 'org.springframework.ai.model.tool.ToolCallingManager', 'org.springframework.beans.factory.ObjectProvider', 'org.springframework.boot.autoconfigure.condition.ConditionalOnProperty', 'org.springframework.context.annotation.Bean', 'org.springframework.core.env.ConfigurableEnvironment', 'org.springframework.core.env.EnumerablePropertySource', 'org.springframework.stereotype.Component'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| NacosAgentConfig | class |  |



## 类 NacosAgentConfig

|      |      |
|------|------|
| 访问范围 | @ConditionalOnProperty(name = "spring.ai.alibaba.agent.proxy.nacos.enabled", havingValue = "true", matchIfMissing = true);@Component;public |
| 类型 | class |
| 名称 | NacosAgentConfig |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| nacosOptions | NacosOptions |  |
| nacosAgentProxyProperties | Properties |  |
| observationConfiguration | ObservationConfiguration |  |




