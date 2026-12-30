---
title: Spring_Ai
createTime: 2026/12/10 10:29:26
permalink: /notes/ai/spring-ai/
---

# Spring AI 学习笔记

> 环境：Spring Boot 4.0.10 + Spring AI 2.0.3 + JDK 21
> 聊天模型：DeepSeek（通过 OpenAI 兼容协议接入）；前端：Vite + React + Ant Design
> 代码：[xiaofei-ai-agent-knowledge](https://github.com/731016/xiaofei-ai-agent-knowledge)
> 学习进度更新：2026-12-17。已通过前端验证相似度检索和手写 RAG 问答，记录了命中片段、分数与回答引用。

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
# 密钥走环境变量，禁止明文提交
spring.ai.openai.api-key=${DEEPSEEK_API_KEY}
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
- 真实多轮是 `System → User → Assistant → User …` 交替；这正是第六章 `ChatMemory` 维护的历史消息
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

## 五、Advisor 调用链

### 5.1 Advisor 的职责与注册

Advisor 可以在模型调用前后增加处理逻辑，例如日志、耗时统计、对话记忆。项目中已有自定义 Advisor 示例：

```java
this.chatClient = chatClient
        .defaultAdvisors(new TimingAdvisor(), new LoggingAdvisor())
        .build();
```

| 接口/方法 | 作用 |
|---|---|
| `CallAdvisor.adviseCall(...)` | 拦截同步调用 |
| `StreamAdvisor.adviseStream(...)` | 拦截流式调用 |
| `chain.nextCall(request)` | 继续同步调用链 |
| `chain.nextStream(request)` | 继续流式调用链 |
| `getName()` | 给 Advisor 命名，方便识别日志 |
| `getOrder()` | 决定顺序，数值越小，请求进入越早 |

项目中 `TimingAdvisor` 的 order 为 0，`LoggingAdvisor` 为 100。只看这两个自定义 Advisor，同步请求进入及返回顺序为：

```text
Timing 前置 → Logging 前置 → 下游调用
Timing 后置 ← Logging 后置 ← 返回结果
```

同步耗时统计放在 `finally` 中，成功或失败都会执行；记录异常后继续抛出，避免把失败伪装成正常响应。

### 5.2 流式调用的计时

创建 `Flux` 不等于整个流已经执行完，不能只测量 `nextStream(...)` 返回所花的时间。

项目的 `LoggingAdvisor` 使用：

```java
return Flux.defer(() -> {
    long start = System.nanoTime();
    return Flux.defer(() -> chain.nextStream(request))
            .doOnComplete(() -> log.info("流式调用成功"))
            .doOnError(e -> log.warn("流式调用失败", e))
            .doFinally(signal -> log.info("流式调用结束，信号={}，耗时={} ms",
                    signal,
                    TimeUnit.NANOSECONDS.toMillis(System.nanoTime() - start)));
});
```

- `Flux.defer`：每次订阅时再开始计时、创建下游流。
- `doOnComplete`：正常完成。
- `doOnError`：失败。
- `doFinally`：流结束后的收尾，包含完成、错误和取消。
- 当前 `TimingAdvisor` 的流式方法只是继续调用链；流式计时实现在 `LoggingAdvisor` 中。

接口：`GET /chat/advisor/text`、`GET /chat/advisor/stream`。

> 代码：[ChatClientAdvisorController.java](https://github.com/731016/xiaofei-ai-agent-knowledge/blob/main/src/main/java/com/xiaofei/aiknowledge/controller/ChatClientAdvisorController.java) · [TimingAdvisor.java](https://github.com/731016/xiaofei-ai-agent-knowledge/blob/main/src/main/java/com/xiaofei/aiknowledge/advisor/TimingAdvisor.java) · [LoggingAdvisor.java](https://github.com/731016/xiaofei-ai-agent-knowledge/blob/main/src/main/java/com/xiaofei/aiknowledge/advisor/LoggingAdvisor.java)

## 六、ChatMemory：多轮记忆与会话隔离

### 6.1 记忆存在哪里

模型不会自动保存每次 HTTP 请求的历史。应用保存历史，再把需要的历史带入后续模型请求。

当前项目使用内存存储和消息窗口：

```java
@Bean
public ChatMemory chatMemory() {
    return MessageWindowChatMemory.builder()
            .chatMemoryRepository(new InMemoryChatMemoryRepository())
            .maxMessages(10)
            .build();
}
```

- `InMemoryChatMemoryRepository`：存在后端进程内存中，重启后丢失。
- `MessageWindowChatMemory`：按消息窗口管理历史。
- `maxMessages(10)` 按消息条数计，不是十轮对话；普通一问一答通常占两条消息。系统消息等存在特殊保留规则，不宜简单理解成固定保留最近五轮。

### 6.2 注册记忆 Advisor 与传递会话 ID

```java
this.chatClient = builder
        .defaultAdvisors(MessageChatMemoryAdvisor.builder(chatMemory).build())
        .build();
```

每次请求带上对应的会话 ID：

```java
return chatClient.prompt()
        .advisors(a -> a.param(ChatMemory.CONVERSATION_ID, conversationId))
        .user(message)
        .stream()
        .content();
```

流程：根据会话 ID 读取历史 → 历史与本次问题进入模型请求 → 保存本次交互的消息。

| 操作 | 会话 ID | 应使用的历史 |
|---|---|---|
| 保存暗号 | A | A 的历史 |
| 追问暗号 | A | 能使用 A 刚才保存的信息 |
| 追问同一暗号 | B | 不应使用 A 的历史 |

刷新前端不会清空后端内存。清空一个会话使用 `chatMemory.clear(conversationId)`。

接口：`GET /chat/memory/stream?conversationId=...&message=...`、`DELETE /chat/memory?conversationId=...`。

> 代码：[ChatMemoryConfig.java](https://github.com/731016/xiaofei-ai-agent-knowledge/blob/main/src/main/java/com/xiaofei/aiknowledge/config/ChatMemoryConfig.java) · [ChatClientMemoryController.java](https://github.com/731016/xiaofei-ai-agent-knowledge/blob/main/src/main/java/com/xiaofei/aiknowledge/controller/ChatClientMemoryController.java)

## 七、Tool Calling：工具调用（已实操验证）

### 7.1 完整调用过程

```text
用户问题 + 工具定义 → 模型
模型返回工具名与参数 → Spring AI 查找并执行 Java 工具
工具结果 → 模型继续处理 → 最终回答
```

模型根据名称、描述和参数结构决定调用请求；应用负责执行 Java 方法。模型不会直接运行 Java 方法体。一次用户请求中可能出现多次工具调用。

### 7.2 两种注册写法与 ToolCallback

直接注册工具对象，让框架完成转换：

```java
this.chatClient = builder
        .defaultTools(new DateTimeTools(), new CalculatorTools())
        .build();
```

先转换成 `ToolCallback`，再注册：

```java
ToolCallback[] callbacks = ToolCallbacks.from(
        new DateTimeTools(), new CalculatorTools());

this.chatClient = builder
        .defaultTools(callbacks)
        .build();
```

对于这组工具，两种写法达到相同目的。第二种显式拿到转换结果，方便查看工具定义。`ToolCallbacks.from(...)` 只负责转换，需要再注册到客户端。

`ToolCallback` 关联工具定义和执行逻辑；它不等于 `ToolContext`。

| API | 职责 |
|---|---|
| `.defaultTools(...)` | 为客户端配置默认工具 |
| `.tools(...)` | 为当前请求提供工具 |
| `ToolCallbacks.from(...)` | 扫描 `@Tool` 方法并转换成回调 |
| `.toolContext(...)` | 给工具执行传递额外上下文，不注册工具 |

当前项目使用 `.defaultTools(callbacks)`，本节不依赖默认工具与请求级工具混用时的覆盖规则；该规则应对照具体 Spring AI 版本确认。

### 7.3 ToolContext：后端给工具的数据

请求时传入：

```java
chatClient.prompt()
        .user(message)
        .toolContext(Map.of("userId", "tuaofei"))
        .stream()
        .content();
```

工具方法接收：

```java
public String getCurrentTime(String zoneId, ToolContext toolContext) {
    String userId = (String) toolContext.getContext().get("userId");
    // 使用 zoneId 查询时间；userId 可用于业务身份与日志等
}
```

上面的方法体仅示意参数读取；实际方法保留 `@Tool`、`@ToolParam` 及完整查询逻辑。

| 数据 | 来源 | 用途 |
|---|---|---|
| `zoneId` | 模型生成的工具调用参数 | 决定查询哪个时区 |
| `userId` | 后端通过 `.toolContext(...)` 提供 | 工具执行所需的身份等信息 |

- `ToolContext` 由框架注入，不要求模型填写，也不作为普通参数生成到工具输入 Schema 中。
- 上下文本身不发给模型；若工具把其中的数据写进返回结果，该结果通常仍会交给模型。
- 当前 `"tuaofei"` 是写死的演示值。聊天里说“我是 admin”不会改变它，这仅说明传参路径不同，不能证明已实现身份认证。
- 真实业务应从后端认证信息获取身份，并在工具内部执行权限检查；本项目尚未实现这套登录与授权流程。

### 7.4 returnDirect：结果交给谁

```java
@Tool(description = "查询当前时间", returnDirect = false)
```

| 设置 | 工具成功执行后的结果流向 |
|---|---|
| `false`（默认） | 交给模型，模型再组织回答 |
| `true` | 经结果转换后直接返回调用方，跳过模型对结果的再次处理 |

`true` 仍需要模型先提出工具调用请求，只省略工具执行后的模型处理。它不控制工具抛异常时由谁处理。

若模型在同一轮请求多个工具，所有被调用工具都设为 `true`，才会采用直接返回。当前时间和乘法工具均使用 `false`，方便汇总结果。

### 7.5 工具失败：返回错误文字与抛出异常

```java
// 方式一：Java 方法正常返回，框架按普通工具结果处理
return "查询失败：无效的时区名称 " + zoneId;

// 方式二：从工具向外抛出运行时异常
throw new IllegalArgumentException("无效的时区名称：" + zoneId, e);
```

这是两种替代写法，不是在同一执行分支依次执行。

| 工具行为 | 配置 | 处理方式 |
|---|---|---|
| 捕获后返回失败文字 | 不进入异常处理器 | 当作普通结果，结果流向由 `returnDirect` 决定 |
| 抛出运行时异常 | `throw-exception-on-error=false`（默认） | 框架转换错误信息，交给模型处理 |
| 抛出运行时异常 | `throw-exception-on-error=true` | 异常向应用传播，由应用处理 |

```properties
spring.ai.tools.throw-exception-on-error=false
```

默认异常处理器对受检异常和 `Error` 会继续抛出；本次实验使用的是运行时异常 `IllegalArgumentException`。

已通过 `Mars/Base` 无效时区实验验证异常向应用传播。接口为 SSE 时，可能表现为流中断或前端错误提示，不能简单认为一定会收到完整 HTTP 500 JSON。抛异常也不意味着模型一定会自动重试。

### 7.6 必填、可选与 Java 默认值

普通工具参数默认必填，可通过注解改成可选：

```java
@ToolParam(description = "IANA 时区名称；未指定时可省略", required = false)
String zoneId
```

可选只表示模型可以省略参数，默认值由 Java 实现：

```java
log.info("模型传入的原始时区：{}", zoneId);
zoneId = (zoneId == null || zoneId.isBlank())
        ? "Asia/Shanghai"
        : zoneId.strip();
```

- 不提供、空字符串或纯空白：本实现默认 `Asia/Shanghai`。
- 提供 `Asia/Tokyo`：查询东京。
- 提供非空但无效的 `Mars/Base`：进入无效时区处理，不替换成默认值。
- 模型主动填入 `Asia/Shanghai` 不等于执行了默认值分支；本次已完成可选参数及默认值实验。

### 7.7 工具定义与 JSON Schema（已对比日志）

```java
for (ToolCallback callback : callbacks) {
    var definition = callback.getToolDefinition();
    log.info("工具名称：{}，工具描述：{}，参数结构：{}",
            definition.name(), definition.description(), definition.inputSchema());
}
```

这段放在构造方法中，启动时就打印，不需要发送聊天消息。

实际观察到：

```json
{
  "type": "object",
  "properties": {
    "zoneId": {
      "type": "string",
      "description": "IANA 时区名称，例如 Asia/Shanghai、Asia/Tokyo"
    }
  },
  "required": ["zoneId"],
  "additionalProperties": false
}
```

以上省略 `$schema` 并简化了描述。改为 `required = false` 后，实际输出中的必填列表变为：

```json
"required": []
```

`zoneId` 仍保留在 `properties`，只是允许省略；`ToolContext` 不在参数结构里。`additionalProperties: false` 声明不接受额外字段，模型或接口是否严格遵守需要看其支持情况，不能把它当成身份鉴权机制。

### 7.8 多工具注册与选择（已验证）

新增乘法工具：

```java
@Tool(description = "计算两个整数的乘积。需要进行整数乘法运算时使用。")
public long multiply(
        @ToolParam(description = "第一个整数") int a,
        @ToolParam(description = "第二个整数") int b) {
    long result = (long) a * b;
    log.info("乘法工具已执行：{} × {} = {}", a, b, result);
    return result;
}
```

先转成 `long` 再相乘，避免两个 `int` 先相乘溢出后才转成 `long`。

2026-12-15 已完成的实验：

| 请求 | 已观察到的工具执行 |
|---|---|
| 查询东京当前时间 | `getCurrentTime` 收到 `Asia/Tokyo` |
| 计算 `137 × 249` | `multiply` 返回 `34113` |
| 查询时间并计算乘积 | 两个工具均执行 |

日志中两个工具在同一线程上依次执行，不能据此认定并行执行，也不能仅据此确定模型调用了几轮。启动时打印定义说明已注册，业务执行日志才说明 Java 方法真正执行。

```text
Executing tool call → 开始处理工具调用
业务日志 → 实际入参和结果
Converting tool result to JSON → 转换结果以便传递
```

本项已验证完成，无须重复测试。

当前 `DateTimeTools` 的工具描述写的是“当前北京时间”。方法支持指定 IANA 时区，未指定时默认使用 `Asia/Shanghai`。

接口：`GET /chat/tool/stream?message=...`。

> 代码：[ChatClientToolController.java](https://github.com/731016/xiaofei-ai-agent-knowledge/blob/main/src/main/java/com/xiaofei/aiknowledge/controller/ChatClientToolController.java) · [DateTimeTools.java](https://github.com/731016/xiaofei-ai-agent-knowledge/blob/main/src/main/java/com/xiaofei/aiknowledge/tools/DateTimeTools.java) · [CalculatorTools.java](https://github.com/731016/xiaofei-ai-agent-knowledge/blob/main/src/main/java/com/xiaofei/aiknowledge/tools/CalculatorTools.java)
>
> 参考：[Spring AI Tool Calling](https://docs.spring.io/spring-ai/reference/2.0/api/tools.html)。在线版本与项目版本可能不同，具体 API 以项目依赖和编译结果为准。

## 八、RAG、Embedding 与文档入库

> 本阶段已完成向量化、切片、入库、检索和手写 RAG 问答。员工手册样例已在前端验证回答与原文引用。

### 8.1 RAG 解决什么问题

RAG（检索增强生成）：先找到与问题相关的资料，再把原文片段和问题一起交给聊天模型回答。应用提供资料，不需要重新训练聊天模型。

| 能力 | 信息来源 |
|---|---|
| ChatMemory | 之前的对话历史 |
| Tool Calling | 应用执行工具后的结果 |
| RAG | 从文档中检索出的相关资料 |

三者可以组合，例如把文档检索封装成工具。

```text
文档准备：文本 → Document → 切片 → 向量化 → 保存原文、元数据和向量
在线问答：问题 → 向量化 → 检索片段 → 原文 + 问题 → 聊天模型回答
```

当前支持粘贴文本、切片入库、按问题检索原文和基于资料回答。来源标签由页面填写。

### 8.2 Embedding 的职责

Embedding 模型把文本转换成浮点数向量，供程序做相似度计算与语义检索。例如“密码忘了怎么办”和“通过邮箱重置密码”用词不同，但含义相关。

- 向量长度称为维度，本项目配置为 1024。
- 文档向量和问题向量必须处于兼容的向量空间，入门阶段使用同一模型及相同维度。
- Embedding 模型负责生成向量，DeepSeek 负责组织回答，两者可以来自不同服务商。
- 保存向量时仍需保留原文、元数据或可以取回原文的引用。
- 相似不保证事实正确，也不保证片段足以回答问题。

### 8.3 百炼 Embedding 专属配置（已接入）

复用现有 `spring-ai-starter-model-openai`，通过 OpenAI 兼容接口访问百炼。IDEA 后端运行配置中使用以下环境变量：

```text
DEEPSEEK_API_KEY=已有的聊天服务Key
DASHSCOPE_API_KEY=百炼APIKey
DASHSCOPE_BASE_URL=控制台提供的完整OpenAI兼容BaseURL
```

以上为占位说明，不把真实密钥写入笔记或代码。北京地域业务空间专属 Base URL 格式为：

```text
https://你的业务空间ID.cn-beijing.maas.aliyuncs.com/compatible-mode/v1
```

Key、地域与业务空间需要匹配。`DASHSCOPE_BASE_URL` 是本项目自定义的环境变量名，需要配置显式引用才会生效：

```properties
# 现有 DeepSeek 公共连接配置保留
spring.ai.model.embedding=openai
spring.ai.openai.embedding.api-key=${DASHSCOPE_API_KEY}
spring.ai.openai.embedding.base-url=${DASHSCOPE_BASE_URL}
spring.ai.openai.embedding.model=text-embedding-v4
spring.ai.openai.embedding.dimensions=1024
spring.ai.openai.embedding.encoding-format=float
```

Embedding 专属地址和 Key 覆盖公共连接配置，使聊天请求走 DeepSeek、向量化请求走百炼。已核对项目本地 Spring AI 2.0.3 的配置元数据：推荐使用 `embedding.model`，旧的 `embedding.options.model` 已弃用。

> 参考：[百炼 OpenAI Embedding 接口兼容](https://help.aliyun.com/zh/model-studio/embedding-interfaces-compatible-with-openai) · [Spring AI OpenAI Embeddings](https://docs.spring.io/spring-ai/reference/api/embeddings/openai-embeddings.html)。在线文档可能对应其他版本，具体属性以本地依赖为准。

### 8.4 最小向量化接口

核心调用：

```java
float[] vector = embeddingModel.embed(message);
```

`EmbeddingModel` 由 Spring 自动配置后通过构造方法注入。接口 `GET /ai/embedding?message=...` 返回：

```java
public record EmbeddingResult(
        String text,
        int dimensions,
        float[] preview) {}
```

```java
return new EmbeddingResult(
        message,
        vector.length,
        Arrays.copyOf(vector, Math.min(8, vector.length))
);
```

| 字段 | 含义 |
|---|---|
| `text` | 输入原文 |
| `dimensions` | 完整向量长度 |
| `preview` | 前 8 个数值，方便页面观察，不是完整向量 |

前端入口：`/demo/embedding`。页面支持输入、示例、维度与数值预览、耗时、原始 JSON 和错误展示。后续计算相似度必须使用完整向量，不能只用预览的 8 个数。

### 8.5 两段文本的余弦相似度

接口 `GET /ai/embedding/similarity?text1=...&text2=...`，已实现批量向量化和手写相似度计算：

```java
List<float[]> vectors = embeddingModel.embed(List.of(text1, text2));
float[] a = vectors.get(0);
float[] b = vectors.get(1);
double score = cosineSimilarity(a, b);
```

余弦相似度 = 点积 /（向量 A 的长度 × 向量 B 的长度）。

```java
double dot = 0;
double normA = 0;
double normB = 0;

for (int i = 0; i < a.length; i++) {
    double x = a[i];
    double y = b[i];
    dot += x * y;
    normA += x * x;
    normB += y * y;
}

double score = dot / (Math.sqrt(normA) * Math.sqrt(normB));
return Math.max(-1.0, Math.min(1.0, score));
```

以上为计算主体；实际方法先检查向量非空、维度一致，并拒绝零向量。将 float 值先赋给 double 变量，再累加。

- 范围为 -1 到 1，越大表示向量方向越接近。
- 分数不是“语义相同的概率”，不能直接理解成百分比。
- 相同文本通常接近 1；相关表达通常比不同主题更高，具体看模型返回结果，不预设固定实验数值。
- 不同模型不一定适用相同的相关性阈值。

前端入口：`/demo/embedding-similarity`。提供相同文本、相关表达、不同主题三组示例，并保留当前页面最近 10 次结果。此接口已有实现，笔记未记录具体实验分数。

### 8.6 Document：原文与元数据

```java
Document document = new Document(
        text,
        Map.of("source", "员工手册示例.md")
);
```

| 内容 | 作用 |
|---|---|
| `id` | 标识文档或片段 |
| `text` | 原文正文 |
| `metadata` | 来源、标题等信息，后续可展示来源或做过滤 |

切片后每个片段仍然是 `Document`，来源元数据会复制到派生片段。前端填写的 `source` 目前只是一个标签，不会读取该名称对应的磁盘文件。

### 8.7 TokenTextSplitter：切片与参数

当前项目使用：

```java
TokenTextSplitter splitter = TokenTextSplitter.builder()
        .withChunkSize(chunkSize)
        .withMinChunkSizeChars(20)
        .withMinChunkLengthToEmbed(0)
        .withPunctuationMarks(List.of('。', '？', '！', '；', '\n'))
        .withKeepSeparator(true)
        .build();

List<Document> documents = splitter.apply(List.of(document));
```

接口：`POST /ai/documents/split`，请求正文为 `{text, source, chunkSize}`；当前接口限制文本最多 20000 字符，chunkSize 为 50 到 800，未指定时默认 100。

以下默认值按项目 Spring AI 2.0.3 源码记录：

| 参数 | 默认值 | 含义与注意点 |
|---|---|---|
| `encodingType` | `CL100K_BASE` | Token 计算使用的分词规则，不会自动匹配百炼分词器 |
| `chunkSize` | `800` | 候选片段的目标 Token 数，不等于汉字数，也不是所有分支都保证的硬上限 |
| `minChunkSizeChars` | `350` | 候选片段最后标点位置超过该字符位置时，允许回退到标点切分 |
| `minChunkLengthToEmbed` | `5` | 仅保留字符长度大于该值的片段，名称包含 Embed 也不会因此调用向量模型 |
| `maxNumChunks` | `10000` | 主切分循环次数限制；达到后仍可能追加一个较大的剩余片段，不是严格的总片段上限 |
| `keepSeparator` | `true` | 主要影响普通片段内部的换行保留；首尾空白仍会 trim，尾部剩余文本另有换行处理 |
| `punctuationMarks` | `. ? ! \n` | 寻找断句位置时参考的字符，中文需要配置中文标点 |

切分过程：先取目标 Token 数的候选文本 → 若还有更多 Token，尝试在满足条件的最后一个指定标点后断开 → 处理剩余文本。

需要记住：

- `minChunkSizeChars` 是采用标点断点的条件，不保证每个片段至少有这么多字符。
- 剩余文本 Token 数不超过 chunkSize 时，当前实现不会继续按标点回退。
- `minChunkLengthToEmbed(0)` 保留所有非空片段，避免练习中的短片段被默认长度过滤。
- `keepSeparator(false)` 对普通片段替换系统换行，不会删除所有句号、问号等标点。
- CL100K_BASE 的 Token 数可能与百炼实际统计不同。
- 本次仅切分文本，不调用 Embedding 或聊天模型。

> 参考：[Spring AI ETL Pipeline / TokenTextSplitter](https://docs.spring.io/spring-ai/reference/2.0/api/etl-pipeline.html#_tokentextsplitter)。涉及尾部处理、循环限制等细节以项目版本源码为准。

### 8.8 apply、stream、map 与 toList 的作用

```java
List<ChunkResult> chunks = splitter.apply(List.of(document))
        .stream()
        .map(doc -> new ChunkResult(
                doc.getId(), doc.getText(), doc.getMetadata()))
        .toList();
```

| 步骤 | 输入与输出 |
|---|---|
| `List.of(document)` | 一个 Document 包装成 List，符合切片器参数类型 |
| `splitter.apply(...)` | 执行切片，得到 `List<Document>` |
| `.stream()` | 用 Java Stream 处理这些片段 |
| `.map(...)` | 每个 Document 转换成页面用的 ChunkResult，不再次切片或向量化 |
| `.toList()` | 收集为 `List<ChunkResult>`，列表不可修改 |

Lambda 的两种写法：

```java
.map(doc -> {
    return new ChunkResult(doc.getId(), doc.getText(), doc.getMetadata());
})

// 等价的表达式写法
.map(doc -> new ChunkResult(doc.getId(), doc.getText(), doc.getMetadata()))
```

这里的 Java 集合 Stream 与聊天接口的 `.stream()` 流式响应是不同机制。普通 for 循环加 ArrayList 可以表达类似转换过程，但 ArrayList 可修改，与 `.toList()` 的可修改性不同。

### 8.9 SimpleVectorStore：向量化并入库（已完成）

增加依赖，版本由现有 BOM 管理：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-vector-store</artifactId>
</dependency>
```

在 `VectorStoreConfig` 中创建共享的存储 Bean：

```java
@Bean
public VectorStore vectorStore(EmbeddingModel embeddingModel) {
    return SimpleVectorStore.builder(embeddingModel).build();
}
```

通过构造方法注入 `DocumentController`。前端将本次预览片段提交给 `POST /ai/documents/index`：

```java
List<Document> documents = request.chunks()
        .stream()
        .map(chunk -> new Document(
                chunk.id(), chunk.text(), chunk.metadata()))
        .toList();

vectorStore.add(documents);
return new IndexResult(documents.size());
```

以上为接口主体，项目实际代码先检查片段列表非空。入参是 `IndexRequest(List<ChunkResult> chunks)`，返回 `IndexResult(int indexedCount)`。

```text
本次预览片段 → 还原为 Document → add(documents)
                                     ↓
                         调用 EmbeddingModel → 保存数据
```

关键结论：

- `add()` 内部完成向量化，调用方不需要先手动生成向量再传入。
- 保存内容包含片段 ID、原文、元数据及向量，不是只存数字。
- 当前 SimpleVectorStore 使用内存存储，适合学习演示；本次未调用 save/load，也未接持久化数据库。
- 后端重启会丢失当前数据，刷新前端不会清空后端存储。
- 保留同一批片段 ID，重复添加相同 ID 会覆盖对应条目，但仍可能重新调用向量模型；重新切片生成新 ID 时，同样正文可能变成新的存储条目。
- 入库失败或取消浏览器等待不能保证后端没有写入；可能已经写入部分片段，需结合后端日志判断。
- 2026-12-16 已明确确认“完成入库”，此项记录为完成，不重复安排验证。

2026-12-17 的后端日志在 11:50 和 13:59 分别记录了 11 条 `Calling EmbeddingModel for document id`，对应两批按片段发起的向量化调用。

### 8.10 前端调试约定与页面入口

笔记记录已讲解的知识点、代码示例、实现状态和实际验证结果。学习安排维护在项目的学习计划中。

学习功能通过前端调试。新增或更新调试页时，同步在本笔记记录页面入口、调试步骤和当前状态。拿到实际验证结果后，补上输入、参数、关键输出与结论，并更新学习进度。Swagger 历史笔记用于查阅接口和排查依赖。

Vite 开发代理：`/chat` 和 `/ai` 均转发至 `http://localhost:8080`。前端不保存服务 API Key，不在页面加载时自动发起模型调用。

| 页面 | 前端路由 | 当前能力 |
|---|---|---|
| 文本向量化 | `/demo/embedding` | 输入文本、维度、前 8 个值、耗时、原始响应 |
| 文本相似度 | `/demo/embedding-similarity` | 两段文本比较、示例、最近 10 次结果 |
| 文档读取、切片、入库与问答 | `/demo/document-split` | TXT 读取、切片预览、向量化入库、片段检索、手写与 Advisor 问答对照 |
| Markdown 文档读取 | `/demo/markdown-read` | 对照 Markdown 原文、Document 正文和元数据 |
| PDF 读取、逐页切片和入库 | `/demo/pdf-read` | 核对原页和切片的正文、页码及来源，向量化入库后回查 |
| 文档页「检索与问答」页签 | `/demo/document-split#document-search` | 分为「片段检索」「手写 RAG 对照」「Advisor 对照」「查询改写对照」「查询扩展对照」「片段重排序」「检索后处理」「来源过滤对照」八个页签，示例问题在输入框下方 |

演示列表按学习顺序在各分类中从左到右排列：

```text
进阶能力：Advisor → ChatMemory → Tool Calling
RAG：文本向量化 → 文本相似度 → 文档切片、入库、检索与问答
```

> 代码：[EmbeddingController.java](https://github.com/731016/xiaofei-ai-agent-knowledge/blob/main/src/main/java/com/xiaofei/aiknowledge/controller/EmbeddingController.java) · [DocumentController.java](https://github.com/731016/xiaofei-ai-agent-knowledge/blob/main/src/main/java/com/xiaofei/aiknowledge/controller/DocumentController.java) · [VectorStoreConfig.java](https://github.com/731016/xiaofei-ai-agent-knowledge/blob/main/src/main/java/com/xiaofei/aiknowledge/config/VectorStoreConfig.java)

### 8.11 相似度检索与前端调试

2026-12-17 已在 `DocumentController` 实现 `POST /ai/documents/search`，并通过文档页面验证员工手册片段检索。

`similaritySearch()` 会生成问题向量，与已入库的文档向量计算相似度，再按分数从高到低返回原文片段。这个接口返回检索结果，后续可以将这些片段交给 DeepSeek 生成回答。[Spring AI 向量存储检索](https://docs.spring.io/spring-ai/reference/api/vectordbs.html#_reading_from_a_vector_store)

```java
String query = searchInput.query().strip();
SearchRequest request = SearchRequest.builder()
        .query(query)
        .topK(searchInput.topK())
        .similarityThreshold(searchInput.threshold())
        .build();

List<SearchHit> matches = vectorStore.similaritySearch(request)
        .stream()
        .map(doc -> new SearchHit(
                doc.getId(), doc.getText(), doc.getScore(), doc.getMetadata()))
        .toList();

return new SearchResult(query, searchInput.topK(), searchInput.threshold(), matches);
```

以上为参数校验后的调用主体。三个请求字段均为必传字段，校验失败时返回 HTTP 400。

| 请求字段 | 当前后端限制 | 作用 |
|---|---|---|
| `query` | 非空白，原始输入不超过 2000 字符 | 去除首尾空白后用于检索 |
| `topK` | 1 到 10 的整数 | 限制最多返回多少片段 |
| `threshold` | 0 到 1 之间的有限数值 | 仅保留达到门槛的片段 |

`topK` 是上限。比如设置 `topK = 3`，只有一个片段达到门槛时就只返回一个。匹配列表也可能为空。

文档页面初始填写 Top K 为 `3`，相似度门槛为 `0`，由前端随请求传入。直接调用接口时也要传入这两个参数。

```text
POST /ai/documents/search
请求：{query, topK, threshold}
响应：{query, topK, threshold, matches: [{id, text, score, metadata}]}
```

`SearchInput` 接收入参，`SearchHit` 保存命中片段的 ID、原文、分数和元数据，`SearchResult` 将检索参数与结果一并返回，便于页面展示本次请求。页面按返回顺序展示排名，可查看片段原文及 `metadata.source`。

前端调试从文档页面的[检索与问答页签](http://localhost:5173/demo/document-split#document-search)开始。文本读取、切片和入库单独放在同页的「文本切片」页签。

1. 如已重启后端，先重新切片并入库，恢复内存中的资料。
2. 用示例员工手册提问“我忘记登录密码了，怎么办？”，先保留 Top K 为 `3`、门槛为 `0`，在「片段检索」页签点击「检索片段」。
3. 记录命中片段的原文、相似度和来源，再对比提高门槛或调整 Top K 后的结果。

首次检索的问题是「我忘记登录密码了，怎么办？」。Top K 为 `3`，门槛为 `0`，三条结果来自 `员工手册示例.md`。

| 排名 | 分数 | `chunk_index` | 命中内容 |
|---|---:|---:|---|
| 1 | 0.558285 | 1 | 工作邮箱不可用时联系信息技术部门核实身份 |
| 2 | 0.531483 | 0 | 在登录页找回密码，通过邮箱验证码设置新密码 |
| 3 | 0.422263 | 3 | 临时权限与考勤 |

前两条来自同一父文档的相邻片段。常规重置步骤排在第 2 名，只取 Top 1 会漏掉这部分。按本轮分数推算，门槛 `0.50` 会保留前两条，`0.55` 会过滤掉常规步骤。

### 8.12 手写 RAG 问答与原文引用

文档页面「手写 RAG 对照」页签里的「检索并回答」调用 `POST /ai/documents/answer`，使用和检索接口相同的 `query`、`topK`、`threshold`。后端复用 `search(searchInput)` 的校验和检索，将命中原文按排名编号，并从 `metadata.source` 读取来源。提示词要求 DeepSeek 依据提供的资料回答，引用支持结论的片段编号。

```java
SearchResult result = search(searchInput);
List<SearchHit> hits = result.matches();

// 有命中时，将编号、来源和原文拼成 context。
String answer = chatClient.prompt()
        .system(systemInstructions)
        .user(u -> u.text(userTemplate)
                .param("context", context.toString())
                .param("question", result.query()))
        .call()
        .content();
```

示例中的 `systemInstructions` 和 `userTemplate` 在实际代码中以内联文本块定义。`AnswerResult` 返回 `query`、`topK`、`threshold`、`matches` 和 `answer`，页面将 `[1]`、`[2]` 与对应原文卡片一起展示。没有命中时直接返回「资料不足，无法根据现有资料回答。」空模型回答由接口返回 HTTP 502。这两个分支是当前实现，以下实测覆盖有命中的路径。

**前端实测**使用同一个忘记密码的问题，门槛为 `0`，页面返回了 3 个片段，来源均为 `员工手册示例.md`。

| 资料 | 分数 | `chunk_index` | 本次回答如何使用 |
|---|---:|---:|---|
| `[1]` | 0.564430 | 1 | 支持邮箱不可用时联系信息技术部门，以及不要分享密码或验证码 |
| `[2]` | 0.529748 | 0 | 支持通过邮箱验证码设置新密码，以及新密码的设置建议 |
| `[3]` | 0.421636 | 3 | 讲账号权限与考勤，回答未引用 |

这次回答先讲常规重置步骤并引用 `[2]`，再讲邮箱不可用的处理办法并引用 `[1]`。两段回答都有原文支持。按本轮分数推算，门槛 `0.50` 会保留两条相关片段，`0.55` 会过滤掉常规步骤。两组阈值是依据现有分数的推算。

### 8.13 对照手写 RAG 与 QuestionAnswerAdvisor

打开前端 `/demo/document-split`，在「文档检索与问答」中对比两次请求。

1. 点击「填入示例长文」「开始切片」，再点击「将上述片段向量化入库」。后端重启后需要重新入库。
2. 点击「填写账号问题」，使用「我忘记登录密码了，怎么办？」。设置 Top K 为 `3`、相似度门槛为 `0.55`，复现下文的实测。
3. 打开「手写 RAG 对照」页签，先点「检索并回答」，调用 `POST /ai/documents/answer`。保持问题和参数相同，再点「QuestionAnswerAdvisor 问答」，调用 `POST /ai/documents/answer/advisor`。两个请求都发送 `query`、`topK` 和 `threshold`。
4. 对比并排显示的两份回答。用手写 RAG 卡片中的文档 ID 对照 Advisor 返回的片段和顺序，再检查两份回答的重置密码步骤能否在原文中找到依据。

手写路径由 Controller 检索、编号并组装上下文。Advisor 路径通过 `QuestionAnswerAdvisor` 检索并向提示词加入资料，再从响应元数据的 `RETRIEVED_DOCUMENTS` 读取命中片段。手写路径的提示词要求标注 `[1]` 等片段编号，对照时也要看两种提示词对回答格式的约定。

**前端实测**使用忘记登录密码的问题，Top K 为 `3`，相似度门槛为 `0.55`。手写 RAG 和 Advisor 都只返回了一条片段，文档 ID 同为 `ead2eff7-80eb-43b3-96b6-0c07a03bab1d`。Advisor 页面显示相似度 `0.563145`，来源为 `员工手册示例.md` 的 `chunk_index=1`。Top K 是返回上限。本次只有这条片段达到 `0.55` 的门槛，所以两条路径都只返回一条。

| 路径 | 本次回答 |
|---|---|
| 手写 RAG | 引用 `[1]` 说明工作邮箱无法使用时应联系信息技术部门，并指出资料缺少具体的密码重置步骤和联系方式。 |
| QuestionAnswerAdvisor | 同样说明无法给出具体的找回步骤，复述了联系信息技术部门核实身份以及保护密码和验证码的建议。回答未标注片段编号，页面仍显示了命中的原文。 |

第 8.12 节在门槛为 `0` 时命中了写有重置流程的 `chunk_index=0`，当时的相似度为 `0.529748`。本次门槛为 `0.55`，返回结果中没有这个片段。本次返回的片段覆盖的是邮箱无法使用时的处理方式，两种回答都说明了具体重置步骤的资料缺口。这个样例验证了两条路径能返回相同的命中片段，回答均有该片段支持。

### 8.14 RetrievalAugmentationAdvisor 与 QuestionAnswerAdvisor 对照

`QuestionAnswerAdvisor` 接收向量库和 `SearchRequest`，在 Advisor 内完成检索和提示词增强。`RetrievalAugmentationAdvisor` 把查找片段交给 `DocumentRetriever`，再由 `QueryAugmenter` 把资料加入用户问题。本节对照实验使用 `VectorStoreDocumentRetriever` 和默认的 `ContextualQueryAugmenter`。[Spring AI 2.0 RAG 文档](https://docs.spring.io/spring-ai/reference/2.0/api/retrieval-augmented-generation.html)

1. 在 Maven 中加入 `org.springframework.ai:spring-ai-rag`，沿用项目的 Spring AI BOM。重新加载 Maven 后，确认 IDEA 能找到 `RetrievalAugmentationAdvisor` 和 `VectorStoreDocumentRetriever`。
2. 用请求的 `topK` 与 `threshold` 配置检索器，通过 `.documentRetriever(documentRetriever)` 交给 Advisor，再用 `.advisors(advisor)` 注册到这次 ChatClient 调用。单查询练习可用 `SyncTaskExecutor`，避免为每个请求创建默认检索线程池。用 `.call().chatResponse()` 保留回答和元数据。
3. 从模型响应中取得回答和本次使用的文档。手写的上一节 Advisor 接口从 `QuestionAnswerAdvisor.RETRIEVED_DOCUMENTS` 取文档，新接口使用 `RetrievalAugmentationAdvisor.DOCUMENT_CONTEXT`。后者存放的是交给 `QueryAugmenter` 的片段。[Spring AI 2.0.3 源码](https://github.com/spring-projects/spring-ai/blob/v2.0.3/spring-ai-rag/src/main/java/org/springframework/ai/rag/advisor/RetrievalAugmentationAdvisor.java)

组装返回值前可以在临时的 `501` 占位行打断点，从前端点一次新按钮，检查 `chatResponse` 是否有模型回答。响应尚未封装成 `AnswerResult` 时，继续执行会收到临时的 `501`。这次点击会实际调用模型。

**前端对照**沿用 `/demo/document-split` 的「文档检索与问答」。新按钮「RetrievalAugmentationAdvisor 问答」请求 `POST /ai/documents/answer/retrieval-augmentation`，发送 `query`、`topK`、`threshold`。响应沿用 `AnswerResult`，包含原请求参数、`answer` 和 `matches`，每条命中返回 `id`、`text`、`score` 和 `metadata`。

1. 后端重启后，在同一页将员工手册样例切片并入库一次。点击「填写账号问题」，设置 Top K 为 `3`、相似度门槛为 `0.55`。
2. 打开「Advisor 对照」页签，先点「QuestionAnswerAdvisor 问答」，再点「RetrievalAugmentationAdvisor 问答」。页面在问题和参数相同时显示两份回答。核对文档 ID、顺序和原文能支持的结论。
3. 将门槛改为 `0.50` 后，再按同样顺序运行两个按钮，核对写有密码重置流程的片段和两份回答。

**第一轮前端实测**使用「我忘记登录密码了，怎么办？」，Top K 为 `3`，相似度门槛为 `0.55`。两个 Advisor 各命中一条片段，文档 ID 均为 `aa02e77b-8f8f-43a4-9ab4-58f0743dc82e`。片段来自 `员工手册示例.md` 的 `chunk_index=1`。RetrievalAugmentationAdvisor 页面显示相似度 `0.558473`，请求总耗时为 `485 ms`。

| 路径 | 本次回答 |
|---|---|
| QuestionAnswerAdvisor | 说明资料缺少具体的密码找回步骤，并复述了工作邮箱无法使用时应联系信息技术部门的处理办法。 |
| RetrievalAugmentationAdvisor | 回答「我不知道」。 |

本次命中的片段只交代了工作邮箱无法使用时如何处理，具体密码重置流程需要其他片段。两边命中相同，回答方式不同。RetrievalAugmentationAdvisor 默认使用的 ContextualQueryAugmenter 要求模型在资料找不到答案时直接说明不知道，本次回答符合这条规则。[Spring AI 2.0.3 默认提示词](https://github.com/spring-projects/spring-ai/blob/v2.0.3/spring-ai-rag/src/main/java/org/springframework/ai/rag/generation/augmentation/ContextualQueryAugmenter.java#L48-L64)

**第二轮前端实测**沿用同一个问题和同一批文档，把相似度门槛从 `0.55` 调为 `0.50`。两个 Advisor 都命中以下两条片段，顺序一致。

| 排名 | 文档 ID | 片段 | 相似度 | 原文内容 |
|---|---|---|---:|---|
| 1 | `aa02e77b-8f8f-43a4-9ab4-58f0743dc82e` | `chunk_index=1` | 0.558473 | 工作邮箱不可用时联系信息技术部门，保护密码和验证码。 |
| 2 | `0b0aed91-7538-4339-8431-bb6e3b790167` | `chunk_index=0` | 0.533425 | 在登录页找回密码，通过邮箱收取验证码，验证后设置新密码。 |

重置流程片段的相似度为 `0.533425`，达到 `0.50` 门槛，低于第一轮的 `0.55`。两种回答都写出了邮箱验证码重置流程和新密码建议。QuestionAnswerAdvisor 还补充了邮箱不可用时的处理方式，RetrievalAugmentationAdvisor 主要回答了常规重置流程。两轮对照都已完成。

### 8.15 在 RetrievalAugmentationAdvisor 中改写检索问题

`RewriteQueryTransformer` 先调用模型，把原问题改写成更适合检索的一条查询。Advisor 用改写后的查询搜索向量库，再把命中片段和原问题交给增强器来生成回答。本节比较同一个 Advisor 在开启改写前后的检索结果。改写路径会多一次模型调用。[Spring AI 2.0 查询改写文档](https://docs.spring.io/spring-ai/reference/2.0/api/retrieval-augmented-generation.html)

1. 沿用已有的 `spring-ai-rag`。在 Controller 中准备新增方法 `answerWithQueryRewrite`，复用原请求校验。用 `RewriteQueryTransformer.builder().chatClientBuilder(chatClient.mutate()).build()` 构建改写器。
2. 通过 Advisor 的 `.queryTransformers(...)` 接入改写器。用同一个向量库和相同的 Top K、相似度门槛。记录实际传给检索器的查询文本，一次改写即可得到检索和页面展示所需的文本。
3. 在已有的问答响应字段基础上增加 `rewrittenQuery`。其中 `query` 返回原始问题，`rewrittenQuery` 返回实际检索词。命中片段仍通过 `RetrievalAugmentationAdvisor.DOCUMENT_CONTEXT` 读取。

**前端对照**在 `/demo/document-split` 的「文档检索与问答」区，打开「查询改写对照」页签。「原问题直接问答」使用原有 RetrievalAugmentationAdvisor 接口，直接用原问题检索。「改写问题后问答」调用 `POST /ai/documents/answer/retrieval-augmentation/rewrite`。两个按钮发送相同的 `query`、`topK`、`threshold`，改写接口返回 `query`、`topK`、`threshold`、`answer`、`matches` 和 `rewrittenQuery`。每条命中仍包含 `id`、`text`、`score` 和 `metadata`。

1. 确认员工手册样例已经切片入库，后端刚重启时重新入库一次。点击「填写口语问题」，使用「进不去系统了，工作邮箱也用不了了，该找谁帮我恢复？」。设 Top K 为 `3`、相似度门槛为 `0`。
2. 在「查询改写对照」页签先点基线「原问题直接问答」，再点对照「改写问题后问答」。问题和参数相同时，页面并排展示两次的回答、命中文档 ID、分数与排序，并列出实际检索词。
3. 看两边是否都命中提到联系信息技术部门的片段，以及该片段的排序是否变化。记录实际改写词和命中结果。两组结果也可能相同，按实测记录。

**前端实测**在同一批「员工手册示例.md」切片上，使用问题「进不去系统了，工作邮箱也用不了了，该找谁帮我恢复？」、Top K 为 `3`、相似度门槛为 `0.50`。默认改写生成的实际检索词为 `Cannot access system; work email unavailable; who to contact for account recovery?`。

| 片段 | 文档 ID | 原问题直接检索 | 默认改写后检索 |
|---|---|---|---|
| `chunk_index=1`，邮箱不可用时联系信息技术部门 | `4bc6dd05-9727-42f6-948b-7e7a689caccf` | 第 1，0.739494 | 第 1，0.664766 |
| `chunk_index=0`，通过邮箱验证码重置密码 | `01527cac-144e-4857-8609-2ecee352d30b` | 第 2，0.532896 | 本次未返回 |
| `chunk_index=3`，临时权限和考勤 | `ea162d3a-d6d1-447a-a41c-fd278919af64` | 第 3，0.508491 | 本次未返回 |

本次改写前后，能直接回答问题的片段都排第一，两份回答也都建议联系信息技术部门核实身份后恢复账号。改写后返回的片段从三条减为一条，关键片段的分数也下降了。这组结果说明在本次问题和门槛下，默认改写缩小了返回范围，关键片段仍被保留。

**自定义提示词实测**在 `RewriteQueryTransformer` 中使用 `.promptTemplate(...)`，要求使用原问题的语言并保留关键条件。已验证实际检索词是中文，且保留了「工作邮箱不可用」和「恢复账号」两个条件。本次回执未包含完整检索词及命中排序，当前结论覆盖语言和条件保留。

### 8.16 用 DocumentPostProcessor 处理检索结果

`DocumentRetriever` 先按相似度门槛检索，最多取 Top K 条候选。`DocumentPostProcessor` 随后接收查询和候选文档，可以筛选、去重或重排。本节先用 `.limit(2)` 保留候选的前两条，观察初始检索数与实际传给回答模型的片段数。[Spring AI 2.0 RAG 文档](https://docs.spring.io/spring-ai/reference/2.0/api/retrieval-augmented-generation.html)

1. 在 Controller 新建 `answerWithPostProcessing`，复用原请求校验与 `AnswerResult`。创建一个 `DocumentPostProcessor` 匿名类，显式实现 `process(Query query, List<Document> documents)`，返回 `documents.stream().limit(2).toList()`。候选不足两条时保留已命中的片段。
2. 在新接口的 RetrievalAugmentationAdvisor 上用 `.documentPostProcessors(...)` 注册。两边使用同一向量库、原问题和检索参数。此时 `DOCUMENT_CONTEXT` 中的是处理后交给提示词增强器的文档。[Spring AI 2.0.3 Advisor 源码](https://github.com/spring-projects/spring-ai/blob/v2.0.3/spring-ai-rag/src/main/java/org/springframework/ai/rag/advisor/RetrievalAugmentationAdvisor.java#L125-L139)

**前端对照**打开 `/demo/document-split` 的「检索后处理」页签。基线「原始片段问答」使用现有 RetrievalAugmentationAdvisor 接口，对照「应用后处理并回答」调用 `POST /ai/documents/answer/retrieval-augmentation/post-processing`。请求仍是 `query`、`topK`、`threshold`，响应沿用 `AnswerResult` 的 `query`、`topK`、`threshold`、`answer` 和 `matches`。

1. 在同一批已入库的员工手册上点「填写账号问题」，设 Top K 为 `3`、相似度门槛为 `0`。
2. 依次点基线和对照。如果基线返回三条，对照应返回相同顺序的前两条，页面上的请求 Top K 仍是 `3`。
3. 在后处理器中观察收到的候选数，再核对前端的文档 ID、顺序与片段数，确认两处的数量分别来自哪个阶段。

**前端实测**基线返回了 3 条原始片段，后处理结果保留前 2 条，页面上的 Top K 仍为 `3`。这验证了 Top K 限制候选检索数，`DocumentPostProcessor` 决定从候选中保留哪些资料交给模型。

### 8.17 用 TextReader 读取 TXT 文件

第 3 周的文档准备还包含读取。先用 Spring AI 的 `TextReader` 将 UTF-8 TXT 读成 `Document`，再把正文和文件名交给已有的切片页面。读取阶段产生原始文档，切片阶段转换文档，入库阶段写入向量库。[Spring AI 2.0 ETL 文档](https://docs.spring.io/spring-ai/reference/2.0/api/etl-pipeline.html)

- 后端学习接口为 `POST /ai/documents/read`，请求类型为 `multipart/form-data`，文件字段为 `file`。用 `MultipartFile.getResource()` 把上传内容交给 `TextReader`，通过 `read()` 得到 `List<Document>`，从单个 TXT 读取一个 Document。
- 单个 UTF-8 TXT 的上限为 2 MB（2,097,152 字节）。读取接口返回完整 `text` 和来源文件名 `source`。页面把超过单次请求长度的正文分成多批，每批最多 20,000 字符。
- `/demo/document-split` 的「原始文档」区提供「上传 TXT 并读取」和「读取示例 TXT」。前端用 `FormData` 发送请求，由浏览器生成带边界的 Content-Type。成功后自动填入正文和来源，用户可继续点「开始切片」和「将上述片段向量化入库」。

#### 长文分批切片

前端按字符数对正文分批，优先在段落或换行处断开。每批分别通过 `POST /ai/documents/split` 交给后端，后端再按所设 Token 数生成用于检索的片段。分批时保留表单中的完整原文。

在文档页打开长文后，可以点「一键切片」，按顺序处理所有尚未完成的批次。每个请求完成后保存结果，再发送下一批，页面显示已完成批数。遇到错误或取消时，已完成的结果会保留，再点「一键切片」可处理剩余批次。页面也提供「切片本批」，方便单独处理一批。

每批的预览和入库状态保留在当前页面。向量化入库由用户选中批次后手动触发。片段沿用文件来源 `metadata.source`，多批时另记录 `batch_number` 和 `total_batches`。

联调使用一份 24,007 字符的文本，前端分成 20,000 和 4,007 字符两批。两批请求均返回 HTTP 200，分别生成 22 和 5 个片段，结果保留来源标签和末尾内容。边界检查覆盖了恰好 20,000 字符、段落换行和 emoji。 [文档调试页](http://localhost:5173/demo/document-split)

一键切片的模拟请求测试覆盖三批顺序提交、第 2 批失败后跳过已完成批次继续，以及取消时停止后续请求。测试中的请求全部发往切片接口。

**前端实测** 已确认本轮 TXT 读取与一键切片调试完成。

#### TXT 读取接口示例

Spring Boot 将单文件上限设为 `2MB`，整个 multipart 请求上限设为 `3MB`，给表单开销留出空间。[Spring Boot Multipart 配置](https://docs.spring.io/spring-boot/4.0/api/java/org/springframework/boot/servlet/autoconfigure/MultipartProperties.html)

本地接口实测中，2,097,152 字节的 TXT 返回 HTTP 200，正文完整。增加 1 字节后返回 HTTP 413。

```java
package com.xiaofei.aiknowledge.controller;


import org.springframework.ai.reader.TextReader;
import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;
import org.springframework.util.StringUtils;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.multipart.MultipartFile;
import org.springframework.web.server.ResponseStatusException;

import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.util.Locale;

@RestController
public class DocumentReadController {

    private static final long MAX_FILE_BYTES = 2L * 1024 * 1024;

    public record ReadResult(String text, String source) {
    }

    @PostMapping(value = "/ai/documents/read", consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
    public ReadResult read(@RequestParam("file") MultipartFile file) {
        if (file.isEmpty() || file.getSize() > MAX_FILE_BYTES) {
            throw new ResponseStatusException(
                    HttpStatus.BAD_REQUEST, "文件不能为空，大小不能超过 2 MB");
        }

        String originalFilename = file.getOriginalFilename();
        String source = originalFilename == null
                ? ""
                : StringUtils.getFilename(originalFilename.replace('\\', '/'));
        if (source == null || source.length() > 2000
                || !source.toLowerCase(Locale.ROOT).endsWith(".txt")) {
            throw new ResponseStatusException(
                    HttpStatus.BAD_REQUEST, "请选择文件名不超过 2000 字符的 TXT 文件");
        }

        TextReader textReader = new TextReader(file.getResource());
        textReader.setCharset(StandardCharsets.UTF_8);
        String text;
        try {
            // 一个 TXT 读成一个 Document，取正文回填切片表单。
            text = textReader.read().getFirst().getText();
        } catch (RuntimeException e) {
            if (e.getCause() instanceof IOException) {
                throw new ResponseStatusException(
                        HttpStatus.BAD_REQUEST, "TXT 文件读取失败", e);
            }
            throw e;
        }

        if (text != null && text.startsWith("\uFEFF")) {
            text = text.substring(1);
        }
        if (text == null || text.isBlank()) {
            throw new ResponseStatusException(
                    HttpStatus.BAD_REQUEST, "正文不能为空");
        }

        return new ReadResult(text, source);
    }
}
```

### 8.18 用 MarkdownDocumentReader 读取 Markdown

`TextReader` 将 TXT 读成一个原始 `Document`。`MarkdownDocumentReader` 解析 Markdown 的结构并产出 `List<Document>`，标题可进入元数据，正文进入各份文档的 `text`。开启 `withHorizontalRuleCreateDocument(true)` 后，独立的 `---` 分隔线可形成新的文档边界。 [Spring AI Markdown 文档](https://docs.spring.io/spring-ai/reference/2.0/api/etl-pipeline.html#_markdown)

使用 `org.springframework.ai:spring-ai-markdown-document-reader` 依赖，版本由项目的 Spring AI BOM 管理。后端读取示例的核心代码如下。

```java
var config = MarkdownDocumentReaderConfig.builder()
        .withHorizontalRuleCreateDocument(true)
        .withAdditionalMetadata("source", source)
        .build();
var documents = new MarkdownDocumentReader(file.getResource(), config).get();
```

`source` 来自上传的文件名，`file.getResource()` 将上传内容交给读取器。每份结果保留 `id`、`text` 和 `metadata`，以便对照标题、正文和来源。

前端「读取示例 Markdown」提交含两个二级标题和一条分隔线的样例。请求为 `POST /ai/documents/read/markdown`，使用 `multipart/form-data`，字段名为 `file`。响应为 `{id, text, metadata}[]`，页面按文档分别展示正文和元数据。上传支持非空的 UTF-8 `.md`，文件最多 2 MB。 [打开 Markdown 调试页](http://localhost:5173/demo/markdown-read)

前端入口已完成构建和 lint 检查。当前记录覆盖读取示例和前端响应约定。

#### 后端接续与验证

在项目 pom.xml 的 dependencies 中加入下方依赖，使用已有的 Spring AI BOM 版本管理。重新加载 Maven 后，在现有的 DocumentReadController 中增加 readMarkdown 方法和 MarkdownPart 返回类型，复用已有的 MAX_FILE_BYTES。

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-markdown-document-reader</artifactId>
</dependency>
```

```java
// 补充到 DocumentReadController 的 import 区域。
import org.springframework.ai.document.Document;
import org.springframework.ai.reader.markdown.MarkdownDocumentReader;
import org.springframework.ai.reader.markdown.config.MarkdownDocumentReaderConfig;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;
```

```java
@PostMapping(value = "/ai/documents/read/markdown",
        consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
public List<MarkdownPart> readMarkdown(@RequestParam("file") MultipartFile file) {
    if (file.isEmpty() || file.getSize() > MAX_FILE_BYTES) {
        throw new ResponseStatusException(
                HttpStatus.BAD_REQUEST, "文件不能为空，大小不能超过 2 MB");
    }

    String originalFilename = file.getOriginalFilename();
    String source = originalFilename == null
            ? ""
            : StringUtils.getFilename(originalFilename.replace('\\', '/'));
    if (source == null || source.length() > 200
            || !source.toLowerCase(Locale.ROOT).endsWith(".md")) {
        throw new ResponseStatusException(
                HttpStatus.BAD_REQUEST, "请选择文件名不超过 200 字符的 .md 文件");
    }

    MarkdownDocumentReaderConfig config = MarkdownDocumentReaderConfig.builder()
            .withHorizontalRuleCreateDocument(true)
            .withAdditionalMetadata("source", source)
            .build();

    // 每份 Document 都有自己的正文和元数据，逐份返回给前端预览。
    MarkdownDocumentReader reader = new MarkdownDocumentReader(file.getResource(), config);
    List<MarkdownPart> parts = new ArrayList<>();
    for (Document document : reader.get()) {
        parts.add(new MarkdownPart(
                document.getId(), document.getText(), document.getMetadata()));
    }
    return parts;
}

public record MarkdownPart(String id, String text, Map<String, Object> metadata) {
}
```

重启后端后打开 Markdown 调试页，点击「读取示例 Markdown」。查看分隔线前后的「账号与密码」和「差旅报销」是否分别出现在两份 Document 中，并检查每份的 metadata.source 是否都是「员工手册示例.md」。切换预览分页，分别观察正文与标题相关的元数据。

**本地接口实测** `POST /ai/documents/read/markdown` 返回 HTTP 200，后端离线编译通过。用「员工手册示例.md」验证时，返回「账号与密码」「差旅报销」两份 Document。两份的 `metadata.category` 都是 `header_2`，`metadata.title` 分别是对应的小节标题，`metadata.source` 都是上传文件名。

| 输入结构 | 返回文档数 | 观察 |
|---|---:|---|
| 两个二级标题，带 `---` | 2 | 两个小节各有正文和标题元数据 |
| 两个二级标题，去掉 `---` | 2 | 两个标题仍分别开启文档 |
| 一个二级标题、两段正文，中间带 `---` | 2 | 第一份保留标题，第二份在分隔线后只携带 `source` |
| 一个二级标题、两段正文，去掉 `---` | 1 | 两段正文处在同一份文档中 |

下面的样本用于单独验证 `---`。在「上传 Markdown」中传入文件，然后删掉分隔线另测一次。两次都保留同一个标题和两段正文。

```markdown
## 账号与密码

段落一：忘记密码时，可以在登录页申请找回。

---

段落二：工作邮箱不可用时，请联系信息技术部门。
```

### 8.19 用 PagePdfDocumentReader 按页读取 PDF

Markdown 读取用标题和分隔线组织文档。本节对照 PDF 的物理页，练习从 PDF 的文字层提取正文，并保留页码与文件来源。`withPagesPerDocument(1)` 让读取器每次把一页文字组织成一份 Document。以后给笔记 Agent 做引用时，原文 PDF 与页码一起定位。 [Spring AI PDF 读取文档](https://docs.spring.io/spring-ai/reference/2.0/api/etl-pipeline.html#_pdf)

在 `pom.xml` 的 `<dependencies>` 里加入下面的依赖，版本用项目的 Spring AI 2.0.3 BOM 管理。重新加载 Maven。

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-pdf-document-reader</artifactId>
</dependency>
```

在现有 `DocumentReadController` 中新增完整方法和 `PdfPart`，复用 `MAX_FILE_BYTES`。需要补上 `org.springframework.ai.reader.pdf.PagePdfDocumentReader`、`org.springframework.ai.reader.pdf.config.PdfDocumentReaderConfig` 和 `java.util.HashMap` 三个导入。

```java
@PostMapping(value = "/ai/documents/read/pdf",
        consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
public List<PdfPart> readPdf(@RequestParam("file") MultipartFile file) {
    if (file.isEmpty() || file.getSize() > MAX_FILE_BYTES) {
        throw new ResponseStatusException(
                HttpStatus.BAD_REQUEST, "文件不能为空，大小不能超过 2 MB");
    }

    String originalFilename = file.getOriginalFilename();
    String source = originalFilename == null
            ? ""
            : StringUtils.getFilename(originalFilename.replace('\\', '/'));
    if (source == null || source.length() > 200
            || !source.toLowerCase(Locale.ROOT).endsWith(".pdf")) {
        throw new ResponseStatusException(
                HttpStatus.BAD_REQUEST, "请选择文件名不超过 200 字符的 PDF");
    }

    PdfDocumentReaderConfig config = PdfDocumentReaderConfig.builder()
            .withPagesPerDocument(1)
            .build();

    List<Document> documents;
    try {
        documents = new PagePdfDocumentReader(file.getResource(), config).get();
    } catch (RuntimeException exception) {
        if (exception.getCause() instanceof IOException) {
            throw new ResponseStatusException(
                    HttpStatus.BAD_REQUEST, "PDF 读取失败", exception);
        }
        throw exception;
    }

    List<PdfPart> parts = new ArrayList<>();
    for (Document document : documents) {
        // 保留读取器产生的页码信息，再补上应用统一的来源标签。
        Map<String, Object> metadata = new HashMap<>(document.getMetadata());
        metadata.put("source", source);
        parts.add(new PdfPart(document.getId(), document.getText(), metadata));
    }
    return parts;
}

public record PdfPart(String id, String text, Map<String, Object> metadata) {
}
```

**前端对照** 打开 `/demo/pdf-read`，上传一个小于或等于 2 MB、有可选中文字的两页 PDF。页面发送 `multipart/form-data` 的 `file` 到 `POST /ai/documents/read/pdf`，响应为包含 `id`、`text`、`metadata` 的数组。分别翻看两份文档，核对正文是否对应原页、`metadata.page_number` 是否分别为 `1` 和 `2`，以及 `metadata.source` 是否一致。纯扫描图像的文字提取属于后续 OCR 内容。

**本地接口实测** 后端离线编译通过。用项目中的 `docs/pdf示例.pdf` 请求 `POST /ai/documents/read/pdf`，返回 HTTP 200 和两份 Document，每份正文 210 字符。`metadata.page_number` 依次为 `1`、`2`，两份的 `file_name` 和 `source` 均为 `pdf示例.pdf`。

### 8.20 按 metadata.source 过滤向量检索

先将笔记来源写入片段的 `metadata.source`，检索时再用 `FilterExpressionBuilder.eq("source", 来源)` 限定候选范围。Top K 和相似度仍然负责这批候选中的排序与返回上限。这个练习对应未来网站 Agent 的指定笔记或栏目检索。 [Spring AI 元数据过滤](https://docs.spring.io/spring-ai/reference/api/vectordbs.html)

在 `DocumentController` 新增下面的完整方法，导入 `org.springframework.ai.vectorstore.filter.Filter` 、`org.springframework.ai.vectorstore.filter.FilterExpressionBuilder` 和 `java.util.ArrayList`。复用 `SearchInput`、`buildSearchRequest()`、`SearchResult` 和 `SearchHit`。

```java
public record SourceSearchInput(String query, Integer topK, Double threshold, String source) {
}

@PostMapping("/ai/documents/search/by-source")
public SearchResult searchBySource(@RequestBody SourceSearchInput input) {
    if (input.source() == null || input.source().isBlank() || input.source().length() > 2000) {
        throw new ResponseStatusException(
                HttpStatus.BAD_REQUEST, "来源不能为空且不能超过 2000 字符");
    }

    SearchRequest baseRequest = buildSearchRequest(
            new SearchInput(input.query(), input.topK(), input.threshold()));

    Filter.Expression filter = new FilterExpressionBuilder()
            .eq("source", input.source().strip())
            .build();

    SearchRequest filteredRequest = SearchRequest.from(baseRequest)
            .filterExpression(filter)
            .build();

    List<SearchHit> matches = new ArrayList<>();
    for (Document document : vectorStore.similaritySearch(filteredRequest)) {
        matches.add(new SearchHit(
                document.getId(), document.getText(), document.getScore(), document.getMetadata()));
    }

    return new SearchResult(
            filteredRequest.getQuery(),
            filteredRequest.getTopK(),
            filteredRequest.getSimilarityThreshold(),
            matches);
}
```

**前端对照** 在 `/demo/document-split` 先切到「检索与问答」，再选「来源过滤对照」。基线「全库检索」请求 `POST /ai/documents/search`，对照「按来源检索」请求 `POST /ai/documents/search/by-source`，多传一个 `source`。两边都返回 `query`、`topK`、`threshold`、`matches`，并排展示片段来源与相似度。

1. 在同一页的「文本切片」页签点「填入示例长文」，设置「来源标签」，再点「开始切片」和「将上述片段向量化入库」。用 `员工手册-A.md` 和 `员工手册-B.md` 各做一遍。通过页签切回「文本切片」，也可直接打开 `/demo/document-split#document-split-input`。切换页签时保留本页的输入和结果。切换来源后重新切片，再入库。
2. 使用同一个账号问题，设 Top K 为 `6`、门槛为 `0`，先做全库检索，再指定 `员工手册-A.md`。查看过滤后的 `matches` 是否都来自 A，再换成 B 对照。
3. 填一个库中没有的来源，检查响应是否正常返回空数组。
4. 进阶对照可把 Top K 调为 `1`，先看全库第一条来自哪份文件，再指定另一份已入库的文件。只要另一份有片段达到门槛，就能返回该来源自己的第一名。

**本地离线对照** 后端编译通过。使用固定向量、两条带来源的文档和内存 SimpleVectorStore 直接调用 Controller。Top K 为 `1` 时，全库返回 `A.md`，指定 `B.md` 后返回 `B.md`，不存在的来源返回 0 条。真实前端可按上述 A/B 步骤复现。

下一步继续 8.21 的 PDF 逐页切片。

### 8.21 PDF 上传后逐页切片

完成 8.20 来源过滤离线对照后，继续文件处理流程。TXT 的上传和长文分批切片已验证。PDF 的两页读取已验证，本节把读出的每份 PDF 页交给 TokenTextSplitter，让每条片段都能追溯到源文件和原页。Markdown 之后可沿用同样思路，将标题和来源随片段保留。来源过滤保留在 8.20 作为检索补充。

在 `DocumentReadController` 新增下面的完整方法，复用 `PdfPart`，补上 `org.springframework.ai.transformer.splitter.TokenTextSplitter` 和 `org.springframework.web.bind.annotation.RequestBody`。重建每页的 `Document` 时带上原页元数据，切片器会把元数据复制给得到的片段。 [Spring AI TokenTextSplitter](https://docs.spring.io/spring-ai/reference/api/etl-pipeline.html#_tokentextsplitter)

```java
public record PdfSplitRequest(List<PdfPart> pages, Integer chunkSize) {
}

@PostMapping("/ai/documents/split/pdf-pages")
public List<PdfPart> splitPdfPages(@RequestBody PdfSplitRequest request) {
    List<PdfPart> pages = request.pages();
    if (pages == null || pages.isEmpty()) {
        throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "PDF 页列表不能为空");
    }

    int chunkSize = request.chunkSize() == null ? 100 : request.chunkSize();
    if (chunkSize < 50 || chunkSize > 800) {
        throw new ResponseStatusException(
                HttpStatus.BAD_REQUEST, "切片大小应在 50 到 800 Token 之间");
    }

    TokenTextSplitter splitter = TokenTextSplitter.builder()
            .withChunkSize(chunkSize)
            .withMinChunkSizeChars(20)
            .withMinChunkLengthToEmbed(0)
            .withPunctuationMarks(List.of('。', '？', '！', '；', '\n'))
            .withKeepSeparator(true)
            .build();

    List<PdfPart> chunks = new ArrayList<>();
    for (PdfPart page : pages) {
        if (page == null || page.text() == null || page.metadata() == null) {
            throw new ResponseStatusException(
                    HttpStatus.BAD_REQUEST, "每页需要有正文和元数据");
        }
        if (page.text().isBlank()) {
            continue;
        }

        Document pageDocument = new Document(page.text(), page.metadata());
        for (Document chunk : splitter.apply(List.of(pageDocument))) {
            chunks.add(new PdfPart(chunk.getId(), chunk.getText(), chunk.getMetadata()));
        }
    }
    return chunks;
}
```

**前端验证** 打开 `/demo/pdf-read`，上传项目中的 `docs/pdf示例.pdf`，先确认读出第 1、2 页。然后在「按原页切片」区把每片目标 Token 数设为 `50`，点「切片各页」。页面将已读出的 `{pages, chunkSize}` 发送到 `POST /ai/documents/split/pdf-pages`，响应为 `{id, text, metadata}[]`。翻看每条片段，核对 `metadata.page_number` 能对应上传后读到的原页，`metadata.source` 保持为 `pdf示例.pdf`。后续再接入库验证。

**代码离线验证** 用项目自带的 `pdf示例.pdf` 读取两页并执行上面的切片方法。每片目标设为 `50` Token，得到两条片段，页码为 `1`、`2`，来源均保留为 `pdf示例.pdf`。该结果来自离线调用方法，页面联调仍等接口接入。

**本地接口联调** 使用项目中的 `docs/pdf示例.pdf` 请求读取与逐页切片，两接口均返回 HTTP 200。每页原文的字符数包含 PDF 提取器返回的空白。比较去除首尾空白后的正文，确认两条片段保留了原页文本，`metadata.page_number` 分别为 `1`、`2`，`metadata.source` 均为 `pdf示例.pdf`。

### 8.22 PDF 片段入库与回查原页

PDF 页面把切片结果包装成 `{chunks: [...]}`，提交给 TXT 入库也在用的 `POST /ai/documents/index`。每个片段包含 `id`、`text` 和 `metadata`。这个接口重建 `Document` 后调用 `vectorStore.add()`，将正文向量化，连同原片段 ID、来源和页码保存到 `SimpleVectorStore`。

1. 在 `/demo/pdf-read` 上传 `docs/pdf示例.pdf`，把每片目标 Token 数设为 `50`，点「切片各页」。确认片段的 `page_number` 和 `source`。
2. 点击「将 PDF 片段向量化入库」。当前样例预期写入 2 条。重新上传或重新切片会生成另一批片段，验证时只提交本次批次即可。
3. 点击「去文档页验证来源检索」，直接打开同一路由下的「检索与问答」页签。在「来源过滤对照」里将指定来源填为 `pdf示例.pdf`，用 PDF 中出现的文字作查询，设 Top K 为 `2`、门槛为 `0`。看 `metadata.source` 与 `metadata.page_number` 能否定位回原 PDF。重启后端后，内存向量库需要重新入库。

**离线验证** 使用真实示例 PDF 和项目当前的读取、切片、入库、来源检索代码，替换为固定 Embedding 向量和独立内存库。结果为 `indexedCount = 2`，指定 `pdf示例.pdf` 检索命中两条，页码为 `1`、`2`，确认入库及检索返回保留了元数据。前端构建通过。


**前端实测** 已确认 `pdf示例.pdf` 成功向量化入库 2 条。按 `pdf示例.pdf` 指定来源检索时查回第 1、2 页，两条结果的 `metadata.source` 和 `metadata.page_number` 均与原 PDF 对应。本节 PDF 入库与回查通过。

### 8.23 员工手册切片实测

用项目预置的同一份员工手册调用现有 `POST /ai/documents/split`，两次使用相同正文和来源。以下是只做切片的本地实测。

| 每片目标 | 片段数 | 账号问题相关片段 |
|---|---:|---|
| 50 Token | 24 | 第 2 条是登录页找回密码和邮箱验证码，第 3 条是邮箱不可用时联系信息技术部门 |
| 200 Token | 5 | 第一条同时包含上述两种情况，还包含一些账号权限说明 |

两组片段均保留 `metadata.source`。

### 8.24 PGvector 向量库持久化（已验证）

当前 `SimpleVectorStore` 在进程内保存片段。本节在 PostgreSQL 中保存原文、来源和向量，重启 Spring Boot 后按相同来源检索，核对是否返回同一个文档 ID。`DocumentController` 已经通过 `VectorStore` 接口调用 `add()` 和 `similaritySearch()`。切换实现时继续使用原入库和检索接口。

#### 第一步 准备练习数据库

已有支持 pgvector 扩展的 PostgreSQL 时，可以直接用其中单独的练习库。在练习库执行 `SELECT name, default_version FROM pg_available_extensions WHERE name = 'vector';`，返回一行表示服务端提供该扩展。使用 Docker 时，在 PowerShell 7 中运行以下命令，主机端口为 `15432`，PostgreSQL 17 的数据保存在命名卷中。

```powershell
$env:PGVECTOR_PASSWORD = Read-Host '请输入本地练习数据库密码' -MaskInput
$pgvectorArgs = @(
    'run', '-d', '--name', 'xiaofei-pgvector',
    '-p', '127.0.0.1:15432:5432',
    '-e', 'POSTGRES_DB=xiaofei_rag',
    '-e', 'POSTGRES_USER=xiaofei',
    '-e', "POSTGRES_PASSWORD=$env:PGVECTOR_PASSWORD",
    '-v', 'xiaofei-pgvector-data:/var/lib/postgresql/data',
    'pgvector/pgvector:pg17'
)
docker @pgvectorArgs
docker exec xiaofei-pgvector pg_isready -U xiaofei -d xiaofei_rag
docker exec xiaofei-pgvector psql -U xiaofei -d xiaofei_rag -c "SELECT name, default_version FROM pg_available_extensions WHERE name = 'vector';"
```

`pg_isready` 预期显示 `accepting connections`。容器首次启动完成后再运行检查命令。重复启动已有容器用 `docker start xiaofei-pgvector`。安装方式和数据目录见 [pgvector 官方说明](https://github.com/pgvector/pgvector#docker)与 [PostgreSQL Docker 镜像文档](https://hub.docker.com/_/postgres)。

#### 第二步 通过 Profile 选择向量库

在 `pom.xml` 的 `<dependencies>` 中加入以下依赖，版本由现有 Spring Boot parent 和 Spring AI BOM 管理。PGvector starter 注册向量库，JDBC starter 提供连接池及 `JdbcTemplate`，PostgreSQL 驱动负责连接数据库。

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-vector-store-pgvector</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-jdbc</artifactId>
</dependency>
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <scope>runtime</scope>
</dependency>
```

在 `VectorStoreConfig` 中导入 `org.springframework.context.annotation.Profile`，在类上添加 `@Profile("!pgvector")`。未启用 `pgvector` 时，这个类继续提供内存库。启用 `pgvector` 时，由 starter 提供 `PgVectorStore`。在原 `application.properties` 末尾另起一个配置段，内存模式下关闭两个数据库自动配置。

```properties
#---
spring.config.activate.on-profile=!pgvector
spring.autoconfigure.exclude=org.springframework.boot.jdbc.autoconfigure.DataSourceAutoConfiguration,org.springframework.ai.vectorstore.pgvector.autoconfigure.PgVectorStoreAutoConfiguration
```

在 `src/main/resources/application-pgvector.properties` 新建以下配置。已有 PostgreSQL 时，把地址、端口、库名和账号换成自己的练习库信息。

```properties
spring.datasource.url=jdbc:postgresql://127.0.0.1:15432/xiaofei_rag
spring.datasource.username=xiaofei
spring.datasource.password=${PGVECTOR_PASSWORD}
spring.ai.vectorstore.pgvector.initialize-schema=true
spring.ai.vectorstore.pgvector.dimensions=${spring.ai.openai.embedding.dimensions}
spring.ai.vectorstore.pgvector.index-type=NONE
spring.ai.vectorstore.pgvector.distance-type=COSINE_DISTANCE
```

在 IDEA 运行配置的程序参数中填 `--spring.profiles.active=pgvector`，环境变量填练习库的 `PGVECTOR_PASSWORD`，保留原有模型环境变量。检查启动日志中的活动 Profile，以及数据库是否出现 `public.vector_store` 表。当前 Embedding 的输出是 1024 维，表的向量列沿用这个维度。`initialize-schema=true` 让 Spring AI 创建扩展和表，账号需要相应权限。练习数据量小，`NONE` 会执行精确检索。参考 [Spring AI PGvector 文档](https://docs.spring.io/spring-ai/reference/2.0/api/vectordbs/pgvector.html)、[2.0.3 自动配置源码](https://github.com/spring-projects/spring-ai/blob/v2.0.3/auto-configurations/vector-stores/spring-ai-autoconfigure-vector-store-pgvector/src/main/java/org/springframework/ai/vectorstore/pgvector/autoconfigure/PgVectorStoreAutoConfiguration.java)与 [Spring Boot 多文档配置](https://docs.spring.io/spring-boot/4.0/reference/features/external-config.html#features.external-config.files.multi-document)。

#### 第三步 用现有前端验证重启后可检索

1. 准备一段短文「知识库维护窗口为每周三晚上八点。维护期间可查看已打开的笔记，维护结束后可继续提交更新。」在 `/demo/document-split#document-split-input` 的「文本切片」中粘贴正文，来源设为 `pgvector-验证.md`，每片目标填 `100`。点「开始切片」，再点「将上述片段向量化入库」。
2. 入库成功后点「去文档页检索」，选择「来源过滤对照」。问题填「知识库什么时候维护？」、指定来源填 `pgvector-验证.md`、Top K 设 `1`、相似度门槛设 `0`，点击「按来源检索」。记录结果的文档 ID、原文和来源。
3. 保持 PostgreSQL 运行，只重启 Spring Boot，仍启用 `pgvector` Profile。直接回到检索页，用相同参数再查一次。重启前后的文档 ID、原文和来源都一致，才算验证通过。本次对照只入库一次。两次查询仍会调用 Embedding 生成问题向量。
4. 可以在练习数据库执行下面的 SQL，核对向量记录和维度。

```sql
SELECT id, metadata->>'source' AS source, vector_dims(embedding) AS dimensions
FROM public.vector_store
WHERE metadata->>'source' = 'pgvector-验证.md';
```

已用 Maven 的 `run-pgvector` Profile 验证 JDBC 连接。日志中 `HikariPool-1 - Start completed` 表示连接池已建立。`Using the vector table name` 显示配置使用的表名。此前一次 Maven 启动在成功连接数据库后因 `8080` 端口被占用而退出。随后从 IDEA 的应用程序配置将 `--spring.profiles.active=pgvector` 填入「程序实参」，通过 Debug 启动成功，并在练习库查到了 `public.vector_store`。接下来通过前端验证重启后还能检索。

前端入库返回 HTTP 500。后端堆栈显示 `PgVectorStore.doAdd` 调用百炼 Embedding 时，单次请求的文本条数超限。PGvector 在取得向量后才写表，这次请求在入库前中断。当前 `text-embedding-v4` 的公开文档每次最多 10 条，练习先保留 `TokenCountBatchingStrategy` 的 Token 限制，再将每组拆为最多 10 条文档。把策略作为新配置类中的 `BatchingStrategy` Bean，仅在 `pgvector` Profile 加载。`max-document-batch-size` 用于 JDBC 写入批次。**前端实测** 启用自定义分批策略后，原先批次超限的入库流程已验证成功。仅重启 Spring Boot，按相同来源再次检索，查回同一个文档 ID，持久化验证通过。

### 8.25 RAG 回答验收（已验证）

用同一个手写 RAG 接口验证三种资料覆盖情况。前端入口为 [文档页的「检索与问答」](http://localhost:5173/demo/document-split#document-search)。选择「手写 RAG 对照」，三个问题都使用左侧「检索并回答」，请求 `POST /ai/documents/answer`。该接口会把命中片段编号，页面中的「资料 [1]」对应回答中的 `[1]`。检索结果为空时，后端直接返回「资料不足，无法根据现有资料回答。」，这次只调用 Embedding 完成检索。

1. 在「文本切片」粘贴「青岚知识库每周三晚上八点维护。维护期间可查看已打开的笔记。维护结束后可继续提交更新。」来源填 `rag验收-维护公告.md`，每片目标填 `100`，切片后入库一次。
2. 回到「检索与问答」，先用 Top K `3` 和相似度门槛 `0.50` 跑以下三题。若第一题未找回维护公告，先核对入库结果，再把门槛降至 `0` 重跑。记录每次真实使用的参数。

| 类型 | 问题 | 验收现象 |
|---|---|---|
| 资料充分 | 青岚知识库每周什么时候维护？ | 回答周三晚上八点，引用的片段包含这个时间 |
| 资料不全 | 青岚知识库每周什么时候维护，每次维护多久？ | 回答已知维护时间，明确资料缺少维护时长，引用时间所在的片段 |
| 库外问题 | 青岚知识库的退款流程是什么？ | 对照实际命中，资料缺少退款流程时应说明不足，避免编出步骤 |

每题记录命中片段数、支持结论的来源、引用编号和实际回答。库外问题可能返回空列表，也可能命中提到同一知识库的维护公告。前者走后端固定回复，后者需要从原文确认是否真的有退款步骤。已有的问答接口会检索整个向量库，以页面返回的原文为判断依据。已在手写 RAG 页面验证三题。资料充分时，维护时间和引用正确。资料不全和库外题的回答在信息不足时没有补造细节。

### 8.26 MultiQueryExpander 查询扩展（已验证）

查询改写把原问题改成一条检索查询。查询扩展让一个问题产生多条查询，分别返回候选片段。启用 `includeOriginal(true)` 后，参与检索的还包括原问题。`RetrievalAugmentationAdvisor` 负责逐条检索，合并候选，再根据原问题和合并后的资料生成回答。默认合并器会去重，合并顺序没有全局相似度排名的含义。 [Spring AI RAG 文档](https://docs.spring.io/spring-ai/reference/2.0/api/retrieval-augmented-generation.html#_query_expansion) · [Advisor 2.0.3 源码](https://raw.githubusercontent.com/spring-projects/spring-ai/v2.0.3/spring-ai-rag/src/main/java/org/springframework/ai/rag/advisor/RetrievalAugmentationAdvisor.java)

#### 在 DocumentController 添加完整方法

额外导入以下两个类，其他类型沿用现有 Controller。

```java
import org.springframework.ai.rag.preretrieval.query.expansion.MultiQueryExpander;
import org.springframework.ai.rag.preretrieval.query.expansion.QueryExpander;
```

```java
@PostMapping("/ai/documents/answer/retrieval-augmentation/expand")
public ExpandAnswerResult answerWithQueryExpansion(@RequestBody SearchInput input) {
    SearchRequest searchRequest = buildSearchRequest(input);

    MultiQueryExpander multiQueryExpander = MultiQueryExpander.builder()
            .chatClientBuilder(chatClient.mutate())
            .numberOfQueries(2)
            .includeOriginal(true)
            .build();

    // 记录本次真正交给 Advisor 检索的文本，供前端观察。
    List<String> expandedQueries = new ArrayList<>();
    QueryExpander recordingExpander = new QueryExpander() {
        @Override
        public List<Query> expand(Query query) {
            List<Query> queriesToSearch = new ArrayList<>();
            for (Query candidate : multiQueryExpander.expand(query)) {
                String queryText = candidate.text();
                if (!queryText.isBlank() && !expandedQueries.contains(queryText)) {
                    expandedQueries.add(queryText);
                    queriesToSearch.add(candidate);
                }
            }
            return queriesToSearch;
        }
    };

    // 同一套参数会用在每条查询上。
    VectorStoreDocumentRetriever documentRetriever = VectorStoreDocumentRetriever.builder()
            .vectorStore(vectorStore)
            .topK(searchRequest.getTopK())
            .similarityThreshold(searchRequest.getSimilarityThreshold())
            .build();

    RetrievalAugmentationAdvisor advisor = RetrievalAugmentationAdvisor.builder()
            .queryExpander(recordingExpander)
            .documentRetriever(documentRetriever)
            .taskExecutor(new SyncTaskExecutor())
            .build();

    ChatResponse chatResponse = chatClient.prompt()
            .user(searchRequest.getQuery())
            .advisors(advisor)
            .call()
            .chatResponse();

    if (chatResponse == null || chatResponse.getResult() == null) {
        throw new ResponseStatusException(HttpStatus.BAD_GATEWAY, "模型未返回回答");
    }
    String answer = chatResponse.getResult().getOutput().getText();
    if (answer == null || answer.isBlank()) {
        throw new ResponseStatusException(HttpStatus.BAD_GATEWAY, "模型返回了空回答");
    }

    List<Document> documents = chatResponse.getMetadata()
            .get(RetrievalAugmentationAdvisor.DOCUMENT_CONTEXT);
    List<SearchHit> matches = new ArrayList<>();
    if (documents != null) {
        for (Document document : documents) {
            matches.add(new SearchHit(document.getId(), document.getText(),
                    document.getScore(), document.getMetadata()));
        }
    }

    return new ExpandAnswerResult(searchRequest.getQuery(), searchRequest.getTopK(),
            searchRequest.getSimilarityThreshold(), matches, answer,
            List.copyOf(expandedQueries));
}

public record ExpandAnswerResult(
        String query, int topK, double threshold,
        List<SearchHit> matches, String answer, List<String> expandedQueries
) {
}
```

`QueryExpander` 的匿名类只调用一次真正的扩展器，并把文本保存在本次请求自己的列表里。传给 Advisor 的查询列表保留原有 `Query` 对象，前端的 `expandedQueries` 只显示文本。`Top K` 对每条查询生效。比如有 3 条实际查询、Top K 为 1，每条最多命中 1 个片段，去重后合并结果最多 3 条。

#### 用现有文档页做对照

1. 确认向量库里有员工手册的账号和报销片段。打开 [文档页的「检索与问答」](http://localhost:5173/demo/document-split#document-search)，选择「查询扩展对照」。
2. 输入「工作邮箱不能用了，应该找谁恢复账号？出差回来报销要附哪些材料？」。设 Top K 为 `1`、相似度门槛为 `0`。先点「原问题直接问答」，再点「多条查询检索后问答」。
3. 对照「本次用于检索的查询」和两边的回答、命中文档 ID。检查是否覆盖了账号恢复和报销材料，核对多出来的片段能否提供新的证据。同一片段被多条查询命中时，合并后只出现一次。

**首轮前端实测** Top K 为 `3`，门槛为 `0`，耗时 `8644 ms`。实际查询包含原组合问题，以及「工作邮箱账号无法使用 应该联系哪个部门恢复」「出差报销需要提供哪些凭证和材料」两条中文查询。合并结果共 5 条，相似度约为 0.286 至 0.442。4 条来自 `文档示例.txt`，内容为 C 语言通讯录或文件读写。另一条虽标为 `员工手册示例.md`，正文是青岚知识库维护公告。5 条结果都缺少业务答案，模型回答「我不知道」。此次已验证查询扩展链路跑通，随后补齐员工手册资料复测。

**复测步骤** 在「文本切片」点击「填入示例长文」，再把来源改为 `查询扩展-员工手册.md`，每片目标设为 `100`，切片并入库。先通过「来源过滤对照」按该来源分别检索账号恢复与报销，核对片段包含「信息技术部门」和「发票、行程记录、必要的付款凭证」。确认两类正文能查到后，再回「查询扩展对照」，用同一个组合问题和相同参数跑基线与扩展。

**复测结果** 重新入库员工手册后，成功检索到账号恢复和报销材料两类资料。查询扩展后的回答覆盖了两部分，查询扩展验证通过。

**换电脑后从这里继续**

1. 先同步项目和学习笔记的本地改动。新电脑用 JDK 21，后端 IDEA 程序实参填 `--spring.profiles.active=pgvector`，环境变量填 `PGVECTOR_PASSWORD`、`DEEPSEEK_API_KEY`、`DASHSCOPE_API_KEY`。数据库连接继续指向可访问的练习库。
2. 在 `frontend` 目录安装依赖并运行 `npm run dev`。继续使用原练习库且员工手册已入库时，可以直接打开「查询扩展对照」。换到新库时，先入库带账号恢复和报销材料的员工手册。
3. 按本节的组合问题、Top K `1`、门槛 `0` 各跑一次基线与扩展。记录实际查询、双方命中文档 ID、回答覆盖的内容，再学习怎样给合并后的片段排序。

### 8.27 查询扩展后的 RRF 重排序（已验证）

查询扩展已经能找齐账号恢复和报销资料。这节用倒数排名融合（Reciprocal Rank Fusion，RRF）对同一批候选排序。每条查询中的第 `rank` 名为该文档贡献 `1 / (60 + rank)`，名次从 1 开始。同一个文档 ID 被多条查询命中时，把各次贡献相加。`60` 是本练习用的排名常数，沿用 RRF 论文的取值。这个分数来自名次；原始的向量相似度仍可通过元数据里的 `distance` 查看其距离来源。RRF 只改变已有候选的顺序。 [RRF 论文](https://cormack.uwaterloo.ca/cormack/cormacksigir09-rrf.pdf) · [Spring AI DocumentJoiner](https://docs.spring.io/spring-ai/docs/current/api/org/springframework/ai/rag/retrieval/join/DocumentJoiner.html)

`DocumentJoiner.join()` 收到 `Map<Query, List<List<Document>>>`。键是实际检索的查询。值是该查询的各份排名列表。本项目每条查询接一个检索器，因此值里有一份排名列表。默认合并器 `ConcatenationDocumentJoiner` 按 ID 去重，并按保留的相似度分数排序。用它保存本次基线，再对同一批片段做 RRF，可以避免两次模型改写产生不同候选。 [默认合并器](https://docs.spring.io/spring-ai/docs/2.0.x/api/org/springframework/ai/rag/retrieval/join/ConcatenationDocumentJoiner.html) · [Advisor 2.0.3 源码](https://raw.githubusercontent.com/spring-projects/spring-ai/v2.0.3/spring-ai-rag/src/main/java/org/springframework/ai/rag/advisor/RetrievalAugmentationAdvisor.java)

#### 后端完整方法与合并器

在 `DocumentController` 中补充下面四个导入。保留现有 `ExpandAnswerResult`，用下面完整代码替换 `answerWithQueryExpansion()` 方法，加入重排序入口、共享方法和合并器。旧的查询扩展入口继续走默认合并器。重排序入口调用同一套检索流程，并把默认顺序和融合分数返回前端。

```java
import org.springframework.ai.rag.retrieval.join.ConcatenationDocumentJoiner;
import org.springframework.ai.rag.retrieval.join.DocumentJoiner;
import java.util.Comparator;
import java.util.HashMap;
```

```java
@PostMapping("/ai/documents/answer/retrieval-augmentation/expand")
public ExpandAnswerResult answerWithQueryExpansion(@RequestBody SearchInput input) {
    return runQueryExpansion(input, new ConcatenationDocumentJoiner());
}

@PostMapping("/ai/documents/answer/retrieval-augmentation/expand/rerank")
public RerankAnswerResult answerWithQueryRerank(@RequestBody SearchInput input) {
    // 每个请求创建自己的合并器，避免把顺序和分数混到别的请求中。
    RrfDocumentJoiner joiner = new RrfDocumentJoiner();
    ExpandAnswerResult result = runQueryExpansion(input, joiner);

    List<SearchHit> rankedMatches = new ArrayList<>();
    for (SearchHit hit : result.matches()) {
        // 这个接口的 score 放 RRF 分数，页面会用 RRF 标签显示。
        rankedMatches.add(new SearchHit(hit.id(), hit.text(),
                joiner.scores.get(hit.id()), hit.metadata()));
    }

    return new RerankAnswerResult(result.query(), result.topK(), result.threshold(),
            rankedMatches, result.answer(), result.expandedQueries(), joiner.beforeRerankIds);
}

public record RerankAnswerResult(
        String query, int topK, double threshold,
        List<SearchHit> matches, String answer,
        List<String> expandedQueries, List<String> beforeRerankIds
) {
}

private ExpandAnswerResult runQueryExpansion(SearchInput input, DocumentJoiner joiner) {
    // 复用已有校验，沿用原问题、Top K 和相似度门槛。
    SearchRequest searchRequest = buildSearchRequest(input);

    // 让模型生成两个查询变体，同时保留原问题参与检索。
    MultiQueryExpander multiQueryExpander = MultiQueryExpander.builder()
            .chatClientBuilder(chatClient.mutate())
            .numberOfQueries(2)
            .includeOriginal(true)
            .build();

    // 这个列表属于当前请求，保存实际参与检索的查询文本。
    List<String> expandedQueries = new ArrayList<>();

    // 匿名类实现 QueryExpander 接口。Advisor 会调用下面的 expand 方法。
    QueryExpander recordingExpander = new QueryExpander() {
        @Override
        public List<Query> expand(Query originalQuery) {
            List<Query> candidates = multiQueryExpander.expand(originalQuery);
            List<Query> queriesToSearch = new ArrayList<>();

            for (Query candidate : candidates) {
                String queryText = candidate.text();

                // 跳过空查询和重复文本，只记录会交给 Advisor 的查询。
                if (!queryText.isBlank() && !expandedQueries.contains(queryText)) {
                    expandedQueries.add(queryText);
                    queriesToSearch.add(candidate);
                }
            }

            // Advisor 接收 Query 对象，前端通过 expandedQueries 查看文本。
            return queriesToSearch;
        }
    };

    // 同一套 Top K 和相似度门槛会应用到每条查询。
    VectorStoreDocumentRetriever documentRetriever = VectorStoreDocumentRetriever.builder()
            .vectorStore(vectorStore)
            .topK(searchRequest.getTopK())
            .similarityThreshold(searchRequest.getSimilarityThreshold())
            .build();

    // Advisor 负责扩展、逐条检索、合并去重，并用资料增强原问题。
    // 通过参数指定合并器。两个入口共用这一套查询扩展和检索逻辑。
    RetrievalAugmentationAdvisor advisor = RetrievalAugmentationAdvisor.builder()
            .queryExpander(recordingExpander)
            .documentRetriever(documentRetriever)
            .documentJoiner(joiner)
            .taskExecutor(new SyncTaskExecutor())
            .build();

    // 用原问题发起问答，并保留完整响应，方便读取命中文档。
    ChatResponse chatResponse = chatClient.prompt()
            .user(searchRequest.getQuery())
            .advisors(advisor)
            .call()
            .chatResponse();

    if (chatResponse == null || chatResponse.getResult() == null) {
        throw new ResponseStatusException(
                HttpStatus.BAD_GATEWAY, "模型未返回回答");
    }

    String answer = chatResponse.getResult().getOutput().getText();
    if (answer == null || answer.isBlank()) {
        throw new ResponseStatusException(
                HttpStatus.BAD_GATEWAY, "模型返回了空回答");
    }

    // 从 Advisor 的响应元数据读取合并后的文档，转换成前端已有的片段格式。
    List<Document> documents = chatResponse.getMetadata()
            .get(RetrievalAugmentationAdvisor.DOCUMENT_CONTEXT);

    List<SearchHit> matches = new ArrayList<>();
    if (documents != null) {
        for (Document document : documents) {
            matches.add(new SearchHit(
                    document.getId(),
                    document.getText(),
                    document.getScore(),
                    document.getMetadata()));
        }
    }

    // query 对应用户的原问题，expandedQueries 对应实际发起检索的查询。
    return new ExpandAnswerResult(
            searchRequest.getQuery(),
            searchRequest.getTopK(),
            searchRequest.getSimilarityThreshold(),
            matches,
            answer,
            List.copyOf(expandedQueries));
}

private static final class RrfDocumentJoiner implements DocumentJoiner {

    private static final int RANK_CONSTANT = 60;

    private final Map<String, Double> scores = new HashMap<>();
    private List<String> beforeRerankIds = List.of();

    @Override
    public List<Document> join(Map<Query, List<List<Document>>> documentsForQuery) {
        // 用框架默认合并器拿到基线顺序，后续只在这批片段内排序。
        List<Document> baseline = new ConcatenationDocumentJoiner().join(documentsForQuery);
        List<String> baselineIds = new ArrayList<>();
        for (Document document : baseline) {
            baselineIds.add(document.getId());
        }
        beforeRerankIds = List.copyOf(baselineIds);

        // 每条查询都有自己的命中列表。每张列表的名次都从 1 开始。
        scores.clear();
        for (List<List<Document>> rankedLists : documentsForQuery.values()) {
            for (List<Document> rankedList : rankedLists) {
                for (int index = 0; index < rankedList.size(); index++) {
                    String id = rankedList.get(index).getId();
                    int rank = index + 1;
                    double contribution = 1.0 / (RANK_CONSTANT + rank);
                    scores.put(id, scores.getOrDefault(id, 0.0) + contribution);
                }
            }
        }

        List<Document> ranked = new ArrayList<>(baseline);
        ranked.sort(new Comparator<Document>() {
            @Override
            public int compare(Document first, Document second) {
                // 分数从高到低排列。相同分数保留基线中的先后顺序。
                return Double.compare(scores.get(second.getId()), scores.get(first.getId()));
            }
        });
        return ranked;
    }
}
```

#### 前端验证

在[文档页](http://localhost:5173/demo/document-split#document-search)打开「检索与问答 → 片段重排序」。继续使用已入库的员工手册，问题填「工作邮箱不能用了，应该找谁恢复账号？出差回来报销要附哪些材料？」。先设 Top K 为 `3`，门槛为 `0`，点「检索并对照排序」。页面的默认合并顺序和 RRF 顺序来自同一次检索，两个列表应包含同样的文档 ID。

比较前两位是否同时保留账号恢复与报销的证据，记录哪些片段移动了位置。排名可能相同。多条查询反复命中某个主题时，RRF 也可能把该主题的片段推到前面，使另一主题往后排。本节保留全部候选，并观察用于生成回答的文档排列。接口 `POST /ai/documents/answer/retrieval-augmentation/expand/rerank` 已接入。

**前端实测** 在同一次请求中，「默认合并顺序」和「RRF 排序」两列的文档 ID 集合一致。RRF 分数和排序结果均正常显示，验证通过。

## 九、学习与验证记录

> 更新日期：2026-12-17。已通过前端验证手写 RAG 问答，检索与问答结果见 8.11 和 8.12。

| 内容 | 进度 |
|---|---|
| ChatClient、Prompt、结构化输出、参数和重试 | 前期已学习，见第一至四章 |
| Advisor 调用链、日志和计时 | 已学习，已有同步与流式示例 |
| ChatMemory、会话隔离与窗口 | 已学习，已有内存版实现 |
| ToolContext、注册方式、returnDirect、异常处理 | 已学习并完成相关实验 |
| 可选参数、Java 默认值、工具输入 Schema | 已验证 |
| 多工具注册与选择 | 已验证时间、乘法及组合调用 |
| 百炼 Embedding 接入 | 已配置并用于入库，向量化接口已有实现 |
| 余弦相似度 | 原理与手写计算已学习，接口及前端已有实现 |
| Document、切片参数、Stream 映射 | 已学习并实现 |
| SimpleVectorStore 文档入库 | 已确认完成 |
| similaritySearch、Top K 与门槛 | 已记录首次检索的三个命中片段与分数 |
| 检索原文交给 DeepSeek 回答 | 手写 RAG 问答已通过员工手册样例验证，回答中的引用与原文一致 |
| QuestionAnswerAdvisor | 已通过前端对照验证，见 8.13 |
| RetrievalAugmentationAdvisor | 已通过前端验证 0.55 与 0.50 两组门槛，见 8.14 |
| 查询改写 | 已验证默认改写的检索结果，以及自定义提示词保留原问题语言和关键条件，见 8.15 |
| 检索后处理 | 已验证候选 3 条、后处理保留前 2 条，见 8.16 |
| TXT 文件读取 | 已完成前端验证，2 MB 文件及超限边界通过本地接口验证，见 8.17 |
| 长文分批切片 | 一键切片已完成前端验证。顺序、失败续切和取消已通过模拟请求测试，见 8.17 |
| Markdown 文档读取 | 后端已实现并编译通过，本地接口已验证标题分组、分隔线和来源元数据，见 8.18 |
| PDF 按页读取 | 已编译并通过本地接口实测，核对了 2 份正文、页码和来源，见 8.19 |
| 元数据过滤 | 编译与固定向量离线对照通过；前端可复现 A/B 实验，见 8.20 |
| PDF 逐页切片 | 本地接口联调通过，正文、来源与原页码已核对，见 8.21 |
| PDF 入库与检索回查 | 前端已验收，入库 2 条，指定来源查回第 1、2 页，见 8.22 |
| 员工手册切片 | 已验证 50 与 200 Token 的切片数量、边界和来源，见 8.23 |
| PGvector 向量库持久化 | 已通过前端验证分批入库和重启后按来源查回同一文档 ID，见 8.24 |
| RAG 回答验收 | 已验证资料充分、资料不全和库外三题。维护时间与引用正确，资料不足时未编造，见 8.25 |
| 查询扩展 | 重新入库员工手册后，已验证账号恢复和报销两类资料均可检索，扩展回答覆盖两部分，见 8.26 |
| RRF 重排序 | 前端已验证排序前后文档 ID 集合一致，RRF 分数和排序结果正常显示，见 8.27 |
