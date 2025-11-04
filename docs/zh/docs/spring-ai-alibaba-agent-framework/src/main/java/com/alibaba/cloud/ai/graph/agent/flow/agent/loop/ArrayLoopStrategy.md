# 基础信息

|      |      |
|------|------|
| 名称 | ArrayLoopStrategy |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/flow/agent/loop/ArrayLoopStrategy.java |
| 包名 | com.alibaba.cloud.ai.graph.agent.flow.agent.loop |
| 依赖项 | ['com.alibaba.cloud.ai.graph.OverAllState', 'org.springframework.ai.chat.messages.Message', 'org.springframework.ai.chat.messages.SystemMessage', 'org.springframework.ai.chat.messages.UserMessage', 'org.springframework.ai.util.json.JsonParser', 'org.springframework.core.convert.converter.Converter', 'java.util.List', 'java.util.Map'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| ArrayLoopStrategy | class |  |



## 类 ArrayLoopStrategy

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | ArrayLoopStrategy |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| DEFAULT_MESSAGE_CONVERTER =            messages -> {                String lastMessage;                if(!messages.isEmpty()) {                    lastMessage = messages.get(messages.size() - 1).getText();                } else {                    lastMessage = null;                }                if(lastMessage == null) {                    return null;                }                return JsonParser.fromJson(lastMessage, List.class);            } | Converter<List<Message>, List<?>> |  |
| converter | Converter<List<Message>, List<?>> |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| loopInit | Map<String, Object> |  |
| loopDispatch | Map<String, Object> |  |




