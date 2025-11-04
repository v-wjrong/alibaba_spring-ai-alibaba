# 基础信息

|      |      |
|------|------|
| 名称 | Session |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-studio/src/main/java/com/alibaba/cloud/ai/agent/dto/Session.java |
| 包名 | com.alibaba.cloud.ai.agent.dto |
| 依赖项 | ['java.time.Duration', 'java.time.Instant', 'com.fasterxml.jackson.annotation.JsonCreator', 'com.fasterxml.jackson.annotation.JsonProperty', 'com.fasterxml.jackson.databind.annotation.JsonDeserialize', 'com.google.errorprone.annotations.CanIgnoreReturnValue'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| Session | class |  |



## 类 Session

|      |      |
|------|------|
| 访问范围 | @JsonDeserialize(builder = Session.Builder.class);public final |
| 类型 | class |
| 名称 | Session |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| lastUpdateTime | Instant |  |
| appName | String |  |
| id | String |  |
| userId | String |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| builder | Builder |  |
| appName | String |  |
| lastUpdateTime | void |  |
| id | String |  |
| userId | String |  |
| lastUpdateTime | Instant |  |
| getLastUpdateTimeAsDouble | double |  |
| toString | String |  |




