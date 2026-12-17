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

待整理：当前 `DateTimeTools` 的工具描述仍限定“当前北京时间”，方法实际支持不同时区。建议改为“查询指定 IANA 时区的当前日期和时间，未指定时区时默认使用 Asia/Shanghai”，让描述、参数与实现一致；本次只更新笔记，未修改业务代码。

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

当前支持粘贴文本、切片入库、按问题检索原文和基于资料回答。来源标签由页面填写。Markdown 和 PDF 文件读取留作后续学习。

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

学习功能通过前端调试。新增或更新调试页时，同步在本笔记记录页面入口、调试步骤和当前状态。拿到实际验证结果后，补上输入、参数、关键输出与结论，并更新学习进度。Swagger 历史笔记用于查阅接口和排查依赖。

Vite 开发代理：`/chat` 和 `/ai` 均转发至 `http://localhost:8080`。前端不保存服务 API Key，不在页面加载时自动发起模型调用。

| 页面 | 前端路由 | 当前能力 |
|---|---|---|
| 文本向量化 | `/demo/embedding` | 输入文本、维度、前 8 个值、耗时、原始响应 |
| 文本相似度 | `/demo/embedding-similarity` | 两段文本比较、示例、最近 10 次结果 |
| 文档切片与入库 | `/demo/document-split` | 文档与来源输入、切片预览、向量化入库 |
| 文档页底部的检索与问答区 | 同上 | 「检索片段」展示原文、排名、分数与来源，「检索并回答」另展示 DeepSeek 回答和引用编号 |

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

前端调试从[文档页面](http://localhost:5173/demo/document-split)底部的检索区开始。

1. 如已重启后端，先重新切片并入库，恢复内存中的资料。
2. 用示例员工手册提问“我忘记登录密码了，怎么办？”，先保留 Top K 为 `3`、门槛为 `0`。
3. 记录命中片段的原文、相似度和来源，再对比提高门槛或调整 Top K 后的结果。

首次检索的问题是「我忘记登录密码了，怎么办？」。Top K 为 `3`，门槛为 `0`，三条结果来自 `员工手册示例.md`。

| 排名 | 分数 | `chunk_index` | 命中内容 |
|---|---:|---:|---|
| 1 | 0.558285 | 1 | 工作邮箱不可用时联系信息技术部门核实身份 |
| 2 | 0.531483 | 0 | 在登录页找回密码，通过邮箱验证码设置新密码 |
| 3 | 0.422263 | 3 | 临时权限与考勤 |

前两条来自同一父文档的相邻片段。常规重置步骤排在第 2 名，只取 Top 1 会漏掉这部分。按本轮分数推算，门槛 `0.50` 会保留前两条，`0.55` 会过滤掉常规步骤。

### 8.12 手写 RAG 问答与原文引用

文档页面的「检索并回答」调用 `POST /ai/documents/answer`，使用和检索接口相同的 `query`、`topK`、`threshold`。后端复用 `search(searchInput)` 的校验和检索，将命中原文按排名编号，并从 `metadata.source` 读取来源。提示词要求 DeepSeek 依据提供的资料回答，引用支持结论的片段编号。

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

下一节用相同问题对照 `QuestionAnswerAdvisor`，以本次手写检索和提示词拼接为基线。

## 九、当前学习进度与下一步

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
| QuestionAnswerAdvisor | 下一节，与手写 RAG 对照 |
| 文件读取、持久化向量存储 | 后续内容，尚未实现 |

下一步学习 **QuestionAnswerAdvisor**，使用相同问题对照第 8.12 节的回答与检索片段。
