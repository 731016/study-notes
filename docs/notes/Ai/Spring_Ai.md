---
title: Spring_Ai
createTime: 2026/12/10 10:29:26
permalink: /notes/ai/spring-ai/
---

# Spring AI 学习笔记

> 环境：Spring Boot 4.0.10 + Spring AI 2.0.3 + JDK 21
> 聊天模型：DeepSeek（通过 OpenAI 兼容协议接入）；前端：Vite + React + Ant Design
> 代码：[xiaofei-ai-agent-knowledge](https://github.com/731016/xiaofei-ai-agent-knowledge)

## 一、环境与依赖

### 1.1 版本组合

关键版本在 `pom.xml` 里：

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>4.0.10</version>
</parent>
<properties>
    <java.version>21</java.version>
    <spring-ai.version>2.0.3</spring-ai.version>
</properties>
```

- Spring AI 2.0.x 必须搭配 Spring Boot 4.0.x，最低 JDK 21
- 2.0 的 OpenAI 模块基于**官方 OpenAI Java SDK**（`com.openai.client.*`），不是 1.x 的 `OpenAiApi`（2.0.3 里已不存在该类）
- DeepSeek 用 OpenAI 协议接入：`spring-ai-starter-model-openai` + 改 `base-url`

```properties
spring.ai.openai.api-key=${DEEPSEEK_API_KEY}   # 密钥走环境变量，禁止明文提交
spring.ai.openai.base-url=https://api.deepseek.com
spring.ai.openai.chat.options.model=deepseek-chat
```

> 代码地址：[pom.xml](https://github.com/731016/xiaofei-ai-agent-knowledge/blob/main/pom.xml) · [application.properties](https://github.com/731016/xiaofei-ai-agent-knowledge/blob/main/src/main/resources/application.properties)

> 注意模型名：DeepSeek 返回过 "supported API model names are deepseek-flash, deepseek-v4-pro"，老名字可能已下线，调用报 400 时先查模型 ID。
>
> properties 里的中文注释出现乱码时，检查 IDE 文件编码统一为 UTF-8。

### 1.2 Swagger 依赖冲突（重要坑）

现象：`/swagger-ui/index.html` 能打开但接口加载不出，`/v3/api-docs` 返回 500：

```
java.lang.NoSuchMethodError: 'java.lang.String io.swagger.v3.oas.annotations.media.Schema.$dynamicRef()'
```

原因：`openai-java-core` 传递引入旧的**非 jakarta** `swagger-annotations:2.2.31`（没有 `$dynamicRef`），与 springdoc 3.0.3 的 `swagger-core-jakarta:2.2.47` 包名相同、互相覆盖。

修复：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-openai</artifactId>
    <exclusions>
        <exclusion>
            <groupId>io.swagger.core.v3</groupId>
            <artifactId>swagger-annotations</artifactId>
        </exclusion>
    </exclusions>
</dependency>
<dependency>
    <groupId>io.swagger.core.v3</groupId>
    <artifactId>swagger-annotations-jakarta</artifactId>
    <version>2.2.47</version>
</dependency>
```

> 代码地址：[pom.xml](https://github.com/731016/xiaofei-ai-agent-knowledge/blob/main/pom.xml)

排查手段：`mvn dependency:tree -Dincludes='io.swagger.core.v3:*'`，看谁把旧包带进来。

## 二、ChatClient 基础

### 2.1 同步调用 vs 流式调用

```java
// 同步：等模型生成完，一次性返回，耗时 = 完整生成时间
chatClient.prompt().user(message).call().content();

// 流式：SSE 逐段推送，首字快；返回 Flux<String>
@GetMapping(value = "/chat/stream", produces = "text/event-stream;charset=UTF-8")
public Flux<String> chatStream(String message) {
    return chatClient.prompt().user(message).stream().content();
}
```

> 代码地址：[ChatClientCallStreamController.java](https://github.com/731016/xiaofei-ai-agent-knowledge/blob/main/src/main/java/com/xiaofei/aiknowledge/controller/ChatClientCallStreamController.java) · [前端 CallVsStream.tsx](https://github.com/731016/xiaofei-ai-agent-knowledge/blob/main/frontend/src/pages/CallVsStream.tsx)

- 同步接口 `GET /chat/text`，流式接口 `GET /chat/stream`（SSE）
- `call()` 适合后台任务；`stream()` 适合聊天界面（首字延迟决定体感）
- 前端演示页对比了「首字耗时」和「完整耗时」
- Swagger 页面会等流结束才显示结果，看逐字效果要用前端页

### 2.2 模型参数（ChatOptions）与优先级

优先级：**代码覆盖配置**

1. 全局默认：`spring.ai.openai.chat.options.temperature` 等，对所有请求生效
2. 请求级覆盖：`.options(OpenAiChatOptions.builder()...)`，只影响本次请求

```java
chatClient.prompt()
    .user(message)
    .options(OpenAiChatOptions.builder().temperature(0.0).maxTokens(200))  // 传 Builder，不是 build 后的对象
    .call().content();
```

> 代码地址：[ChatClientOptionsController.java](https://github.com/731016/xiaofei-ai-agent-knowledge/blob/main/src/main/java/com/xiaofei/aiknowledge/controller/ChatClientOptionsController.java) · [application.properties](https://github.com/731016/xiaofei-ai-agent-knowledge/blob/main/src/main/resources/application.properties) · [前端 ChatOptionsDemo.tsx](https://github.com/731016/xiaofei-ai-agent-knowledge/blob/main/frontend/src/pages/ChatOptionsDemo.tsx)

temperature 取值参考：

| 场景 | 取值 | 说明 |
|---|---|---|
| 代码/JSON/SQL/确定性任务 | 0~0.3 | 越稳定越好 |
| 日常问答/总结/改写 | 0.3~0.7 | 平衡 |
| 创意/文案/头脑风暴 | 0.7~1.2 | 更发散 |
| 天马行空 | 1.2+ | 容易跑偏 |

`maxTokens` 设小可直接观察到回答被截断。

对应接口 `GET /chat/options`，和只用全局配置的 `/chat/text` 对比同一问题即可看到差异。

### 2.3 调用失败与重试

**异常分类（SDK 体系 `com.openai.errors.*`）**

| 异常 | 场景 | 是否重试 |
|---|---|---|
| `BadRequestException`（400） | 模型名错、参数错 | 否，快速失败 |
| `UnauthorizedException`（401） | 鉴权错 | 否 |
| `OpenAIIoException` | 连不上 | 是 |
| `OpenAIRetryableException` | 5xx 等 | 是 |
| `RateLimitException`（429） | 限流 | 是 |
| `InternalServerException`（5xx） | 服务端错误 | 是 |

**SDK 自带重试不可观测**：`spring.ai.openai.chat.max-retries`（默认 3）在 SDK 内部完成，业务代码数不到次数。另外 openai starter 不含 `spring-ai-autoconfigure-retry`（那是 deepseek starter 才带的），**没有现成的 `RetryTemplate` bean**，只能手动构造。演示里为了精确计数：

1. 手动构造客户端并 `maxRetries(0)` 关掉 SDK 重试：

```java
ClientOptions options = ClientOptions.builder()
        .httpClient(SpringAiOpenAiHttpClient.builder().build())
        .baseUrl("http://localhost:9999")   // 故意连不上
        .apiKey("sk-invalid")
        .maxRetries(0)
        .build();
OpenAIClientImpl client = new OpenAIClientImpl(options);
OpenAiChatModel model = OpenAiChatModel.builder()
        .openAiClient(client).openAiClientAsync(client.async())
        .options(OpenAiChatOptions.builder().model("deepseek-chat").build())
        .build();
```

2. 用 Spring `RetryTemplate` 重试，`RetryListener` 统计次数：

```java
RetryPolicy policy = RetryPolicy.builder()
        .includes(OpenAIIoException.class, OpenAIRetryableException.class,
                  RateLimitException.class, InternalServerException.class)
        .maxRetries(2)                      // 共 3 次尝试
        .delay(Duration.ofSeconds(1))
        .multiplier(2)                      // 1s → 2s → (上限 5s)
        .maxDelay(Duration.ofSeconds(5))
        .build();
RetryTemplate template = new RetryTemplate(policy);
template.setRetryListener(counter);         // 三参 beforeRetry 才会被调用
template.execute(() -> client.prompt().user("说一句话").call().content());
```

> 代码地址：[ChatClientFailController.java](https://github.com/731016/xiaofei-ai-agent-knowledge/blob/main/src/main/java/com/xiaofei/aiknowledge/controller/ChatClientFailController.java) · [application.properties](https://github.com/731016/xiaofei-ai-agent-knowledge/blob/main/src/main/resources/application.properties) · [前端 FailRetryDemo.tsx](https://github.com/731016/xiaofei-ai-agent-knowledge/blob/main/frontend/src/pages/FailRetryDemo.tsx)

注意：`execute()` 抛出的 `RetryException` 是**受检异常**，所在方法必须 `throws` 或捕获；`RetryListener` 必须重写**三参** `beforeRetry`，只重写两参版本数不到次数。

实测结果（演示接口 `GET /chat/fail?type=ok|bad-model|bad-url`）：

- 模型名错：`BadRequestException`，**重试 0 次**，几百毫秒返回
- 地址连不上：外层 `RetryException`（根因 `OpenAIIoException`），**retries=2、exhausted=true**，约 3~4 秒（看得见退避等待）

**错误处理链**（演示接口专属异常，不用全局 Handler）

```
catch → log.error(...) 记堆栈 → throw ChatFailException（携带 type/retries/elapsedMs）
      → 类内 @ExceptionHandler 转成 HTTP 500 + ResponseVo JSON
```

- `ResponseVo` 用 record 统一成功/失败：成功时异常字段为 null，失败时 content 为 null；静态工厂 `success()/failure()`
- `@ExceptionHandler` 写在 `@RestController` 内，只影响本 Controller，优先级高于全局 `@RestControllerAdvice`
- JDK 的 `Throwable` 只有 `getCause()`；`getRootCause()` 是 Spring `NestedRuntimeException` 的方法，找根因要自己循环

## 三、Prompt 管理

### 3.1 系统消息 vs 用户消息

API 层面没有单独的"系统提示词功能"，它就是 messages 列表里 `role=system` 的一条消息。

```java
// system 定身份/规则，user 放本次输入
chatClient.prompt()
        .system("你是一名数据库工程师，回答要专业但通俗。")
        .user("什么是向量数据库？")
        .call().content();
```

> 代码地址：[ChatClientPromptController.java](https://github.com/731016/xiaofei-ai-agent-knowledge/blob/main/src/main/java/com/xiaofei/aiknowledge/controller/ChatClientPromptController.java) · [system-message.st](https://github.com/731016/xiaofei-ai-agent-knowledge/blob/main/src/main/resources/prompts/system-message.st) · [user-message.st](https://github.com/731016/xiaofei-ai-agent-knowledge/blob/main/src/main/resources/prompts/user-message.st)

| | SystemMessage | UserMessage |
|---|---|---|
| 内容 | 身份、规则、约束、风格 | 本次任务与输入 |
| 变化 | 一个会话内基本不变 | 每轮都变 |
| 模型态度 | 开发者指令，遵从度更高 | 用户输入，优先级低一些 |

结论：口吻/规则放 system 比放 user 更稳定，这是 `textPrompt` 与 `userTemplate` 两个接口的对照实验。

### 3.2 PromptTemplate

职责只有一件：**占位符渲染**。

```java
PromptTemplate t = new PromptTemplate("请用{style}的口吻，介绍{question}");
t.render(Map.of(...))         // 返回渲染后的 String
t.createMessage(Map.of(...))  // 返回 Message：PromptTemplate 默认是 UserMessage
t.create(Map.of(...))         // 返回 Prompt（消息列表 + ChatOptions）
```

> 代码地址：[ChatClientPromptController.java - /chat/prompt/promptTemplate](https://github.com/731016/xiaofei-ai-agent-knowledge/blob/main/src/main/java/com/xiaofei/aiknowledge/controller/ChatClientPromptController.java)

- `SystemPromptTemplate` 是子类，`createMessage()` 产出 `SystemMessage`
- 最终 `Prompt` 交给 `chatClient.prompt(prompt)` 调用
- `.system()/.user()` 快捷写法内部也是模板渲染，只是不用手动 create
- 对应接口 `GET /chat/prompt/promptTemplate`（无系统消息，口吻和问题都在同一条用户消息里）

### 3.3 模板放文件

```java
@Value("classpath:/prompts/system-message.st") Resource systemResource
```

```text
# prompts/system-message.st
你是一个乐于助人的助手，请用{voice}的口吻回答用户的问题。

# prompts/user-message.st
请用{style}的口吻回答下面的问题，控制在三句话以内：
{question}
```

```java
chatClient.prompt()
    .system(s -> s.text(systemResource).param("voice", voice))
    .user(message)
    .call().content();
```

> 代码地址：[ChatClientPromptController.java - /chat/prompt/textPrompt、/chat/prompt/userTemplate](https://github.com/731016/xiaofei-ai-agent-knowledge/blob/main/src/main/java/com/xiaofei/aiknowledge/controller/ChatClientPromptController.java) · [system-message.st](https://github.com/731016/xiaofei-ai-agent-knowledge/blob/main/src/main/resources/prompts/system-message.st) · [user-message.st](https://github.com/731016/xiaofei-ai-agent-knowledge/blob/main/src/main/resources/prompts/user-message.st) · [前端 PromptTemplateDemo.tsx](https://github.com/731016/xiaofei-ai-agent-knowledge/blob/main/frontend/src/pages/PromptTemplateDemo.tsx)

坑：`@Value` 注入 Resource 必须走**构造方法参数**，字段注入在构造方法执行时还是 null。

对应接口 `GET /chat/prompt/textPrompt`（模板在系统消息上）。把同一类模板挂到用户消息上的对称写法是 `GET /chat/prompt/userTemplate`：system 固定一句话，`.user(u -> u.text(resource).param("style", ...).param("question", ...))`，口吻要求放在用户消息里，和 textPrompt 对比可观察遵从度的差别。

### 3.4 模板含 JSON：分隔符冲突

`PromptTemplate` 默认占位符是 `{变量}`，和 JSON 的花括号冲突。解决：换分隔符。

模板文件里就写 `<voice>`：

```text
# prompts/json-system-message.st
你是一个信息提取助手，请用<voice>的口吻回答用户的问题，并严格按下面的 JSON 格式输出，不要输出其他内容：
{"summary": "一句话摘要", "keywords": ["关键词1", "关键词2"]}
```

```java
chatClient.prompt()
    .system(s -> s.text(jsonSystemResource).param("voice", voice))
    .user(message)
    .templateRenderer(StTemplateRenderer.builder()
            .startDelimiterToken('<').endDelimiterToken('>').build())
    .call().content();
```

> 代码地址：[ChatClientPromptController.java - /chat/prompt/jsonPrompt](https://github.com/731016/xiaofei-ai-agent-knowledge/blob/main/src/main/java/com/xiaofei/aiknowledge/controller/ChatClientPromptController.java) · [json-system-message.st](https://github.com/731016/xiaofei-ai-agent-knowledge/blob/main/src/main/resources/prompts/json-system-message.st) · [前端 JsonTemplateDemo.tsx](https://github.com/731016/xiaofei-ai-agent-knowledge/blob/main/frontend/src/pages/JsonTemplateDemo.tsx)

- 本次请求级别设置；也可以在 `ChatClient.builder().defaultTemplateRenderer(...)` 设客户端级默认
- 对应接口 `GET /chat/prompt/jsonPrompt`

### 3.5 Message 对象与消息列表

一次请求 = 一个消息列表：

```java
Message system = new SystemPromptTemplate("你是一名{role}，回答要专业但通俗。")
        .createMessage(Map.of("role", role));

chatClient.prompt()
    .messages(system, new UserMessage(question), new UserMessage(followUp))
    .call().content();
```

> 代码地址：[ChatClientPromptController.java - /chat/prompt/messages](https://github.com/731016/xiaofei-ai-agent-knowledge/blob/main/src/main/java/com/xiaofei/aiknowledge/controller/ChatClientPromptController.java)

- `.messages(...)` 参数顺序即消息顺序
- `.system()/.user()` 本质就是往这个列表里加 `SystemMessage`/`UserMessage`
- 真实多轮是 `System → User → Assistant → User …` 交替；这正是第 2 周 `ChatMemory` 要维护的列表
- 对应接口 `GET /chat/prompt/messages`（System + 两条 User，共 3 条消息）

## 四、结构化输出

### 4.1 entity() 基本用法

```java
// 单个对象
AttractionCard card = chatClient.prompt().user(message)
        .call().entity(AttractionCard.class);

// 泛型列表：类型擦除，必须用 ParameterizedTypeReference
List<AttractionCard> list = chatClient.prompt().user(message)
        .call().entity(new ParameterizedTypeReference<List<AttractionCard>>() {});
```

目标类用 record 即可：

```java
public record AttractionCard(
        @JsonPropertyDescription("景点名称") String name,
        @JsonPropertyDescription("推荐分数，0 到 100 的整数") int score) {}
```

> 代码地址：[ChatClientEntityController.java](https://github.com/731016/xiaofei-ai-agent-knowledge/blob/main/src/main/java/com/xiaofei/aiknowledge/controller/ChatClientEntityController.java) · [前端 StructuredOutputDemo.tsx](https://github.com/731016/xiaofei-ai-agent-knowledge/blob/main/frontend/src/pages/StructuredOutputDemo.tsx)

`@JsonPropertyDescription` 会写进 JSON Schema 的字段说明，**明显提高模型填值准确率**（尤其是有取值范围的字段）。

注意：`entity()` 在 `call()` 之后，不是之前。

### 4.2 背后原理

`.call().entity(Class)` 内部三步：

1. 把目标类转成 **JSON Schema**，追加到提示词末尾
2. 模型按 schema 返回 JSON
3. 反序列化成 Java 对象

也就是 `BeanOutputConverter` 干的事（`entity()` 已封装）：

```java
var converter = new BeanOutputConverter<>(AttractionCard.class);
converter.getJsonSchema(); // 真实 JSON Schema
converter.getFormat();     // 拼到提示词末尾的格式说明（内嵌 schema）
converter.convert(json);   // 模型返回的 JSON 字符串 → Java 对象
```

> 代码地址：[ChatClientEntityController.java](https://github.com/731016/xiaofei-ai-agent-knowledge/blob/main/src/main/java/com/xiaofei/aiknowledge/controller/ChatClientEntityController.java)

- 不定义 Java 类、要动态结构时用 `MapOutputConverter` → `Map<String,Object>`

对应接口：`GET /chat/structured`（单对象）、`GET /chat/structured/list`（泛型列表）。

### 4.3 手写转换器对照（BeanOutputConverter / MapOutputConverter）

`entity()` 的三步可以手动摊开，`GET /chat/structured/manual`：

```java
BeanOutputConverter<AttractionCard> converter = new BeanOutputConverter<>(AttractionCard.class);
String jsonSchema = converter.getJsonSchema();   // 真实 JSON Schema（也可打印日志观察）
String format = converter.getFormat();           // 拼到提示词末尾的格式说明

String raw = chatClient.prompt()
        .user(message + "\n\n" + format)
        .call()
        .content();

AttractionCard card = converter.convert(raw);    // 模型原始返回 → Java 对象
```

不定义 Java 类的动态结构用 `MapOutputConverter`，`GET /chat/structured/manual/map`：

```java
MapOutputConverter converter = new MapOutputConverter();
String format = converter.getFormat();           // 只有通用 JSON 要求，没有 schema
String raw = chatClient.prompt().user(message + "\n\n" + format).call().content();
Map<String, Object> map = converter.convert(raw);
```

- `BeanOutputConverter` 有 `getJsonSchema()`，按类生成字段级 schema；`MapOutputConverter` 没有 schema，只有通用的 `getFormat()` 说明
- 前端演示把 manual 的四步摊开展示：① 生成的 JSON Schema ② 拼进提示词的 format ③ 模型原始返回 ④ convert 后的对象

> 代码地址：[ChatClientEntityController.java](https://github.com/731016/xiaofei-ai-agent-knowledge/blob/main/src/main/java/com/xiaofei/aiknowledge/controller/ChatClientEntityController.java) · [前端 StructuredOutputDemo.tsx](https://github.com/731016/xiaofei-ai-agent-knowledge/blob/main/frontend/src/pages/StructuredOutputDemo.tsx)
