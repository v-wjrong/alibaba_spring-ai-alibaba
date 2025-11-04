# Basic Information

|      |      |
|------|------|
| Name | ArrayLoopStrategy |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/flow/agent/loop/ArrayLoopStrategy.java |
| Package Name | com.alibaba.cloud.ai.graph.agent.flow.agent.loop |
| Dependencies | ['com.alibaba.cloud.ai.graph.OverAllState', 'org.springframework.ai.chat.messages.Message', 'org.springframework.ai.chat.messages.SystemMessage', 'org.springframework.ai.chat.messages.UserMessage', 'org.springframework.ai.util.json.JsonParser', 'org.springframework.core.convert.converter.Converter', 'java.util.List', 'java.util.Map'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| ArrayLoopStrategy | class |  |



## Class ArrayLoopStrategy

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | ArrayLoopStrategy |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| DEFAULT_MESSAGE_CONVERTER =            messages -> {                String lastMessage;                if(!messages.isEmpty()) {                    lastMessage = messages.get(messages.size() - 1).getText();                } else {                    lastMessage = null;                }                if(lastMessage == null) {                    return null;                }                return JsonParser.fromJson(lastMessage, List.class);            } | Converter<List<Message>, List<?>> |  |
| converter | Converter<List<Message>, List<?>> |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| loopInit | Map<String, Object> |  |
| loopDispatch | Map<String, Object> |  |




