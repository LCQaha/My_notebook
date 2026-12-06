# RAG 项目与SpringAI框架

## 项目简介

项目最初从 FirstApp 起步，先实现了同步回答、SSE 流式回答和按会话保存聊天历史。后续实现的妆研助手沿用了会话能力，并接入美妆知识库。本笔记按这个开发顺序展开。

### RAG 整体流程

RAG 是检索增强生成。上半图是资料入库：导入或更新产品资料时，把原文切成带出处的片段，并建立索引。图中的每张「证据」卡就代表一个片段。

下半图是用户提问：检索器根据问题从索引中找出相关片段，再把原问题和这些片段一起交给模型生成回答。

![RAG 整体流程。上半图从产品资料整理出证据并建立索引，下半图根据用户问题取回证据并生成回答。](img/rag-overview.png)

`EmbeddingModel` 把文档和问题变成可比较的向量，`ChatModel` 根据问题和命中正文生成回答。当前 `SessionAdvisors` 提供对话历史。接入知识库后，同一轮 prompt 可以同时包含用户之前说过的话和这次检索到的资料。 [Spring AI RAG](https://docs.spring.io/spring-ai/reference/api/retrieval-augmented-generation.html) · [Spring AI Session Memory](https://docs.spring.io/spring-ai/reference/api/session.html)

## 先跑起来

### OPEN AI模型接入

#### openai-api 配置流程

1. 网址：https://platform.openai.com/home
    - 从2026年11月起，购买$100及以上的Pro套餐可以获赠等价值API调用额度，但额度无法应用于codex
    - 【特别注意】如果非订阅用户（即在Apple Stroe、Google Play等渠道保持自动续费），开通7天后额度才会开放领取，且这个额度每月清零，也就是说非订阅用户每个周期前7天是无法领取额度的，且这个额度会打折扣，笔者非订阅情况下，延迟七天获取额度，只有$77。

2. 创建api-key

3. 在`application.yml`完成配置
    ```yml
    spring:
      application:
        name: ai-agent
      # Spring AI Starter 分别装配 ChatModel 和 EmbeddingModel。
      ai:
        openai:
          api-key: ${OPENAI_API_KEY}
          base-url: ${OPENAI_BASE_URL:https://api.openai.com/v1}
          timeout: ${AI_REQUEST_TIMEOUT:120s}
          max-retries: ${AI_MAX_RETRIES:0}
          chat:
            model: ${OPENAI_MODEL:gpt-6-luna}
            reasoning-effort: ${OPENAI_REASONING_EFFORT:none}
            max-completion-tokens: ${OPENAI_MAX_COMPLETION_TOKENS:8192}
          embedding:
            model: ${OPENAI_EMBEDDING_MODEL:text-embedding-ada-002}
            base-url: ${OPENAI_EMBEDDING_BASE_URL:${spring.ai.openai.base-url}}
            api-key: ${OPENAI_EMBEDDING_API_KEY:${spring.ai.openai.api-key}}
    
    ```
    | 参数                                        | 在当前项目里的含义                                                                                                                                              |
    | ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
    | `chat.model: gpt-6-luna`                  | 选择生成回答的模型。模型 ID 由 `base-url` 指向的服务识别。                                                                                                                  |
    | `chat.reasoning-effort: none`             | 显式关闭 GPT-6 Luna 的额外推理。改成 `low` 或 `medium` 后，产生的内部推理 token 也会占用 `8192` 的预算。 [GPT-6 Luna 模型说明](https://developers.openai.com/api/docs/models/gpt-6-luna) |
    | `timeout: 120s`                           | 调用外部模型 API 的客户端超时设置。聊天和向量请求默认共用。                                                                                                                       |
    | `max-retries: 0`                          | SDK 会发起首次请求，失败后自动重试 **0 次**。                                                                                                                           |
    | `embedding.model: text-embedding-ada-002` | 选择把文本转成向量的模型。做向量检索时，入库片段和用户问题应使用同一模型。Embedding 默认复用上层的 `base-url` 和 `api-key`，也可以单独配置。                                                                 |


4. 在项目根目录（非源码目录）创建`.env`环境配置。
    示例如下
    ```dotenv
    # 将 .env.example 复制为同目录的 .env，填写后从 IDEA、run-local.sh 或 Docker Compose 导入。
    # 每行一个 KEY='value'。API Key 只填在本机或部署环境的 .env。

    # 服务与模型请求的公共配置
    SERVER_PORT='8080'
    AI_REQUEST_TIMEOUT='120s'
    AI_MAX_RETRIES='0'

    # Chat 聊天模型
    # API 基址包含 /v1；模型 ID 以该服务实际提供的名称为准。
    OPENAI_BASE_URL='https://api.openai.com/v1'
    OPENAI_API_KEY=''
    OPENAI_MODEL='gpt-6-luna'
    OPENAI_REASONING_EFFORT='none'
    OPENAI_MAX_COMPLETION_TOKENS='8192'

    # Embedding 向量模型（默认模型 ID 沿用 Spring AI 2.0.1）
    OPENAI_EMBEDDING_MODEL='text-embedding-ada-002'
    # 默认复用上面的 OpenAI 地址和 Key。使用独立服务时，同时取消下面两行注释并填写。
    # OPENAI_EMBEDDING_BASE_URL=''
    # OPENAI_EMBEDDING_API_KEY=''
    ```

5. 配置检测脚本（by codex）

    ```java
    package com.lcq.aiagent;

    import org.junit.jupiter.api.BeforeAll;
    import org.junit.jupiter.api.DisplayName;
    import org.junit.jupiter.api.Nested;
    import org.junit.jupiter.api.Test;
    import org.junit.jupiter.params.ParameterizedTest;
    import org.junit.jupiter.params.provider.CsvSource;
    import org.springframework.boot.context.config.ConfigDataEnvironmentPostProcessor;
    import org.springframework.core.env.StandardEnvironment;

    import static org.junit.jupiter.api.Assertions.assertFalse;
    import static org.junit.jupiter.api.Assertions.assertNotNull;
    import static org.junit.jupiter.api.Assertions.assertTrue;

    /** Run explicitly with {@code -Dtest=EnvironmentImportCheck} after loading the target environment. */
    class EnvironmentImportCheck {

        private static final StandardEnvironment ENVIRONMENT = new StandardEnvironment();
        private static final boolean PRINT_SUCCESS = Boolean.parseBoolean(
                System.getProperty("envCheck.printSuccess", "false"));

        @BeforeAll
        static void loadApplicationConfiguration() {
            ConfigDataEnvironmentPostProcessor.applyTo(ENVIRONMENT);
        }

        @Nested
        @DisplayName("OpenAI configuration")
        class OpenAiConfiguration {

            @ParameterizedTest(name = "{0}")
            @CsvSource({
                    "OPENAI_API_KEY, spring.ai.openai.api-key",
                    "OPENAI_BASE_URL, spring.ai.openai.base-url",
                    "OPENAI_MODEL, spring.ai.openai.chat.model",
                    "OPENAI_REASONING_EFFORT, spring.ai.openai.chat.reasoning-effort",
                    "OPENAI_MAX_COMPLETION_TOKENS, spring.ai.openai.chat.max-completion-tokens"
            })
            void importsOpenAiVariable(String variable, String property) {
                assertImported(variable, property);
            }
        }

        @Nested
        @DisplayName("HTTP server configuration")
        class HttpServerConfiguration {

            @Test
            @DisplayName("SERVER_PORT")
            void importsServerPort() {
                assertImported("SERVER_PORT", "server.port");
            }
        }

        private static void assertImported(String variable, String property) {
            String importedValue = System.getenv(variable);
            assertNotNull(importedValue, () -> variable + " is missing from the Java process. Check the .env import.");
            assertFalse(importedValue.isBlank(), () -> variable + " is blank in the Java process.");
            assertTrue(importedValue.equals(ENVIRONMENT.getProperty(property)),
                    () -> variable + " does not match the resolved Spring property " + property + ".");
            printSuccess(variable, importedValue);
        }

        private static void printSuccess(String variable, String value) {
            if (!PRINT_SUCCESS) {
                return;
            }
            String displayValue = value;
            if ("OPENAI_API_KEY".equals(variable)) {
                displayValue = value.length() > 8 ? "****" + value.substring(value.length() - 4) : "****";
            }
            System.out.printf("[PASS] %s -> %s%n", variable, displayValue);
        }
    }
    ```

### 构建客户端

#### 构建客户端的几种方法

**Spring AI 里，`ChatModel` 负责调用模型，`ChatClient` 负责组织调用。** 在你的项目里，OpenAI Starter 根据 `application.yml` 创建 `OpenAiChatModel`。业务代码再构建 `ChatClient`，配置默认系统提示词、Advisor 等。下面用项目的 Spring AI 2.0.1 举例。 [Spring AI 2.0.1 源码](https://github.com/spring-projects/spring-ai/blob/v2.0.1/spring-ai-client-chat/src/main/java/org/springframework/ai/chat/client/ChatClient.java)

1. 注入 `ChatClient.Builder` 后构建

    这是当前项目最适合先练的一种。Spring AI 自动提供已经关联默认 `ChatModel` 的 Builder。你可以在 `BasicChatServiceimpl` 的构造器中构建一次，之后每次请求复用这个 `ChatClient`。 [Spring AI ChatClient 文档](https://docs.spring.io/spring-ai/reference/api/chatclient.html) 

    ```java
    private final ChatClient chatClient;

    public BasicChatServiceimpl(ChatClient.Builder builder) {
        this.chatClient = builder
                .defaultSystem("请用中文简洁回答。")
                .build();
    }
    ```

2. 用 `ChatClient.builder(chatModel)` 显式选择模型

    当你手上已经有一个 `ChatModel`，或者想从多个模型 Bean 中选一个，就把该对象传给静态工厂方法，再配置客户端默认值。有多个模型 Bean 时，可以在注入 `ChatModel` 时用 `@Qualifier` 指定名称。 [Spring AI 多模型配置](https://docs.spring.io/spring-ai/reference/api/chatclient.html#_working_with_multiple_chat_models)

    ```java
    ChatClient chatClient = ChatClient.builder(chatModel)
            .defaultSystem("请用中文简洁回答。")
            .build();
    ```

3. 用 `ChatClient.create(chatModel)` 直接创建

    这是 `ChatClient.builder(chatModel).build()` 的简写，适合已有模型对象、想快速验证一次调用的场景。 [Spring AI 2.0.1 源码](https://github.com/spring-projects/spring-ai/blob/v2.0.1/spring-ai-client-chat/src/main/java/org/springframework/ai/chat/client/ChatClient.java#L63-L82)

    ```java
    ChatClient chatClient = ChatClient.create(chatModel);
    ```

4. 注册成 `@Bean`，供多个地方复用

    如果多个 Service 要共用同一套提示词和 Advisor，可以在现有的 `ModelConfiguration` 里用方式 1 构建，再把成品注册成 `ChatClient` Bean。Service 构造器直接接收 `ChatClient`。以后有 `basicChatClient`、`ragChatClient` 等多个 Bean 时，通过 `@Qualifier` 选择。 

    ```java
    @Bean
    ChatClient basicChatClient(ChatClient.Builder builder) {
        return builder
                .defaultSystem("请用中文简洁回答。")
                .build();
    }
    ```

    这几种方式构建完毕后的调用写法一样。`build()` 和 `create()` 只完成客户端装配。在 Spring AI 2.0.1 的同步链路中，执行到 `content()` 时才会运行 Advisor 链并调用模型。 [Spring AI 2.0.1 DefaultChatClient 源码](https://github.com/spring-projects/spring-ai/blob/v2.0.1/spring-ai-client-chat/src/main/java/org/springframework/ai/chat/client/DefaultChatClient.java)

    ```java
    String answer = chatClient.prompt()
            .user(message)
            .call()
            .content();
    ```

    项目的 `ModelConfiguration` 使用 `@Configuration(proxyBeanMethods = false)`。**这里可以关闭配置类代理，因为依赖都由容器注入。** Spring 调用 `basicChatClient(...)` 时会传入 `ChatClient.Builder`，创建好的 `ChatClient` 默认注册为单例。多个 Service 通过构造器注入这个 Bean 时，会复用同一个客户端。 [Spring 配置类文档](https://docs.spring.io/spring-framework/reference/core/beans/java/basic-concepts.html)

    `proxyBeanMethods` 控制的是配置类对 `@Bean` 方法直接调用的拦截。设为 `false` 后，如果另一个 `@Bean` 方法直接调用 `basicChatClient(builder)`，就会再次执行 `build()`。要复用容器里的客户端，可以把 `@Qualifier("basicChatClient") ChatClient chatClient` 写成方法参数，由 Spring 传入。事务等功能使用的 AOP 代理由各自的机制控制。 [Spring `@Bean` 依赖注入](https://docs.spring.io/spring-framework/reference/core/beans/java/bean-annotation.html#beans-java-dependencies)

#### `ChatClient`基本构建与使用

下面两种写法都处理同步问答。假设用户发送「你好」，Controller 从请求体取出 `message`，交给 `benchmark(message)`。Service 用 `.prompt().user(...)` 组装问题。执行到 `.content()`（全量示例中是 `.chatClientResponse()`）时，Spring AI 调用模型并等待回答。Service 把回答正文放进响应的 `message` 字段，前端一次显示整条回复。

1. 全量示例
    ```java
    package com.lcq.aiagent.chat.service.impl;

    import com.lcq.aiagent.chat.dto.response.ChatResponseDTO;
    import com.lcq.aiagent.chat.service.BasicChatService;
    import org.springframework.ai.chat.client.ChatClient;
    import org.springframework.ai.chat.client.advisor.api.Advisor;
    import org.springframework.ai.openai.OpenAiChatOptions;
    import org.springframework.ai.template.st.StTemplateRenderer;
    import org.springframework.beans.factory.annotation.Value;
    import org.springframework.core.io.Resource;
    import org.springframework.stereotype.Service;

    import java.nio.charset.StandardCharsets;
    import java.util.List;
    import java.util.Map;

    @Service
    public class BasicChatServiceimpl implements BasicChatService {

        private final ChatClient chatClient;

        public BasicChatServiceimpl(ChatClient.Builder builder,
                                    @Value("${app.prompts.base01}") Resource systemPrompt){

            List<Advisor> advisors = List.<Advisor>of();

            this.chatClient = builder
                    .defaultSystem(systemPrompt, StandardCharsets.UTF_8)
                    .defaultAdvisors(advisors)
                    .build();
        }

        @Override
        public ChatResponseDTO benchmark(String message) {
            if (message == null || message.isBlank()) {
                throw new IllegalArgumentException("问题不能为空");
            }

            // 一、组装本轮请求
            var request = chatClient.prompt()
                    .templateRenderer(StTemplateRenderer.builder().build())
                    .system(system -> system
                            .params(Map.of())
                            .metadata(Map.of()))
                    .messages(List.of())
                    .user(user -> user
                            .text("{question}")
                            .params(Map.of("question", message))
                            .metadata(Map.of())
                            .media())
                    .options(OpenAiChatOptions.builder())
                    .advisors(advisor -> advisor
                            .advisors(List.of())
                            .params(Map.of()))
                    .tools()
                    .toolContext(Map.of());

            // 二、执行一次调用，保留模型响应和 Advisor 上下文
            var response = request.call().chatClientResponse();

            // 三、提取文本并封装业务响应
            var modelResponse = response.chatResponse();
            var generation = modelResponse == null ? null : modelResponse.getResult();
            String answer = generation == null ? null : generation.getOutput().getText();

            if (answer == null || answer.isBlank()) {
                throw new IllegalStateException("模型没有返回有效回答");
            }

            return new FirstTurnResponse(answer);
        }

        public static final class FirstTurnResponse extends ChatResponseDTO {

            public FirstTurnResponse(String answer) {
                super(answer, null);
            }
        }
    }

    ```

2. 最简示例
    ```java
    package com.lcq.aiagent.chat.service.impl;

    import com.lcq.aiagent.chat.dto.response.ChatResponseDTO;
    import com.lcq.aiagent.chat.service.BasicChatService;
    import org.springframework.ai.chat.client.ChatClient;
    import org.springframework.beans.factory.annotation.Value;
    import org.springframework.core.io.Resource;
    import org.springframework.stereotype.Service;

    import java.nio.charset.StandardCharsets;

    @Service
    public class BasicChatServiceimpl implements BasicChatService {

        private final ChatClient chatClient;

        public BasicChatServiceimpl(
                ChatClient.Builder builder,
                @Value("${app.prompts.base01}") Resource systemPrompt) {

            this.chatClient = builder
                    .defaultSystem(systemPrompt, StandardCharsets.UTF_8)
                    .build();
        }

        @Override
        public ChatResponseDTO benchmark(String message) {
            if (message == null || message.isBlank()) {
                throw new IllegalArgumentException("问题不能为空");
            }

            String answer = chatClient.prompt()
                    .user(message)
                    .call()
                    .content();

            if (answer == null || answer.isBlank()) {
                throw new IllegalStateException("模型没有返回有效回答");
            }

            return new FirstTurnResponse(answer);
        }

        public static final class FirstTurnResponse extends ChatResponseDTO {

            public FirstTurnResponse(String answer) {
                super(answer, null);
            }
        }
    }
    ```


#### ChatClient参数说明

以下按项目的 **Spring AI 2.0.1**，把首轮请求链里的每个方法、参数和常用重载都列出来。`prompt()` 到 `toolContext(...)` 是在组装请求，最后再选择同步或流式执行。 [Spring AI 2.0.1 ChatClient 接口](https://github.com/spring-projects/spring-ai/blob/v2.0.1/spring-ai-client-chat/src/main/java/org/springframework/ai/chat/client/ChatClient.java)

1. **`.prompt(...)` 创建本轮请求**

   返回 `ChatClient.ChatClientRequestSpec`。你的代码里 `var request` 的实际类型就是它。

   | 参数 | 含义 |
   | --- | --- |
   | 无参数 `.prompt()` | 从客户端默认配置开始，再逐项设置本轮消息和参数。你当前用的就是这个。 |
   | `String content` | 把文本作为一条用户消息加入本轮。 |
   | `Prompt prompt` | 加入已准备好的消息列表，并合入这个 `Prompt` 自带的模型选项。 |

   例如 `.prompt("什么是幂等？")` 已经加入了一条用户消息。如果后面又写 `.user("什么是幂等？")`，本轮就会有两条相同的问题。 [2.0.1 `prompt(...)` 实现](https://github.com/spring-projects/spring-ai/blob/v2.0.1/spring-ai-client-chat/src/main/java/org/springframework/ai/chat/client/DefaultChatClient.java#L105-L139)

    ```java
    Prompt prompt = new Prompt(List.of(
            new UserMessage("我叫小李。"),
            new AssistantMessage("你好，小李。"),
            new UserMessage("我叫什么名字？")
    ));

    var request = chatClient.prompt(prompt);
   ```

2. **`.templateRenderer(TemplateRenderer renderer)` 设置模板渲染器**

   `renderer` 决定占位符怎么解析。`StTemplateRenderer.builder().build()` 使用默认的 `{变量名}` 语法。当前 `.user(...)` 里的 `{question}` 就由它填充。本轮设置的渲染器用于本轮 `system` 和 `user` 的文本模板。

   - `NoOpTemplateRenderer` 原样返回文本

3. **`.system(...)` 设置本轮的系统消息**

   可传 `String text`、`Resource resource`、`Resource resource, Charset charset`，也可以传 `Consumer<PromptSystemSpec>`，也就是 `system -> ...`。

   | 回调里的方法 | 参数含义 |
   | --- | --- |
   | `text(...)` | 系统提示词正文。支持字符串、资源文件、资源文件加编码。填入正文后，本轮使用它覆盖默认系统文本。 |
   | `param(String key, Object value)` | 给一个模板变量赋值。 |
   | `params(Map<String, Object> params)` | 批量给模板变量赋值。`Map.of()` 表示本轮额外加入零个变量。 |
   | `metadata(String key, Object value)` 或 `metadata(Map<String, Object>)` | 给 Spring AI 的系统消息对象附加元数据，供应用或 Advisor 读取。 |

   你现在的回调只传了空 `params` 和空 `metadata`，因此系统正文仍使用构造器从 `base01.txt` 读到的内容。

4. **`.messages(...)` 加入已有消息**

   参数可以是 `Message... messages`，也可以是 `List<Message>`。它保留每条消息的角色，例如 `UserMessage` 和 `AssistantMessage`。第一次问答用 `List.of()` 即可。最终顺序是 **系统消息 → `messages(...)` 里的消息 → `.user(...)` 的本轮消息**。以后手动传历史时，把历史放在这里。 [2.0.1 消息组装源码](https://github.com/spring-projects/spring-ai/blob/v2.0.1/spring-ai-client-chat/src/main/java/org/springframework/ai/chat/client/DefaultChatClientUtils.java#L57-L97)

5. **`.user(...)` 设置本轮用户消息**

   和 `.system(...)` 一样，支持字符串、资源文件、带编码的资源文件以及回调。`user -> ...` 接收的是 `PromptUserSpec`。

   | 回调里的方法 | 参数含义 |
   | --- | --- |
   | `text(...)` | 用户消息正文或模板。你的 `.text("{question}")` 定义了一个占位符。 |
   | `param(...)` / `params(...)` | 单个或批量填充变量。`Map.of("question", message)` 将 Java 变量 `message` 填入 `{question}`。 |
   | `metadata(...)` | 给用户消息对象附加一项或一组元数据。当前用空 Map。 |
   | `media(Media... media)` | 附加零个或多个媒体对象。`.media()` 表示本轮没有附件。 |
   | `media(MimeType mimeType, URL url)` / `media(MimeType mimeType, Resource resource)` | 通过 URL 或资源对象添加媒体，同时指定 MIME 类型，例如 `image/png`。所选模型需要支持这种输入。 |

   如果本轮只传纯文本，`.user(message)` 是简写。你的示例把模板、元数据和媒体的位置都展示了出来。

6. **`.options(ChatOptions.Builder<?> options)` 设置本轮模型参数**

   当前用 `OpenAiChatOptions.builder()`。这里传的是 **Builder**，直接写在 `.options(...)` 里，最后由 Spring AI 构建选项。常用参数按用途分组如下。 [Spring AI OpenAI 选项说明](https://docs.spring.io/spring-ai/reference/api/chat/openai-chat.html)

   | 参数 | 含义 |
   | --- | --- |
   | `model`、`reasoningEffort`、`maxCompletionTokens`、`verbosity` | 模型 ID、推理档位、生成 token 上限、回答详略。项目里的 `8192` 对应 `maxCompletionTokens`。 |
   | `temperature`、`topP`、`presencePenalty`、`frequencyPenalty` | 采样随机性、候选范围和重复控制。支持情况取决于模型。 |
   | `stop`、`n`、`seed` | 停止序列、生成的候选回答数和随机种子。 |
   | `logitBias`、`logprobs`、`topLogprobs` | 调整指定 token 的生成倾向，以及请求返回 token 的概率信息。 |
   | `responseFormat`、`outputSchema`、`outputModalities`、`outputAudio` | 结构化输出、JSON Schema、输出模态与音频设置。 |
   | `toolChoice`、`parallelToolCalls`、`strict` | 工具选择策略、是否允许并行工具调用、工具参数 Schema 的严格模式。 |
   | `streamOptions`、`streamUsage` | 设置流式响应行为，例如是否返回 token 用量。 |
   | `metadata`、`user`、`store`、`serviceTier`、`promptCacheKey`、`extraBody` | API 请求元数据、用户标识、存储选项、服务档位、缓存键和额外请求体字段。 |
   | `timeout`、`customHeaders` | 本轮请求超时和附加 HTTP 请求头。 |

   **2.0.1 的覆盖规则**是本轮 `.options(...)` 会替换客户端级的整份 `defaultOptions(...)` Builder，再和 `ChatModel` 的默认参数合并。你的客户端目前没有单独配 `defaultOptions(...)`，所以传空 Builder 后，会沿用 YAML 配置的模型参数。API 地址、Key、代理和 SDK 重试次数放在模型或 HTTP 客户端的配置里。 [2.0.1 选项合并源码](https://github.com/spring-projects/spring-ai/blob/v2.0.1/spring-ai-client-chat/src/main/java/org/springframework/ai/chat/client/DefaultChatClientUtils.java#L99-L126)

7. **`.advisors(...)` 设置本轮的 Advisor 和上下文**

   可以直接传 `Advisor...`、`List<Advisor>`，也可以传 `Consumer<AdvisorSpec>`。

   ```java
   .advisors(advisor -> advisor
           .advisors(List.of())
           .params(Map.of()))
   ```

   外层 `.advisors(...)` 打开本轮配置，里面的 `.advisors(List.of())` 追加零个业务 Advisor。`.param(key, value)` 或 `.params(map)` 给 Advice 链传入上下文，同名键以本轮值为准。以后启用 `MessageChatMemoryAdvisor` 时，就在这里传 `ChatMemory.CONVERSATION_ID`。空列表会保留已注册的默认 Advisor。

8. **`.tools(Object... tools)` 注册本轮模型可以调用的工具**

   参数可以是带 `@Tool` 方法的对象、`ToolCallback`、`ToolCallbackProvider`，也可以传工具数组或集合。当前 `.tools()` 追加零个工具。2.0.1 的实现会把本轮工具追加到已有默认工具，重复工具名会触发校验。旧资料中的 `.toolCallbacks(...)` 是已弃用的入口。 [2.0.1 `.tools(...)` 实现](https://github.com/spring-projects/spring-ai/blob/v2.0.1/spring-ai-client-chat/src/main/java/org/springframework/ai/chat/client/DefaultChatClient.java#L1028-L1071)

9. **`.toolContext(Map<String, Object> context)` 给工具传应用侧上下文**

   例如工具运行时需要当前租户 ID 或时区，可以放在这里，由 Java 工具通过 `ToolContext` 读取。同名键以本轮值为准。当前 `Map.of()` 表示追加零个上下文字段。

   前面几个相似的 `Map` 可以这样记。**模板 `params` 填提示词占位符，消息 `metadata` 附在消息对象上，Advisor `params` 给调用链读，`toolContext` 给 Java 工具读。**

10. **`.call()` 和 `.stream()` 选择执行方式**

    两个方法本身都没有参数。你当前使用 `.call().content()`，同步取得这一轮的文本回答。

    | 写法 | 返回什么 |
    | --- | --- |
    | `.call().content()` | `String`，回答文本。 |
    | `.call().chatResponse()` | `ChatResponse`，包含回答和模型元数据，例如 token 用量。 |
    | `.call().chatClientResponse()` | `ChatClientResponse`，包含模型响应和 Advisor 上下文，之后可以取 RAG 命中文档。 |
    | `.call().entity(...)` | 解析为 Java 对象。可以传目标类、`ParameterizedTypeReference<T>` 或 `StructuredOutputConverter<T>`。 |
    | `.call().responseEntity(...)` | 接收同样的类型或转换器参数，同时返回 `ChatResponse` 和解析结果。 |
    | `.stream().content()` / `.chatResponse()` / `.chatClientResponse()` | 返回对应的 `Flux`，订阅时开始流式执行。 |

    `entity(...)` 和 `responseEntity(...)` 还可以额外传一个配置回调，选择 `useProviderStructuredOutput()` 或 `validateSchema()`。同步调用在取结果时执行，**同一个请求选一种终结方法**。 [2.0.1 同步和流式响应接口](https://github.com/spring-projects/spring-ai/blob/v2.0.1/spring-ai-client-chat/src/main/java/org/springframework/ai/chat/client/ChatClient.java#L198-L384)

11. **`.mutate()` 从已有配置派生 Builder**

    无参数，返回 `ChatClient.Builder`。在 `chatClient` 上调用时，从客户端默认配置派生。在 `request` 上调用时，还会带上这轮已经组装的消息和设置。第一次问答直接用 `prompt()` 创建本轮请求即可。

#### 其他代码

1. `Controller`

    ```java
    package com.lcq.aiagent.chat.controller;

    import com.lcq.aiagent.chat.dto.request.ChatRequestDTO;
    import com.lcq.aiagent.chat.dto.response.ChatResponseDTO;
    import com.lcq.aiagent.chat.service.BasicChatService;
    import jakarta.validation.Valid;
    import org.springframework.web.bind.annotation.PostMapping;
    import org.springframework.web.bind.annotation.RequestBody;
    import org.springframework.web.bind.annotation.RequestMapping;
    import org.springframework.web.bind.annotation.RestController;
    import reactor.core.publisher.Flux;

    @RestController
    @RequestMapping("/ai")
    public class ChatController {

        private final BasicChatService basicChatService;

        public ChatController(BasicChatService basicChatService){
            this.basicChatService = basicChatService;
        }

        @PostMapping("/benchmark")
        public ChatResponseDTO benchmark(@Valid @RequestBody ChatRequestDTO request) {
            return basicChatService.benchmark(request.message());
        }        
    }
    ```


## 基础功能扩展

### 流式输出

#### 最简实现

1. 项目回溯
    ```bash
    # 在后端仓库里，切到 Benchmark 回溯点：
    git switch restore/benchmark-baseline
    # 看完以后，切回 main 继续开发：
    git switch main
    ```

1. `Controller`
    ```java
    @PostMapping(value = "/benchmark-stream", produces = "text/plain;charset=UTF-8")
    public Flux<String> benchmarkStream(@Valid @RequestBody ChatRequestDTO request) {
        return basicChatService.benchmarkStream(request.message());
    }
    ```

2. `Service`
    ```java
    @Override
    public Flux<String> benchmarkStream(String message) {
        return buildRequest(message).stream().content();
    }

    private ChatClient.ChatClientRequestSpec buildRequest(String message) {
        if (message == null || message.isBlank()) {
            throw new IllegalArgumentException("问题不能为空");
        }
        return chatClient.prompt().user(message);
    }
    ```

到这里，前端已经能边接收边显示回答。`Flux<String>` 里的每个元素都表示一段正文。如果还想让页面区分“本轮已开始”“正在生成”和“生成失败”，就需要让后端同时传递事件类型和事件数据。

#### SSE 简介

1. **SSE 解决什么问题**

   SSE（Server-Sent Events）允许服务端在同一个 HTTP 响应中连续发送多条事件。当前项目中，浏览器提交一次问题，后端依次发送开始通知、回答片段和结束通知。整个过程共用一条响应流。

2. **一条 SSE 事件长什么样**

   ```text
   event: answer.delta
   data: {"text":"RAG 会先检索资料。"}
   ```

   | 组成 | 当前示例 | 含义 |
   | --- | --- | --- |
   | `event` | `answer.delta` | 事件名称，前端根据它决定如何处理数据。 |
   | `data` | `{"text":"RAG 会先检索资料。"}` | 事件携带的数据。SSE 以文本传输，当前项目约定使用 JSON。 |
   | 末尾空行 | `\n\n` | 标记这一条事件结束，解析器可以交付完整事件。 |

   SSE 规范定义了字段和分帧格式。`answer.delta`、`turn.finished` 等名称由本项目前后端约定。浏览器一次读取可能只得到半条事件，也可能得到多条，所以前端先解析 SSE，再根据事件名处理。[WHATWG SSE 规范](https://html.spec.whatwg.org/multipage/server-sent-events.html#event-stream-interpretation)

3. **当前项目的两种流式接口**

   | 后端接口 | 响应类型 | 前端如何使用 |
   | --- | --- | --- |
   | `POST /ai/benchmark-stream` | `text/plain;charset=UTF-8` | 收到文本后直接追加到回答。 |
   | `POST /ai/benchmark-event-stream` | `text/event-stream` | 开始事件更新状态，正文事件追加回答，结束事件确认结果。 |

#### 事件定义

1. **当前项目的四种事件**

   | 事件名 | `data` 示例 | 什么时候发送 | 前端效果 |
   | --- | --- | --- | --- |
   | `turn.started` | `{}` | 本轮事件流开始时 | 显示“本轮已开始”。 |
   | `generation.started` | `{}` | Service 即将订阅模型正文流时 | 显示“正在生成”。此时第一段正文可能还没到。 |
   | `answer.delta` | `{"text":"先检索"}` | 模型每返回一段正文时 | 将 `text` 原样追加到当前回答。 |
   | `turn.finished` | `{"status":"completed"}` 或 `{"status":"failed"}` | 本轮成功完成或生成失败时 | 结束等待，显示完成或失败，保留已经收到的正文。 |

2. **一轮完整的响应示例**

   ```text
   event: turn.started
   data: {}

   event: generation.started
   data: {}

   event: answer.delta
   data: {"text":"RAG 会先检索"}

   event: answer.delta
   data: {"text":"与问题相关的资料，再生成回答。"}

   event: turn.finished
   data: {"status":"completed"}

   ```

   **`answer.delta` 就是回答正文。** `delta` 表示本次新增的片段。前端把两段 `text` 顺序追加，就得到“RAG 会先检索与问题相关的资料，再生成回答。”。当前协议中的 `turn.finished` 只报告结束状态。

#### 后端如何组装事件流

1. **`ChatEventType`：项目有哪些事件**

    ```java
    public enum ChatEventType {
        TURN_STARTED("turn.started"),
        GENERATION_STARTED("generation.started"),
        ANSWER_DELTA("answer.delta"),
        TURN_FINISHED("turn.finished");

        private final String eventName;

        ChatEventType(String eventName) {
            this.eventName = eventName;
        }

        public String eventName() {
            return eventName;
        }
    }
    ```

   重点记录 Java 枚举名与前端收到的字符串之间的对应关系，例如 `ANSWER_DELTA` 对应 `answer.delta`。

2. **`SSEUtil.event(...)`：如何构造一条事件**

    ```java
    public class SSEUtil {
        public static ServerSentEvent<Map<String, Object>> event(
                ChatEventType type, Map<String, Object> data) {
            return ServerSentEvent.builder(data)
                    .event(type.eventName())
                    .build();
        }
    }
    ```
    
   用一条正文事件说明入参和结果：

   ```java
   event(ChatEventType.ANSWER_DELTA, Map.of("text", "你好"))
   ```

   `ChatEventType` 决定 SSE 的 `event` 字段，`Map` 决定 `data` 中的 JSON 内容。

3. **`Service`：如何把事件组装成一个 `Flux`**

    ```java
    @Override
    public Flux<ServerSentEvent<Map<String, Object>>> benchmarkEventStream(String message) {
        // 复用现有逻辑：校验问题，组装本轮请求。
        var request = buildRequest(message);

        // 正文流：模型每返回一段文字，就包装成一条 answer.delta。
        var answer = Flux.defer(() -> request.stream().content())
                .map(text -> event(ChatEventType.ANSWER_DELTA, Map.of("text", text)))
                .switchIfEmpty(Flux.error(new IllegalStateException("模型没有返回正文")));

        // 整轮事件流：两个开始事件 → 多个正文片段 → 一个结束事件。
        return answer
                .startWith(
                        event(ChatEventType.TURN_STARTED, Map.of()),
                        event(ChatEventType.GENERATION_STARTED, Map.of()))
                .concatWithValues(
                        event(ChatEventType.TURN_FINISHED, Map.of("status", "completed")))
                .onErrorReturn(
                        event(ChatEventType.TURN_FINISHED, Map.of("status", "failed")));
    }
    ```

   | 源码中的操作 | 在本项目里的作用 |
   | --- | --- |
   | `Flux.defer(() -> request.stream().content())` | 等订阅到正文流时，再取得模型的流式输出。 |
   | `.map(...)` | 每收到一个文本片段，就转换成一条 `answer.delta`。 |
   | `.switchIfEmpty(...)` | 正文流一段都没有发出时，进入失败处理。 |
   | `.startWith(...)` | 在正文流前依次发送 `turn.started` 和 `generation.started`。 |
   | `.concatWithValues(...)` | 正文流正常完成后，追加 `turn.finished(completed)`。 |
   | `.onErrorReturn(...)` | 正文生成过程中发生异常时，发送 `turn.finished(failed)`。 |

   阅读这段代码时要区分**书写顺序**和**发送顺序**。`startWith(...)` 虽然写在 `map(...)` 后面，但它添加的两个开始事件最先发送。Controller 最终只返回一个 `Flux`。

4. **`Controller`：如何暴露 SSE 接口**

    ```java
    @PostMapping(value = "/benchmark-event-stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    Flux<ServerSentEvent<Map<String, Object>>> benchmarkEventStream(@Valid @RequestBody ChatRequestDTO request) {
        return basicChatService.benchmarkEventStream(request.message());
    }
    ```

    两处关键声明：

   - `produces = MediaType.TEXT_EVENT_STREAM_VALUE` 指定 HTTP 响应类型。
   - `Flux<ServerSentEvent<Map<String, Object>>>` 表示响应流里的每个元素都是一条 SSE 事件。






### 多轮对话

#### Advisor简介

1. **Advisor 解决什么问题**

   `ChatClient` 发起一次请求时，除了调用模型，往往还要做一些前后处理。例如，调用前给问题补充资料，模型返回后记录日志。Spring AI 把可以参与这个过程的组件称为 **Advisor**。

   理解它最简单的方式，是把一次模型调用分成三步：**收到请求 → 交给下一环节处理 → 拿到返回结果**。Advisor 可以在交出去之前处理请求，也可以在结果回来之后处理响应。

2. **多个 Advisor 如何配合**

   多个 Advisor 可以按顺序组成一条调用链。下面以一次普通同步请求为例，假设 Advisor A 排在 Advisor B 前面：

   ```mermaid
   sequenceDiagram
       participant C as ChatClient
       participant A as Advisor A
       participant B as Advisor B
       participant M as 聊天模型

       C->>A: 发起请求
       A->>A: 处理请求
       A->>B: 交给下一环节
       B->>B: 处理请求
       B->>M: 发送组装好的消息
       M-->>B: 返回模型回答
       B->>B: 处理响应
       B-->>A: 返回结果
       A->>A: 处理响应
       A-->>C: 返回最终结果
   ```

    图中的“交给下一环节”在 Spring AI 里对应一个具体的方法。同步请求进入 `adviseCall(...)`，Advisor 调用 `chain.nextCall(request)` 后，后续 Advisor 和模型才会继续执行。方法返回时，当前 Advisor 可以拿到回答。`getOrder()` 决定多个 Advisor 的先后顺序，数值越小，越早处理请求。因此，请求按 A → B 的顺序进入，回答按 B → A 的顺序返回。

    流式请求走 `adviseStream(...)`。它调用 `chain.nextStream(request)` 后，拿到的是一串陆续到达的响应。


4. **FirstApp 使用了哪些 Advisor**

   | 项目配置 | 用途 |
   | --- | --- |
   | `SimpleLoggerAdvisor` | 在开发时记录请求和响应，方便检查模型实际收到了什么。 |
   | `SessionAdvisors` | 为客户端组装会话相关的 Advisor，让多次请求能够共用同一段对话历史。 |

5. **其他常用 Advisor**

   以下 Advisor 会在后续学习 RAG、工具调用和结构化输出时遇到，具体用法放到对应章节展开。

   | Advisor | 主要作用 | 典型使用场景 |
   | --- | --- | --- |
   | `QuestionAnswerAdvisor` | 根据用户问题到向量库检索相关文档，把命中的资料加入本轮提示词。 | **基础 RAG**。例如用户询问项目的会话有效期，先检索项目文档，再让模型结合原文回答。 |
   | `RetrievalAugmentationAdvisor` | 将查询改写、文档检索、检索结果处理和上下文组装等步骤组合起来，各步骤可以按需配置。 | **进阶 RAG**。例如用户追问“那过期以后呢？”，先结合上文补全问题，再检索资料。 |
   | `ToolCallingAdvisor` | 处理工具调用循环。模型提出工具调用后，框架执行相应工具，将结果交回模型，继续生成回答。 | **工具调用**。例如用户询问当前天气，模型调用天气工具取得实时数据，再组织回复。 |
   | `StructuredOutputValidationAdvisor` | 按 JSON Schema 校验模型输出；校验失败时，可在限定次数内让模型根据错误信息重新生成。 | **结构化输出**。例如生成学习报告时，要求返回主题、知识点和下一步建议等固定字段。 |
   | `SafeGuardAdvisor` | 在调用模型前检查用户输入是否包含预设词语，命中时直接返回配置好的提示。 | **输入检查**。适合规则明确的关键词拦截。 |


   做简单知识库问答时，可以先看 `QuestionAnswerAdvisor`。等遇到“追问缺少上下文”或“检索结果需要进一步处理”等具体问题，再看 `RetrievalAugmentationAdvisor` 提供的扩展点。[Spring AI RAG 文档](https://docs.spring.io/spring-ai/reference/api/retrieval-augmented-generation.html) · [Spring AI Advisor 文档](https://docs.spring.io/spring-ai/reference/api/advisors.html)

#### 基础实现：实现历史对话内存存储

前面我们实现了 Benchmark 的普通回复和流式回复。现在增加 FirstApp，让用户第一轮说“我的代号是青松”，第二轮只问“我的代号是什么？”，模型也能结合第一轮的内容回答。

这需要解决三个问题：**历史存在哪里、后端怎样判断两次请求属于同一段对话、调用模型时怎样把历史带进去。**

1. **`ModelConfiguration` 准备会话存储**

   ```java
   @Bean
   public SessionService sessionService() {
       return DefaultSessionService.builder()
               .sessionRepository(InMemorySessionRepository.builder().build())
               .build();
   }
   ```

   `SessionService` 提供创建会话、查找会话和读写历史的方法。`InMemorySessionRepository` 决定数据保存在当前 JVM 内存中。Spring 将这个服务注册为 Bean，FirstApp 处理多次 HTTP 请求时就能访问同一份仓库，再通过会话 ID 找到各自的历史。后端进程重启后，这份内存数据会消失。

   当前项目还配置了一个摘要器，供后面构建客户端时使用：

   ```java
   @Bean
   public ChatModelSummarizer chatModelSummarizer(ChatModel chatModel) {
       return ChatModelSummarizer.builder(chatModel)
               .overlapSize(2)
               .build();
   }
   ```

   `ChatModel` 由 Spring 注入。历史较长、需要生成摘要时，`ChatModelSummarizer` 会调用这个模型。`overlapSize(2)` 表示生成摘要时，可以额外参考保留窗口开头的 **2 条事件**，帮助新旧内容衔接。这个参数的单位是事件，一轮普通问答通常就有用户消息和助手回答两条事件。

2. **`application.yml` 配置提示词和记忆参数**

   ```yaml
   app:
     prompts:
       first-app: "${FIRST_APP_SYSTEM_PROMPT_LOCATION:classpath:/prompts/first-app.txt}"
     ai:
       memory:
         trigger-turns: ${AI_MEMORY_TRIGGER_TURNS:20}
         keep-turns: ${AI_MEMORY_KEEP_TURNS:10}
   ```

   | 配置项 | 项目默认值 | 在 FirstApp 中的用途 |
   | --- | --- | --- |
   | `app.prompts.first-app` | `classpath:/prompts/first-app.txt` | 指定 FirstApp 的系统提示词文件。构建客户端时，Spring 将这个路径注入为 `Resource`。 |
   | `app.ai.memory.trigger-turns` | `20` | 当前有效历史**超过 20 轮**时触发压缩。恰好 20 轮时仍保留原历史。 |
   | `app.ai.memory.keep-turns` | `10` | 执行压缩时，最近 10 轮保留原文，更早的内容交给摘要器。 |

   一问一答算一轮，第 21 轮结束时就能触发第一次压缩。**YAML 提供数值，Service 构造器负责把数值变成实际工作的触发器和窗口策略。**

3. **`FirstAppService` 定义入口，`FirstAppServiceImpl` 装配客户端**

   FirstApp 对外提供普通回复和 SSE 两个入口。两者都接收本轮问题和可选的会话 ID：

   ```java
   public interface FirstAppService {

       FirstAppResponse chat(String message, UUID conversationId);

       Flux<ServerSentEvent<Map<String, Object>>> chatEventStream(
               String message, UUID conversationId);
   }
   ```

   `FirstAppServiceImpl` 使用 `@Service` 注册到 Spring 容器中。下面是它的两个字段和完整构造器：

   ```java
   private final ChatClient chatClient;
   private final FirstAppSessions sessions;

   public FirstAppServiceImpl(
           ChatClient.Builder builder,
           SessionService sessionService,
           @Value("${app.prompts.first-app}") Resource systemPrompt,
           @Value("${app.ai.memory.trigger-turns}") int triggerTurns,
           @Value("${app.ai.memory.keep-turns}") int keepTurns,
           ChatModelSummarizer chatModelSummarizer) {

       Assert.isTrue(keepTurns > 0 && keepTurns < triggerTurns,
               "会话压缩参数须满足 0 < keep-turns < trigger-turns");

       this.sessions = new FirstAppSessions(sessionService);

       var trigger = new TurnCountTrigger(triggerTurns);
       var window = WindowCompactionStrategy.builder()
               .lastTurns(keepTurns)
               .summarizer(chatModelSummarizer)
               .build();

       this.chatClient = builder
               .defaultSystem(systemPrompt, StandardCharsets.UTF_8)
               .defaultAdvisors(SessionAdvisors.builder(sessions)
                       .compaction(trigger, window)
                       .asyncCompaction(true)
                       .build())
               .defaultAdvisors(SimpleLoggerAdvisor.builder().build())
               .build();
   }
   ```

   按构建顺序看，有四个关键动作：

   1. **准备会话入口。** 构造器参数 `sessionService` 来自第 1 步注册的 Bean。`new FirstAppSessions(sessionService)` 在它外面加上 FirstApp 的业务规则：首轮可以新建，续聊必须找到仍然有效的会话。结果保存在字段 `sessions` 中，普通请求、SSE 请求和会话 Advisor 都使用它。
   2. **准备压缩规则。** `trigger` 判断**什么时候压缩**，`window` 决定**保留哪些原文、怎样概括较早的内容**。按默认配置，两者分别使用 YAML 中的 `20` 和 `10`。构造器要求 `0 < keepTurns < triggerTurns`，保证能保留近期问答，也能在压缩时缩小有效历史。
   3. **为客户端装上会话能力。** `SessionAdvisors.builder(sessions)` 让会话 Advisor 使用刚刚准备好的 `sessions`。`.compaction(trigger, window)` 交给它压缩规则，`.asyncCompaction(true)` 允许在后台生成摘要，本轮正文可以先返回。两个 Advisor 怎样分工、窗口怎样变化，放到下一节 `SessionAdvisors` 详解。
   4. **完成客户端构建。** `defaultSystem(...)` 加载 FirstApp 的系统提示词，`SimpleLoggerAdvisor` 用于记录请求与响应。最外层的 `.build()` 得到 `ChatClient`，保存为字段后供后续各轮复用。

4. **`FirstAppSessions.openTurn(...)` 确定本轮使用的会话**

   客户端已经准备好了，但每次用户提问时，还要决定这轮应该读写哪段历史。上一步创建的 `sessions` 提供了 `openTurn(...)`：

   ```java
   public Session openTurn(UUID conversationId) {
       return conversationId == null
               ? create(CreateSessionRequest.builder().build())
               : requireActive(conversationId.toString());
   }
   ```

   | 前端传入的 `conversationId` | 后端行为 |
   | --- | --- |
   | 首轮省略 ID | 创建新的 `Session`，由后端生成会话 ID。 |
   | 传入已有且有效的 ID | 取得原来的 `Session`，继续读写它的历史。 |
   | 传入未知、已过期或已清理的 ID | 提示会话已失效，用户可以开始新会话。 |

   这里要区分两个变量：**`sessions` 是 Service 长期持有的会话管理对象；`session` 是 `openTurn(...)` 为当前这次请求取得的具体会话。** 同一个 `sessions` 可以管理许多会话，每次传入模型请求的是其中一个 `session.id()`。

5. **把本轮会话 ID 交给 Advisor，完成普通回复**

   普通回复和 SSE 都要用“本轮问题 + 会话 ID”组装请求，所以项目把这一步提取为 `buildRequest(...)`：

   ```java
   private ChatClient.ChatClientRequestSpec buildRequest(
           String message, String conversationId) {

       return chatClient.prompt()
               .user(message)
               .advisors(SessionAdvisors.session(conversationId));
   }
   ```

   `.user(message)` 提供本轮用户说的话。`.advisors(SessionAdvisors.session(conversationId))` 把会话 ID 写入本轮请求的 Advisor 上下文。请求执行时，前面装配好的会话 Advisor 根据这个 ID 读取历史，把历史与新问题一起交给模型，并记录本轮问答。

   同步方法把这几步串起来：

   ```java
   @Override
   public FirstAppResponse chat(String message, UUID conversationId) {
       Assert.hasText(message, "问题不能为空");

       var session = sessions.openTurn(conversationId);
       String answer = buildRequest(message, session.id())
               .call()
               .content();

       if (answer == null || answer.isBlank()) {
           throw new IllegalStateException("模型没有返回有效回答");
       }

       return new FirstAppResponse(
               UUID.fromString(session.id()), answer, session.expiresAt());
   }
   ```

   **为什么这里传 `session.id()`？** 首轮请求的入参 `conversationId` 可以为 `null`，但 `openTurn(...)` 执行完毕后，新会话已经有了 ID。用 `session.id()` 构建请求，就能保证首轮问答也写到正确的会话中。随后，`FirstAppResponse` 把这个 ID 连同回答、到期时间返回前端，供下一轮续聊。

6. **从第一轮普通回复切换到第二轮 SSE**

   SSE 入口同样调用 `sessions.openTurn(conversationId)` 和 `buildRequest(message, session.id())`。区别从执行请求时开始：同步方法使用 `.call().content()` 取得完整回答；SSE 方法使用 `.stream().content()` 获取正文片段，沿用上一章的事件链。正常开始时，后端先通过 `turn.started` 返回本轮的会话 ID 和到期时间。

   | 轮次 | 前端发送什么 | 后端做什么 |
   | --- | --- | --- |
   | 第一轮，普通回复 | “我的代号是青松”，省略 ID。 | 创建会话，记录问答，在 JSON 中返回 `answer`、`conversationId` 和 `expiresAt`。 |
   | 第二轮，SSE | “我的代号是什么？”，携带第一轮返回的 ID。 | 找到原会话，读取第一轮问答；先发 `turn.started`、`generation.started`，再用 `answer.delta` 逐段返回回答，最后发 `turn.finished`。 |

   第二轮前端只发了新问题和会话 ID。模型能答出“青松”，是因为两次请求落到同一个会话，Advisor 在调用模型前补上了第一轮的历史。下一节再沿着这次调用，分别看 `SessionTurnAdvisor` 和 `SessionMemoryAdvisor` 在哪里工作。



#### `SessionAdvisors`

上一节中，前端第二次只发送了“我的代号是什么？”和会话 ID。FirstApp 的 Service 也只调用了 `.user(message)`，代码里没有手动查询第一轮的“我的代号是青松”。那么，是谁把第一轮的问答放进了第二轮请求？

1. **`SessionAdvisors` 是什么**

   Spring AI 2.1.0 提供了 `SessionAdvisors`，用于给 `ChatClient` 装配会话能力。`SessionAdvisors.builder(sessions).build()` 返回一个 `List<Advisor>`，里面包含两个分工不同的 Advisor。

   `2.1.0`之前，框架用` MessageWindowChatMemory` 保存最近若干条消息，用 `MessageChatMemoryAdvisor` 把它接到客户端。每次提问时，通过 `ChatMemory.CONVERSATION_ID` 传入会话 ID。Spring AI 从 `2.1.0` 起将这套旧记忆 API 标为弃用，官方推荐迁移到 Session Memory。

   本章的 FirstApp 使用 2.1 写法。构建客户端时，`SessionAdvisors.builder(sessionService).build()` 返回一组会话 Advisor，交给 `defaultAdvisors(...)` 注册。每次提问时，`.advisors(SessionAdvisors.session(sessionId))` 指定本轮读写哪一段历史。下面分别看这组 Advisor 怎样管理一轮对话，以及怎样把历史放进模型请求。[鱼皮教程的旧版装配](/Users/lcq/code/interview_proj/AI-Java智能体源码学习/sources/yu-ai-agent/src/main/java/com/yupi/yuaiagent/app/LoveApp.java:48) · [Spring AI 官方迁移说明](https://docs.spring.io/spring-ai/reference/api/chat-memory.html#chat-memory-migration)

   | Advisor | 工作范围 | 在 FirstApp 中负责什么 |
   | --- | --- | --- |
   | `SessionTurnAdvisor` | 一整轮对话 | 开始时确认本轮会话，整轮正常结束后按配置安排历史压缩。 |
   | `SessionMemoryAdvisor` | 一次模型调用 | 调用前读取有效历史、组装消息并记录本轮用户输入；收到模型回答后记录助手消息。 |

   **一轮对话**从用户发出一个新问题开始。普通问答通常只需要调用模型一次。将来加入工具后，用户问一次“今天北京天气怎么样？”，模型可能先要求查天气，拿到工具结果后再调用一次模型组织回答。用户只提了一个问题，仍然算一轮。`SessionTurnAdvisor` 管这一整轮，`SessionMemoryAdvisor` 会在其中每次模型调用时处理消息。[Spring AI 会话与 ChatClient 集成](https://docs.spring.io/spring-ai/reference/api/session/chat-client.html)

3. **沿着第二轮请求，看历史怎样进入模型**

   假设第一轮已经成功完成，同一个会话里保存了用户消息“我的代号是青松”和助手回答“记住了”。第二轮的调用过程如下：

   ```text
   FirstAppService 拿到本轮有效的 session.id()
       ↓
   SessionTurnAdvisor 确认本轮使用的会话
       ↓
   SessionMemoryAdvisor 读取第一轮历史，组装请求并记录第二轮问题
       ↓
   ChatModel 收到的消息
       SYSTEM       FirstApp 的系统提示词
       USER         我的代号是青松。
       ASSISTANT    记住了。
       USER         我的代号是什么？
       ↓
   SessionMemoryAdvisor 记录模型回答：“你的代号是青松。”
       ↓
   SessionTurnAdvisor 按配置安排压缩检查
   ```

   模型能回答“青松”，是因为这次请求里确实有第一轮的原话。`conversationId` 供后端查找这段历史，模型通过组装好的消息了解上下文。

   换成 SSE 时，记忆流程仍然成立。页面可以陆续收到多条 `answer.delta`；一次模型调用正常结束后，记忆 Advisor 会聚合这些分片，把完整回答记为助手消息。因此第二轮读取历史时，看到的是上一轮的问答，页面当时如何分片不会改变对话轮数。[Spring AI 会话 Advisor 的读写流程](https://docs.spring.io/spring-ai/reference/api/session/chat-client.html)

4. **为什么构建客户端和发送请求时都出现了 `advisors(...)`**

   **第一次发生在构建客户端时，用于注册 Advisor。** 下面把上一节构造器中与 Advisor 有关的部分连起来看。`sessions` 是项目包装后的 `FirstAppSessions`，`triggerTurns` 和 `keepTurns` 来自 YAML，`chatModelSummarizer` 是已经注册的摘要器 Bean。

   ```java
   var trigger = new TurnCountTrigger(triggerTurns);

   var window = WindowCompactionStrategy.builder()
           .lastTurns(keepTurns)
           .summarizer(chatModelSummarizer)
           .build();

   var sessionAdvisors = SessionAdvisors.builder(sessions)
           .compaction(trigger, window)
           .asyncCompaction(true)
           .build();

   this.chatClient = builder
           .defaultSystem(systemPrompt, StandardCharsets.UTF_8)
           .defaultAdvisors(sessionAdvisors)
           .defaultAdvisors(SimpleLoggerAdvisor.builder().build())
           .build();
   ```

   `defaultAdvisors(sessionAdvisors)` 把会话 Advisor 注册为客户端的默认配置，之后每轮都可以使用它们。`SimpleLoggerAdvisor` 单独加入调用链，用来观察请求与响应。只需要最简内存记忆时，`SessionAdvisors.builder(sessions).build()` 就能装配历史读写能力；FirstApp 在此基础上又配置了压缩。

   **第二次发生在发送请求时，用于指定本轮会话。** 同一个 `ChatClient` 服务于多个会话，因此每次请求都要告诉它这轮读写哪个 ID。

   ```java
   var session = sessions.openTurn(conversationId);

   var request = chatClient.prompt()
           .user(message)
           .advisors(SessionAdvisors.session(session.id()));
   ```

   `SessionAdvisors.session(session.id())` 返回 `Consumer<ChatClient.AdvisorSpec>`。把它展开，等价于：

   ```java
   .advisors(a -> a.param(
           SessionMemoryAdvisor.SESSION_ID_CONTEXT_KEY,
           session.id()))
   ```

   `a.param(...)` 将 ID 写入**本轮请求的 Advisor 上下文**。请求执行时，已注册的 Advisor 从这里取出 ID。首轮即使没有从前端收到 `conversationId`，`openTurn(...)` 也已经创建了会话，所以传给 Advisor 的 `session.id()` 始终是本轮确认过的 ID。[Spring AI 会话上下文参数](https://docs.spring.io/spring-ai/reference/api/session/chat-client.html#_context_keys)



5. **`.compaction(trigger, window)` 怎样触发压缩，又怎样用 `ChatModel` 生成摘要**

   FirstApp 的历史压缩分三步：**`TurnCountTrigger` 判断要不要压缩，`WindowCompactionStrategy` 划出要保留的原文，`ChatModelSummarizer` 调用模型为较早的对话写摘要。** 前两步由 Java 完成，第三步才会额外调用一次模型。

   ```java
   // 使用 application.yml 中的配置，项目默认 triggerTurns=20、keepTurns=10
   var trigger = new TurnCountTrigger(triggerTurns);

   var window = WindowCompactionStrategy.builder()
           .lastTurns(keepTurns)
           .summarizer(chatModelSummarizer)
           .build();

   var sessionAdvisors = SessionAdvisors.builder(sessions)
           .compaction(trigger, window)
           .asyncCompaction(true)
           .build();
   ```

   **① `trigger` 判断什么时候需要压缩。**

   一轮对话正常结束后，`SessionTurnAdvisor` 按配置安排压缩检查。`TurnCountTrigger` 统计**当前有效历史中的真实用户轮数**，判断条件是 `当前轮数 > triggerTurns`。一问一答产生两条消息，合计算一轮。因此默认阈值为 `20` 时，第 20 轮结束后仍保留全部原文，第 21 轮结束后首次触发。

   **② `window` 划分哪些对话保留原文，哪些交给摘要器。**

   `lastTurns(10)` 表示保留最近 10 个完整轮次。假设刚完成第 21 轮，窗口策略会把**第 1～11 轮交给摘要器，第 12～21 轮保留原文**。按完整轮次切分，用户的问题和对应的助手回答会留在一起。

   `.summarizer(chatModelSummarizer)` 决定窗口之外的内容怎样处理。只配 `lastTurns(10)` 也能缩短上下文，但后续模型只能从保留窗口等有效消息中获取信息。加上摘要器以后，更早的内容还能通过一份摘要进入后续请求。[Spring AI 窗口策略与摘要机制](https://docs.spring.io/spring-ai/reference/api/session/compaction.html)

   **③ `ChatModelSummarizer` 怎样把历史变成摘要。**

   上一节在 `ModelConfiguration` 中注册了 `ChatModelSummarizer.builder(chatModel).overlapSize(2).build()`。传入的 `chatModel` 就是项目当前使用的聊天模型。真正执行压缩时，摘要器会**单独组装一次模型请求**。下面是这一步的简化代码：

   ```java
   var messages = List.of(
           new SystemMessage(systemPrompt),  // 摘要任务的指令
           new UserMessage(userPrompt));     // 本次需要整理的历史材料

   var result = chatModel.call(new Prompt(messages, chatOptions)).getResult();
   ```

   这里的 `systemPrompt` 是**摘要器自己的系统提示词**。它要求模型保留关键事实、用户偏好、已作出的决定和未解决的问题。`userPrompt` 则由框架根据本次窗口划分结果组装：

   | 交给摘要模型的材料 | 第一次压缩时具体是什么 |
   | --- | --- |
   | 上一次摘要 | 首次压缩时为空。以后再次压缩时，把已有摘要带上，让模型在它的基础上更新。 |
   | 本次要概括的对话 | 第 1～11 轮的原始问答。这是本次摘要的主体。 |
   | 用于衔接的后文 | `overlapSize(2)` 让摘要器额外看到保留窗口开头的至多 **2 条事件**。普通问答中，恰好可以是第 12 轮的一问一答。它们供模型理解前后文，第 12 轮仍完整保留。 |

   压缩成功后，框架在会话日志中追加压缩记录，并将摘要表示为一组合成消息：一条 `USER` 消息提示“概括此前的对话”，一条 `ASSISTANT` 消息保存模型写出的摘要。后续请求读取有效历史时，就能得到**这组摘要消息 + 最近轮次的原文**。合成的 `USER` 消息不会被计入真实用户轮数，较早的原始事件也仍然保存在仓库中。[Spring AI 摘要消息与有效历史](https://docs.spring.io/spring-ai/reference/api/session/concepts.html)

   **⑤ 后台摘要尚未完成时，下一轮读什么。**

   FirstApp 开启了 `.asyncCompaction(true)`，普通回答和 SSE 结束事件都可以先返回。若第 22 轮在摘要提交前到来，它仍能读取原有历史；摘要提交后，后续请求再使用新的有效历史。摘要调用失败或返回空白时，本次压缩保持原有历史，已经生成的正文仍可正常交付。

   假设每次摘要都在下一轮前提交，第 21 轮压缩后留下 10 个真实轮次；到第 31 轮恰好又有 20 轮，**第 32 轮**才再次触发。这次模型会把**上一份摘要和第 12～22 轮**合成新摘要，第 23～32 轮继续保留原文。这就是 FirstApp 的**滚动摘要**。[Spring AI 异步压缩说明](https://docs.spring.io/spring-ai/reference/api/session/chat-client.html)

6. **`SessionAdvisors.Builder` 还可以配置哪些内容**

   | 构建方法 | 作用 | FirstApp 当前配置 |
   | --- | --- | --- |
   | `builder(sessionService)` | 指定两个 Advisor 共用的会话服务。 | 传入 `FirstAppSessions`，底层使用 JVM 内存仓库。 |
   | `compaction(trigger, strategy)` | 配置压缩触发条件和处理策略。 | 超过 20 轮时触发，保留最近 10 轮原文，摘要较早内容。 |
   | `asyncCompaction(boolean)` | 决定压缩是否放到后台执行。 | 显式设为 `true`，同步接口和 SSE 都能先交付回答。 |
   | `memory(...)` | 单独定制记忆 Advisor 的读写过滤器、顺序和调度器。 | 沿用默认配置。 |
   | `scheduler(...)` | 指定流式会话读写及异步压缩使用的调度器。 | 沿用默认的 `boundedElastic()`。 |
   | `sessionIdInToolContext(boolean)` | 将 ID 放进工具上下文，使本轮工具也能取得会话 ID。 | 沿用默认的 `false`。 |

   这里的 `scheduler(...)` 决定**一次任务在哪里执行**。项目中“开发环境每 10 秒清理一次过期会话”由 `@Scheduled` 定时任务负责，具体实现在下一节展开。[Spring AI 会话 Advisor 配置](https://docs.spring.io/spring-ai/reference/api/session/chat-client.html#_setup)

7. **`memory(...)` 怎样控制哪些历史可以读、哪些消息需要写**

   | 配置 | 作用 | 一个具体例子 |
   | --- | --- | --- |
   | `eventFilter(...)` | 读历史时，在当前有效历史内筛选进入提示词的事件。 | 某次提问只想参考近期消息，可以缩小本轮读取范围，仓库里的原始消息仍然保留。 |
   | `messageFilter(...)` | 写历史时，判断新消息是否需要保存。 | 默认跳过正文为空白、同时没有工具调用和媒体内容的助手消息。工具调用与对应结果会保留，以维持消息配对。 |
   | `order(...)` | 设置记忆 Advisor 在调用链中的顺序。 | 默认位置在工具调用循环里面，因此将来一轮触发多次模型调用时，每次都能处理历史。 |
   | `scheduler(...)` | 单独指定记忆 Advisor 的调度器。 | 可以覆盖外层 Builder 提供的共享调度器。 |

   **压缩窗口和读取过滤器的区别在于生效范围。** 压缩成功后，后续请求都会看到更新后的有效历史。若只想让**某一次请求**少读一些，可以在那次请求的 Advisor 上下文中传入 `EVENT_FILTER_CONTEXT_KEY`，无需改变整个会话的窗口策略。[Spring AI 单次请求的历史过滤](https://docs.spring.io/spring-ai/reference/api/session/chat-client.html#_per_request_filter)

8. **模型续聊、页面查历史与会话过期分别由谁负责**

   | 需求 | 使用哪份数据 | 当前状态 |
   | --- | --- | --- |
   | 模型继续回答上一轮的问题 | Advisor 读取当前有效历史。压缩后通常是摘要加近期原文。 | 已实现，普通回复与 SSE 共用。 |
   | 用户刷新页面后查看原始问答 | 历史接口从完整事件日志中选出原始用户消息和助手回答，过滤框架生成的摘要消息。 | 仓库已有原始事件，FirstApp 尚未提供页面可调用的历史查询接口。 |
   | 工具找回摘要中遗漏的某句原话 | 可以显式接入会话历史回查工具，并提供当前会话 ID。 | 框架支持，FirstApp 尚未接入。 |
   | 拒绝过期 ID、释放过期会话占用的内存 | `FirstAppSessions` 在请求时检查有效性，`SessionCleanupTask` 定期回收会话。 | 已实现，放在下一节「进阶实现」展开。 |

   回到“青松”的例子：如果第 1 轮已经被压缩，模型还能否说出代号，取决于摘要或近期原文是否保留了“青松”。而只要内存中的会话仍然有效，历史查询仍然可以从原始事件里找到用户当时说的那句话。**模型现在能回忆什么，和用户以后能翻到什么，是两个不同的读取需求。** [Spring AI 会话日志与有效历史](https://docs.spring.io/spring-ai/reference/api/session/concepts.html#_the_active_view)


#### 进阶实现

1. **会话到期后，先拒绝续聊，再定时回收内存**

   FirstApp 在启动类上加 `@EnableScheduling` 开启定时任务。`SessionCleanupTask` 按配置的间隔调用 `deleteExpiredSessions(Instant.now())`，由内存仓库扫描会话，删除到期时间早于当前时间的会话及其历史记录。

   ```java
   @Scheduled(fixedDelayString = "${app.ai.session.cleanup-interval}")
   public void deleteExpiredSessions() {
       sessionService.deleteExpiredSessions(Instant.now());
   }
   ```

   `fixedDelay` 从**上一次清理结束时**开始计时。开发环境默认等 `10s`，生产环境默认等 `10m`，可以通过 `.env` 中的 `AI_SESSION_CLEANUP_INTERVAL` 覆盖。

   例如，会话在 `12:03` 到期，下一次清理在 `12:10` 执行。`12:03` 到 `12:10` 之间，后端仍允许使用原历史续聊；清理执行后，原历史才从内存中移除。

   Spring AI 创建 `Session` 时会记录 `expiresAt`。FirstApp 沿用框架默认的 **60 天有效期**，从创建时开始计算。用户在第 59 天回来聊天，原会话仍会在第 60 天到期。当前内存仓库按 ID 查询时只负责取出记录，因此项目要分别处理两个时刻：**用户拿旧 ID 来请求时，判断还能不能用；后台执行清理时，释放它占用的内存。** [Spring AI 会话生命周期](https://docs.spring.io/spring-ai/reference/api/session/concepts.html)

   内存仓库会扫描当前会话，移除已经到期的会话及其事件。`fixedDelay` 从**上一次清理执行完毕**后开始计时。即使用户关闭浏览器，再也没有发来请求，这部分内存也能得到回收。

   | 配置位置 | 当前配置 | 用途 |
   | --- | --- | --- |
   | `application-dev.yml` | `${AI_SESSION_CLEANUP_INTERVAL:10s}` | 开发环境默认每次清理结束后等 10 秒，方便观察。 |
   | `application-prod.yml` | `${AI_SESSION_CLEANUP_INTERVAL:10m}` | 生产环境默认等 10 分钟，减少扫描频率。 |
   | `.env` | 例如 `AI_SESSION_CLEANUP_INTERVAL='30s'` | 覆盖当前环境的清理间隔。未指定活动 Profile 时，项目默认采用 `prod`。 |

   举个例子。会话在 `12:03` 到期，下一次清理在 `12:10` 执行。用户 `12:04` 拿旧 ID 提问时，记录仍在内存中，`requireActive(...)` 会根据时间拒绝；`12:11` 拿同一个 ID 再问，记录已经删除，同样会被拒绝。**把清理间隔改成 10 秒，并不会把会话有效期改成 10 秒。**

2. **让普通回复和 SSE 表达同一种过期结果**

   用户在页面上看到的是同一个 FirstApp，会在普通回复和 SSE 之间切换。后端两条链路都使用 `SessionExpiredException` 表达“这个 ID 已经不能续聊”，前端统一识别错误码 `session_expired`。

   - **普通请求**由 Controller 返回 HTTP `410 Gone`，响应体带有 `code` 和 `message`。
   - **SSE 请求**通过已有的 `turn.finished` 传递失败原因。如果打开会话时就发现 ID 已失效，这一轮可以直接收到结束事件：

     ```text
     event: turn.finished
     data: {"status":"failed","error":{"code":"session_expired","message":"前一个会话已失效，请开启新会话。"}}
     ```

   正常情况下，前端可以从普通响应或 SSE 的 `turn.started` 取得 `expiresAt`。到期时，页面在聊天记录中插入一条“前一段会话已过期”的水平分隔线，保留上方已经显示的问答，并清除当前 ID。下次发送问题时自然走首轮新建流程。若页面计时不及时，后端返回的 `session_expired` 也会触发相同处理。

   这里有一个值得保留的交互细节：**只有明确收到会话失效的信号，才应该放弃旧 ID。** 模型超时、网络中断或限流只说明本轮回答失败，用户重试时仍可能继续原来的对话。

#### SpringAI 2.1.0 新特性介绍

本项目用到的 **Session Memory** 是这次升级的重点。对照 `archive/before-cleanup` 分支里的旧版 LoveApp，最容易看出它解决了什么问题。

1. **从消息窗口到会话事件日志**

   | 对比项 | 旧版 LoveApp | 新版 FirstApp |
   | --- | --- | --- |
   | 历史如何组织 | `MessageWindowChatMemory` 按会话 ID 维护消息窗口，项目设置为最多 50 **条消息**。 | `Session` 保存 ID、创建时间、到期时间等元数据；每次问答作为 `SessionEvent` 追加到会话日志。 |
   | 长对话怎样处理 | 较早消息移出窗口，旧项目没有给这部分内容生成摘要。 | 可以按完整轮次划分窗口，为早期内容生成滚动摘要，并保留近期问答原文。 |
   | 用户原话能否找回 | 旧项目只维护窗口中的消息。 | 压缩改变后续模型读取的有效历史。只要会话仍在，原始事件仍可单独查询。 |
   | 存储如何扩展 | 旧项目使用内存消息仓库。 | 新版提供 `SessionRepository` 接口和 JDBC 实现，当前 FirstApp 先使用内存仓库。 |

   其中最重要的变化是**保存下来的历史与每次发给模型的历史可以有不同长度**。这让项目有机会同时控制模型输入，并保留用户原话。以后加入工具调用，同一轮里的用户问题、工具调用、工具结果和最终回答也能按完整轮次一起处理。[Spring AI 2.1.0 Session Memory](https://docs.spring.io/spring-ai/reference/api/session.html)

2. **当前方案的代价和不足**
    - **会话设了有效期，内存用量仍然没有上限。** Spring AI 2.1.0 的新会话仓库 `SessionRepository` 自带内存和 JDBC 两种实现。当前 FirstApp 选用内存仓库，每轮问答的原文都保存在后端进程中。生成摘要后，下一轮发给模型的内容会变短，仓库里的原文仍然保留。60 天有效期管的是会话何时到期；如果一天内涌入大量用户，这些会话可能同时留在内存里。内置仓库没有“最多保存多少个会话”的配置，也不会在容量达到上限时自动淘汰最久未访问的会话（LRU）。因此，高访问量会增加内存耗尽的风险，后端重启也会丢失已有记录。项目已经有 PostgreSQL，可以接入框架提供的 `JdbcSessionRepository`，让聊天记录在重启后仍可恢复，也让多个后端实例能接着同一段对话回答。[项目中的仓库配置](/Users/lcq/code/interview_proj/AI智能体从零实现/code/ai-agent/src/main/java/com/lcq/aiagent/ai/config/ModelConfiguration.java:17) · [Spring AI 2.1.0 会话存储文档](https://docs.spring.io/spring-ai/reference/api/session.html)

   - **压缩能减少模型输入，原始事件仍占存储空间。** 一个持续使用的长会话可以积累很多事件。当前使用 JVM 内存仓库，进程重启会丢失记录，多实例也各自持有自己的数据。
   - **AI 摘要需要额外调用模型，细节可能遗漏。** 异步执行让本轮正文先返回，但仍会产生摘要调用成本。用户姓名、约定或参数能否长期被模型记住，取决于摘要质量；要求逐字准确时应查询原始记录。
   - **Session 提供读写能力，产品层的会话管理仍需实现。** 框架支持按元数据查会话、按条件读事件。FirstApp 还需要定义用户能看哪些会话、目录返回哪些字段、页面刷新后怎样恢复，以及历史保留多久。接入 JDBC 也需要同时明确这些规则。[Spring AI 会话与查询能力](https://docs.spring.io/spring-ai/reference/api/session/concepts.html)

#### TODO 待完成清单与完成思路

| 待完成项 | 完成思路 | 怎样验证 |
| --- | --- | --- |
| **会话归属与目录** | 创建会话时记录用户或访客标识、应用和会话名称。目录接口按归属返回摘要 `List`，只包含 ID、名称、更新时间等字段。可以先利用 Session 元数据查询，等名称更新、排序等需求变复杂时再考虑独立目录表。 | 同一用户新建两段对话后能看到两个条目；其他用户无法列出或读取它们。 |
| **刷新后恢复历史、手动同步与懒加载** | 当前 ID、已显示消息和草稿都在页面内存中。可在 `sessionStorage` 保存当前标签页选中的 ID；刷新或手动同步时先取目录，点开会话再请求原始问答。前端用同步标记合并重复请求。 | 同一标签页刷新后可以恢复并续聊；切换会话时按需加载，列表中不会混入框架生成的摘要消息。 |
| **可配置的有效期与滑动续期** | 先单独开放 Session TTL 配置，创建会话时应用。若希望“最后一次活跃后保留 N 天”，再明确续期时点，更新服务端到期时间，并把新的 `expiresAt` 返回前端。 | 旧截止时间过后、延长后的截止时间之前，用户仍能续聊；前端不会按旧时间提前插入分隔线。 |
| **JDBC 持久化与历史保留策略** | 使用框架提供的 `JdbcSessionRepository` 保存会话和事件。先明确“到期后禁止续聊”和“用户多久还能查看原始记录”两个期限；如果过期后仍要查看，清理任务就要保留相应归档。 | 重启后端后仍能找到已有会话；到期的会话按预期停止续聊，历史按设定期限保留。[Spring AI JDBC Session 模块](https://docs.spring.io/spring-ai/reference/api/session.html) |
| **Redis 活跃缓存与冷会话回填** | 在有持久化记录后，再按会话 ID 缓存热点历史。缓存未命中时从 JDBC 回填；新增消息和后台摘要提交后都要更新或失效缓存。 | 连续聊同一会话时数据库查询量下降；缓存过期后重新加载，消息和摘要仍然一致。 |
| **重命名会话、编辑历史提问** | 重命名只更新目录元数据。编辑旧问题可以从该轮建立分支，沿用此前有效历史，重新生成该轮及后续内容。 | 修改会话名不影响正文；从旧问题分叉后，新回答不会读到原分支之后的对话或摘要。 |
| **失败重试与流式边界** | 为一次用户发送分配请求标识，处理失败重试导致的重复历史；再补全空白正文、生成截断、同会话并发发送时的判定。 | 重试后历史里只有一份对应提问；部分回答或截断回答能被准确标记。 |

## RAG 知识库基础

RAG 有两次处理资料的机会。建库时，应用把原始资料切成可检索的证据，逐片生成向量。问答时，应用从索引里找出相关片段，再让模型根据命中的正文作答。这里的类和方法使用 Spring AI **2.1.0**。 [Spring AI RAG 入门](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/tutorials/rag.html)

以下用一个问题走完四步：“美国历史版 YSL Fusion Ink 粉底液的 B10 色号在外盒上怎么写？”

### 1. 文档读取、清洗与切片

这一阶段的输入是原始资料，输出是带着出处、可以独立阅读的切片。Spring AI 用同一种 `Document` 表示读出的内容和切好的片段。

| 组件 | 职责 | 在这个例子里做什么 |
| --- | --- | --- |
| `Resource` | Spring 对资料位置的统一表示，供读取器打开 | 指向待导入的 Markdown。应用目录和 classpath 都能提供 `Resource`。 |
| `DocumentReader` | 通过 `read()` 读取资料，产出 `List<Document>` | 纯文本用 `TextReader`，普通 Markdown 用 `MarkdownDocumentReader`，表格和行级出处可交给美妆解析器。 |
| `Document` | 在各组件之间传递 ID、正文和元数据 | 正文写外盒标签。元数据保留产品 ID、市场、原文位置和出处。 |
| `DocumentTransformer` | 接收一批 `Document`，返回转换后的文档 | 可在这里清洗导航、拆分长文，或补充来源和分类。 |
| `TokenTextSplitter` | `DocumentTransformer` 的一种实现，按 token 预算拆分长文本 | 先按标题或表格拆出完整的证据单元，再用它处理过长的文本。 |
| `KeywordMetadataEnricher`、`SummaryMetadataEnricher` | 调用 `ChatModel` 为文档补关键词或摘要 | 可按切片补充同义表达和主题概述。 |
| `ContentFormatTransformer` | 为文档配置正文与元数据的格式化规则 | 向量化时可以排除来源 URL 等字段，同时保留它们供引用和过滤。 |

切好后，一条片段应能说明“哪款产品、哪个市场、哪个版本”。例如，把美国历史版外盒上的 `B10 PORCELAIN`、`25 ml` 和 `SPF18` 连同产品名留在同一段。以后检索到这段，应用就能判断它适用的版本。具体的切分参数和元数据示例见本章的 ETL 小节。 [Spring AI ETL](https://docs.spring.io/spring-ai/reference/api/etl-pipeline.html)

### 2. 向量化与存储

这一阶段把切片写成可检索的记录。**EmbeddingModel 负责算向量，VectorStore 负责组织和查找记录。**

| 组件 | 职责 |
| --- | --- |
| `DocumentWriter` | ETL 的写入接口。写入目标可以是文件，也可以是向量库。 |
| `EmbeddingModel` | 将文本转换成数值向量。入库时处理切片，查询时处理用户问题。 |
| `VectorStore` | 继承 `DocumentWriter` 和 `VectorStoreRetriever`，提供读写操作。常用实现会在 `add(...)` 内部调用 `EmbeddingModel`，再关联向量、正文和元数据。 |
| `SimpleVectorStore` | 基础的内存实现，适合用几份资料验证入库与检索。 |
| `PgVectorStore` | 使用 PostgreSQL 的 pgvector 扩展保存和查询向量，允许应用重启后复用索引。 |

一条美妆切片最终关联四类数据：**切片 ID、向量、正文、出处元数据**。前两步合起来就是 ETL。现有语料可以直接读取 Markdown，JSONL 是另一种批量输入格式。切换 Embedding 模型后，要让文档和查询继续使用兼容的向量空间，通常需要重建索引。 [Spring AI VectorStore](https://docs.spring.io/spring-ai/reference/api/vectordbs.html) · [Spring AI PGvector](https://docs.spring.io/spring-ai/reference/api/vectordbs/pgvector.html)

### 3. 查询向量化与检索

用户提问后，先准备检索用的文本，再用向量相似度和业务过滤找到候选。需要精排时，用问题和候选正文重新判断证据价值。输出是带正文、分数和出处的 `List<Document>`，详细构建见下文「在线检索」。 [Spring AI 模块化 RAG](https://docs.spring.io/spring-ai/reference/api/retrieval-augmented-generation.html#_modules)

### 4. 提示词增强与回答生成

这一阶段的输入是问题和命中的片段。**`QuestionAnswerAdvisor` 从 `VectorStore` 检索并把命中的正文补入本轮用户消息，`ChatModel` 根据增强后的 prompt 生成回答。** `ChatClient` 负责串起 Advisor 链和模型调用。应用可以根据命中的 `Document` 的元数据生成出处，再和回答一起返回。

在色号例子里，正确版本的外盒片段支持“美国历史版外盒写的是 B10 PORCELAIN”。如果只有同品牌其他版本的资料，应答复当前证据不足。Session Memory 提供前几轮聊过什么，RAG 提供这次回答可以依据的知识片段。

用户追问“那它的 B10 怎么写？”时，检索**前**把“它”补成正确的产品名，叫**查询改写**。检索**后**把命中的标签片段放进 prompt，叫**提示词增强**，对应 RAG 里的 Augmentation。 [Spring AI RAG 的查询转换与增强](https://docs.spring.io/spring-ai/reference/api/retrieval-augmented-generation.html)

### ETL

#### ETL 简介

一份 YSL Fusion Ink 的历史产品档案里，同时收录了英国零售页面的商品名和美国历史版的外盒说明。用户问“美国历史版的 B10 在外盒上怎么写？”，能直接回答这个问题的是美国外盒说明里的 `B10 PORCELAIN`。为了让检索能找到这条证据，我们要在入库时把这段文字单独整理出来，同时保留它所属的产品、章节和原始出处。这个过程叫作 ETL。

```text
抽取（Extract）    读取 Markdown，得到一批 Document
转换（Transform）  按标题、段落或表格整理正文，得到带出处的切片
加载（Load）       把切片交给向量库，生成向量并保存，供后续检索
```

2. **接口实现**

Spring AI 为这三个阶段分别定义了一个接口。三个接口之间传递的都是 `List<Document>`。读取器产出第一批文档，转换器把它们整理成适合检索的切片，写入器接收最后的结果。[Spring AI ETL 接口定义](https://docs.spring.io/spring-ai/reference/api/etl-pipeline.html#_etl_interfaces)

- **抽取由 `DocumentReader` 负责。** 它继承 Java 的 `Supplier<List<Document>>`。以 `MarkdownDocumentReader` 为例，这个类实现了 `DocumentReader`，在 `get()` 中完成 Markdown 解析。业务代码可以调用更直观的 `read()`，接口会把调用转给 `get()`。
- **转换由 `DocumentTransformer` 负责。** 它继承 Java 的 `Function<List<Document>, List<Document>>`，接收一批文档，返回处理后的一批文档。例如，`TextSplitter` 实现了这个接口，`TokenTextSplitter` 继承 `TextSplitter`，因此可以把它当作转换器使用。调用 `transform(documents)`，就会执行切分器的 `apply(...)`，得到切片。
- **加载由 `DocumentWriter` 负责。** 它继承 Java 的 `Consumer<List<Document>>`。调用 `write(chunks)`，接口会把切片交给实现类的 `accept(...)`。`VectorStore` 继承了 `DocumentWriter`，因此 `PgVectorStore` 可以放在这个位置。用它写入普通 `Document` 时，它会调用配置好的 `EmbeddingModel` 计算向量，再把正文、元数据和向量保存到 PostgreSQL。

把三个接口连起来，就是一个完整的导入方法：

```java
static void importDocuments(DocumentReader reader,
                            DocumentTransformer transformer,
                            DocumentWriter writer) {
    List<Document> documents = reader.read();
    List<Document> chunks = transformer.transform(documents);
    writer.write(chunks);
}
```

在这个方法里，`reader` 可以传 `MarkdownDocumentReader`，`transformer` 可以传 `TokenTextSplitter`，`writer` 可以传 `PgVectorStore`。**如果以后把资料从 Markdown 换成 PDF，只要换掉读取器，后面的切分和写入代码就可以继续复用。**

#### 贯穿三个阶段的 Document

可以把 `Document` 看成流水线传递的一条资料。读入时它可以是一页 PDF 或一节 Markdown，切分后它可以只是一行外盒证据。

- `getText()` 取正文。例子里是「B10 PORCELAIN · 25 ml · SPF18」。
- `getMetadata()` 取描述这条证据的字段，例如产品、市场、版本、出处。
- `getId()` 取当前这条记录的 ID。同一份档案切出多条证据时，每条有自己的 ID，并通过父文档 ID 关联回对应的资料。

**构建示例**

```java
var label = Document.builder()
        .text("B10 PORCELAIN · 25 ml · SPF18")
        .metadata("entity_id", "ysl-fusion-ink-legacy")
        .metadata("market", "US")
        .metadata("version", "historical")
        .build();
```

#### 【抽取（Extract）】DocumentReader 读取原始资料

1. 简介
    - 接下来我们来讲一下抽取阶段，抽取阶段实现的`Supplier<List<Document>>`接口，也就是无输入有输出，输出就是我们从外部空间读进jvm内存的内容，主要通过实现`DocumentReader`接口实现业务。
    - `DocumentReader` 的实现类主要有三种来源：

        - **Spring AI 官方实现**：主要负责常见文件格式的读取与解析。
        - **第三方生态实现**：例如 Spring AI Alibaba，扩展了数据库、对象存储、在线文档等数据源。
        - **业务自定义实现**：自行实现 `DocumentReader` 接口，接入任意业务数据源。

2. **Spring AI 官方实现类**

    [Spring AI 官方 API 文档](https://www.google.com/s2/favicons?domain=https://docs.spring.io\&sz=32)列出了以下七个实现类。

    | 实现类                          | 支持的数据源              | 底层实现技术                  |
    | ---------------------------- | ------------------- | ----------------------- |
    | `TextReader`                 | TXT、普通文本            | Spring Resource、Java IO |
    | `JsonReader`                 | JSON 文件             | Jackson                 |
    | `MarkdownDocumentReader`     | Markdown 文件         | CommonMark              |
    | `JsoupDocumentReader`        | HTML、网页             | jsoup                   |
    | `PagePdfDocumentReader`      | PDF，按页读取            | Apache PDFBox           |
    | `ParagraphPdfDocumentReader` | PDF，依据目录结构读取        | Apache PDFBox           |
    | `TikaDocumentReader`         | Word、PPT、PDF、HTML 等 | Apache Tika             |

    这些实现类都属于 Spring AI 官方项目，但是部分文件的实际解析工作是由第三方开源库完成的。
    例如 `TikaDocumentReader` 本身并不是 Apache Tika 提供的类，而是 **Spring AI 对 Apache Tika 进行封装后提供的适配器**。官方提供的Tika，是一个可以兼容多种格式的读取类，通用性很强。

    以上官方实现均使用 `org.springframework.ai` 作为 `groupId`。

    | 实现类                          | artifactId                           |
    | ---------------------------- | ------------------------------------ |
    | `TextReader`                 | `spring-ai-commons`                  |
    | `JsonReader`                 | `spring-ai-commons`                  |
    | `MarkdownDocumentReader`     | `spring-ai-markdown-document-reader` |
    | `JsoupDocumentReader`        | `spring-ai-jsoup-document-reader`    |
    | `PagePdfDocumentReader`      | `spring-ai-pdf-document-reader`      |
    | `ParagraphPdfDocumentReader` | `spring-ai-pdf-document-reader`      |
    | `TikaDocumentReader`         | `spring-ai-tika-document-reader`     |

    例如，引入 Tika 阅读器：

    ```xml
    <dependency>
        <groupId>org.springframework.ai</groupId>
        <artifactId>spring-ai-tika-document-reader</artifactId>
    </dependency>
    ```

    使用：

    ```java
    DocumentReader reader = new TikaDocumentReader(resource);

    List<Document> documents = reader.read();
    ```


3. **Spring AI Alibaba 扩展实现类**

    Spring AI Alibaba 在 Spring AI 的接口基础上，提供了更多面向实际业务场景的 Reader。

    | 实现类                        | 数据来源             | 主要功能              |
    | -------------------------- | ---------------- | ----------------- |
    | `MySQLDocumentReader`      | MySQL            | 将 SQL 查询结果转换为文档   |
    | `MongoDBDocumentReader`    | MongoDB          | 读取集合中的数据          |
    | `TencentCOSDocumentReader` | 腾讯云 COS          | 读取对象存储中的文件        |
    | `PoiDocumentReader`        | Microsoft Office | 解析 Word、Excel、PPT |
    | `NotionDocumentReader`     | Notion           | 读取在线知识库           |
    | `ObsidianDocumentReader`   | Obsidian         | 读取本地笔记库           |
    | `YouTubeDocumentReader`    | YouTube          | 提取视频信息及字幕         |

    此外，还提供了 GitHub、GitLab、Elasticsearch、SQLite、飞书、语雀、邮件、ZIP 等数据源的扩展模块。

    这些实现一般来自：

    ```
    <groupId>com.alibaba.cloud.ai</groupId>
    ```
    需要注意，我们使用的是 Spring AI 2.1.0，而这里列举的 Alibaba 实现来自其 1.x 系列文档，不能直接假定版本兼容。

3. **自定义实现类**

    你完全可以利用现有的 Java 技术栈实现自己的 Reader，例如通过 JDBC 读取数据库。

    ```java
    public class JdbcDocumentReader implements DocumentReader {

        private final JdbcTemplate jdbcTemplate;

        public JdbcDocumentReader(JdbcTemplate jdbcTemplate) {
            this.jdbcTemplate = jdbcTemplate;
        }

        @Override
        public List<Document> get() {
            return jdbcTemplate.query(
                "SELECT id, content FROM knowledge",
                (rs, rowNum) -> new Document(
                    rs.getString("content"),
                    Map.of("source_id", rs.getLong("id"))
                )
            );
        }
    }
    ```

    这样，你就拥有了一个自定义的 `DocumentReader`，可以直接接入 Spring AI 的 ETL 流程。

    ```java
    DocumentReader reader = new JdbcDocumentReader(jdbcTemplate);

    vectorStore.write(
        splitter.transform(reader.read())
    );
    ```

下面的 `textResource`、`markdownResource`、`jsonResource`、`pdfResource` 和 `officeResource` 都是指向相应文件的 Spring `Resource`。读取器按资料实际格式选用，每个示例都单独产出一批文档。后面用 `documents` 代表选中的读取结果，用 `chunks` 代表切分结果。

1. `TextReader`：把一个文本文件读成一条文档

    假设 TXT 依次写了包装、色号和规格。本步先得到包含三部分的完整正文。原文中的换行会保留，后面可以再决定从哪里切开。

    ```java
    static List<Document> readText(Resource textResource) {
        // 构造器绑定输入资源。默认按 UTF-8 解码。其他编码可在读取前用 setCharset(...) 指定。
        var reader = new TextReader(textResource);

        // getCustomMetadata() 返回可写的元数据映射，初始为空。
        // put(...) 增加我们自定义的来源键。这个字段由业务提供，没有框架默认值。
        reader.getCustomMetadata().put("source_key", "documents/ysl-packaging.txt");

        // read() 调用 get()，读完整个文件，成功时返回只含一个 Document 的列表。
        // 读取器还会写入 charset 和 source。source 优先使用资源文件名。
        return reader.read();
    }
    ```

    这里示例中的元数据提取，默认提取诸如编码、名称等基础信息，也可以通过put方法添加自定义元数据，最后通过read方法导出。

    原例里手工写了 `put("source", ...)`。2.1.0 在读取结束时会重新写入 `source`，所以示例把业务字段命名为 `source_key`。例如，`source` 可以是 `ysl-packaging.txt`，`source_key` 可以是 `documents/ysl-packaging.txt`。两者都能保留下来。[TextReader 读取正文并写入元数据的源码](https://github.com/spring-projects/spring-ai/blob/v2.1.0/spring-ai-commons/src/main/java/org/springframework/ai/reader/TextReader.java#L81)


2. `MarkdownDocumentReader`：按标题等 Markdown 结构组织正文

    假设档案在同一个标题下先写美国版外盒，再写其他市场的外盒。想用水平线把它们分开，可以把原件写成下面这样。水平线上下各留一个空行，避免紧贴上一行的 `---` 被 Markdown 解释成标题下划线。

    ```markdown
    # 包装

    美国历史版外盒记载 B10 PORCELAIN。

    ---

    其他市场的包装见当地版本资料。
    ```

    ```java
    static List<Document> readMarkdown(Resource markdownResource) {
        // builder() 创建配置构建器。默认三个布尔开关均为 false，附加元数据为空。
        var config = MarkdownDocumentReaderConfig.builder()
                // 遇到 Markdown 水平线时，先把前面已有的正文输出为一条 Document。
                // 默认 false，水平线本身不触发分段。示例显式开启。
                .withHorizontalRuleCreateDocument(true)
                // 默认 false。遇到围栏代码块时先结束前文，代码本身仍会输出。
                // 改为 true 时，允许前文和该代码块放进同一条文档。
                .withIncludeCodeBlock(false)
                // 默认 false。遇到块引用时先结束前文，引用文字仍会输出。
                // 改为 true 时，进入引用前不强制分段。
                .withIncludeBlockquote(false)
                // 给每条输出文档都附上 source。默认没有这个附加字段。
                .withAdditionalMetadata("source", "ysl-packaging.md")
                // build() 生成配置对象。到这里还没有解析文件。
                .build();

        // 构造器绑定资源和配置。read() 打开文件，由 CommonMark 解析标题、正文等节点。
        // 遇到下一标题或配置的分隔处时输出已有正文，文件结束时输出余下正文。
        return new MarkdownDocumentReader(markdownResource, config).read();
    }
    ```

    这份输入会得到 **两条** 文档。第一条正文包含 B10，元数据里有 `title=包装`。第二条正文是其他市场的说明。水平线会重建当前文档，因此第二条不会自动继承上一条的 `title`。手动附加的 `source` 两条都有。如果要区分美国版和其他市场，不能给整个文件统一附上 `market=US`。需要精确对齐表头、证据行和原图时，再按业务结构提取这些字段。[Markdown 默认配置](https://github.com/spring-projects/spring-ai/blob/v2.1.0/document-readers/spring-ai-markdown-document-reader/src/main/java/org/springframework/ai/reader/markdown/config/MarkdownDocumentReaderConfig.java#L54) · [标题、水平线和块内容的实际处理](https://github.com/spring-projects/spring-ai/blob/v2.1.0/document-readers/spring-ai-markdown-document-reader/src/main/java/org/springframework/ai/reader/markdown/MarkdownDocumentReader.java#L152)


3. JsonReader：先选记录的位置，再选进入正文的字段

    假设导出文件的根节点有 `items` 和 `exportedAt`。我们希望每条商品记录生成一个 `Document`，正文只写商品名、市场和色号。

    ```json
    {
    "items": [
        {"product": "YSL Fusion Ink", "market": "US", "shade": "B10", "rowId": 42},
        {"product": "YSL Fusion Ink", "market": "US", "shade": "B20", "rowId": 43}
    ],
    "exportedAt": "2026-11-15"
    }
    ```

    ```java
    static List<Document> readItems(Resource jsonResource) {
        // 构造器里的字段名决定每个对象哪些值写入正文，按这里的顺序拼成“字段名: 值”。
        // 默认不指定字段时使用整个对象的字符串表示。默认业务元数据为空。
        var reader = new JsonReader(jsonResource, "product", "market", "shade");

        // get("/items") 读取文件，用 JSON Pointer 从根节点定位 items 数组，
        // 再把每个对象变成一个 Document。此调用已经返回结果，无须再调 read()。
        // 要从根节点读则用 read()。显式指定了不存在的路径会抛 IllegalArgumentException。
        return reader.get("/items");
    }
    ```

    上例输出 **两条** 文档。第一条正文有三行，依次为 `product: YSL Fusion Ink`、`market: US`、`shade: B10`。`market` 在这里进入了正文。如果还要用它做元数据过滤，需通过带 `JsonMetadataGenerator` 的构造器单独映射。缺少部分选中字段会跳过那些字段。一条记录连一个选中字段都没有时，2.1.0 会退回到整个对象的字符串表示。[JsonReader 的字段处理和 JSON Pointer 实现](https://github.com/spring-projects/spring-ai/blob/v2.1.0/spring-ai-commons/src/main/java/org/springframework/ai/reader/JsonReader.java)

    **注意**：由于读取器一般需要选定字段，因此JSON的数据导入对数据源的字段、格式要求很高。

4. `PagePdfDocumentReader`：已知证据页码时按页读取

    例如报告共有 20 页，检测结果只在物理页第 4～6 页。这里有两个独立选择：读哪几页，以及几页合成一条文档。

    ```java
    static List<Document> readPdfPages(Resource pdfResource) {
        // builder() 默认选中整份 PDF，每 1 页一条文档。上下裁边均为 0。
        var config = PdfDocumentReaderConfig.builder()
                // 限定物理页码，从 1 开始，两端均包含。这里会读第 4、5、6 页。
                // 省略则读全本。多次调用取各范围的并集。
                .addPageRange(4, 6)
                // 每页各生成一条文档。1 是默认值，这里写出来方便与上一行区分。
                .withPagesPerDocument(1)
                // build() 生成配置，还没有打开 PDF。
                .build();

        // 构造器打开资源，并用 PDFBox 解析 PDF 文件结构。
        var reader = new PagePdfDocumentReader(pdfResource, config);

        // read() 抽取选中页的文字，按上面的页数分组。没有可提取文字的单页会跳过。
        return reader.read();
    }
    ```

    如果三页都有文字，就得到 **三条** 文档，元数据中的 `page_number` 分别为 4、5、6。页码对应 PDF 文件里的实际顺序，可能与印刷在纸面上的页码不同。只有扫描图片的页，需要先做 OCR 才能得到文字。[PDF 页码范围与分组默认值](https://github.com/spring-projects/spring-ai/blob/v2.1.0/document-readers/spring-ai-pdf-document-reader/src/main/java/org/springframework/ai/reader/pdf/config/PdfDocumentReaderConfig.java#L108) · [按页提取及元数据](https://github.com/spring-projects/spring-ai/blob/v2.1.0/document-readers/spring-ai-pdf-document-reader/src/main/java/org/springframework/ai/reader/pdf/PagePdfDocumentReader.java#L94)

5. `ParagraphPdfDocumentReader`：已知资料有电子书签时按章节读取

    同一份报告也可以换一种读法。如果阅读器左侧有“包装信息”“检测结果”等可点击书签，就可以顺着书签定位相应正文。文件里即便印了一页目录，也要确认 PDF 本身有电子书签。

    ```java
    static List<Document> readPdfBookmarks(Resource pdfResource) {
        // 单参数构造器采用 PdfDocumentReaderConfig.defaultConfig()，打开 PDF 并检查书签。
        // 文件缺少书签树时，这一行就会抛 IllegalArgumentException。
        // 这个 Reader 不接受 addPageRange(...)。需要按页码选取时用上一节的 Reader。
        var reader = new ParagraphPdfDocumentReader(pdfResource);

        // read() 展开书签树，按书签指向的位置提取有文字的区段。
        // 结果带有 title、level、page_number 等元数据。产出条数取决于书签与正文。
        return reader.read();
    }
    ```

    两种 PDF 读取器回答不同的问题。问“第 4 页写了什么”，按页取最直接。问“包装信息这一节写了什么”，有可用书签时可以按节取。遇到跨页表格，还需要能识别表头、单元格和跨页关系的版面解析工具。[书签区段提取](https://github.com/spring-projects/spring-ai/blob/v2.1.0/document-readers/spring-ai-pdf-document-reader/src/main/java/org/springframework/ai/reader/pdf/ParagraphPdfDocumentReader.java#L107) · [对电子书签的检查](https://github.com/spring-projects/spring-ai/blob/v2.1.0/document-readers/spring-ai-pdf-document-reader/src/main/java/org/springframework/ai/reader/pdf/config/ParagraphManager.java#L55)



1. `TikaDocumentReader`

    一批原件里同时有 Word 和 PowerPoint 时，可以用 Tika 统一抽取文本。Spring AI 2.1.0 使用 Apache Tika 4.0.0，可以配置文本抽取的字符上限。需要精确回到表格单元格或扫描页时，可以选用保留版面结构的读取方式。 [2.1.0 Tika Reader 源码](https://github.com/spring-projects/spring-ai/blob/v2.1.0/document-readers/spring-ai-tika-document-reader/src/main/java/org/springframework/ai/reader/tika/TikaDocumentReader.java#L64)

    **构建示例**

    ```java
    var reader = new TikaDocumentReader(officeResource);
    var documents = reader.read();
    ```

1. `从 OSS 读取原件`

    1. **OSS（Object Storage Service，对象存储服务）** 是一种通过网络保存和访问文件的存储服务，常用于存放图片、视频、音频、PDF 等资料。

    2. 对象存储将文件作为一个个“对象”保存，主要包含三个基础概念：

        | 概念 | 含义 | 示例 |
        | --- | --- | --- |
        | Bucket，存储桶 | 用于组织和管理对象的容器 | 一个用于保存知识库资料的存储桶 |
        | Object，对象 | 保存的数据及其元数据，通常对应一个文件 | 一份 `Redis.pdf` 文档 |
        | Object Key，对象键 | 对象在所属存储桶内的唯一标识 | `documents/Redis.pdf` |

    3. **文件内容与业务信息通常分别保存。**

    - OSS 保存文件本身，例如 PDF、图片和视频。
    - 业务数据库保存文件名、所属用户、对象键等信息。
    - 应用根据这些信息，通过接口或访问链接获取文件。
    - 文件可以设置访问权限，拥有链接不一定代表可以公开访问。

    4. **在 RAG 知识库中，OSS 可以用于保存原始资料。** ETL 读取这些资料后，提取正文、切分、生成向量，再写入向量数据库。

    例如，用户上传一份 `Redis.pdf`：

        | 保存位置 | 保存的内容 |
        | --- | --- |
        | OSS | 原始 PDF 文件 |
        | 业务数据库 | 文件名称、所属用户、处理状态、对象键等 |
        | 向量数据库 | 从 PDF 中提取的文档切片、元数据及其向量 |

    5. OSS 中保留原始文件，可以支持后续下载、重新解析和重新构建知识库。如果 B10 切片命中后还要展示原始包装图，可以把原图对象键写到 Spring AI 2.1 的 `DocumentMetadata.CONTENT_REF.value()`（`content_ref`）。应用拿到这条记录后，再根据对象键获取图片。 [Spring AI 外部内容引用示例](https://spring.io/blog/2026/10/28/spring-ai-upsert-own-embeddings/)

    已经取得可读的原始 Markdown 地址时，可以把它交给 Spring 的 `ResourceLoader`，再复用 Markdown 读取器。

    **构建示例**

    ```java
    Resource source = resourceLoader.getResource(markdownObjectUrl);
    var config = MarkdownDocumentReaderConfig.builder().build();
    var documents = new MarkdownDocumentReader(source, config).read();
    ```

7. 从 OSS 取原件，再交给相应格式的 Reader

    对象存储把原件放在一个 **bucket（存储桶）** 中，通过 **object key（对象键）** 标识桶内文件。例如，桶是 `beauty-kb`，键是 `documents/ysl-packaging.md`，其内容就是那份原始 Markdown。业务库可以记录文件名、对象键、对象版本和处理状态，检索索引保存后面生成的切片、元数据和向量。保留原件后，修改切分策略时就可以重新抽取。

    下面假定上游已经取得**可访问的原件 HTTPS 地址**。对于私有对象，可由存储服务生成有时效的签名地址。方法同时接收稳定的对象键，便于日后回查来源。

    ```java
    static List<Document> readObjectMarkdown(String markdownObjectUrl, String markdownObjectKey) {
        // DefaultResourceLoader 是 Spring 自带的资源加载器，默认能识别 https: 等标准 URL。
        ResourceLoader loader = new DefaultResourceLoader();

        // getResource(...) 根据传入的地址创建 Resource 句柄。地址由调用方提供。
        // 此时还没有下载正文，也没有替私有对象生成访问凭证。
        Resource source = loader.getResource(markdownObjectUrl);

        // builder() 使用 Markdown 的默认分段规则。本例只额外设置一个业务字段。
        var config = MarkdownDocumentReaderConfig.builder()
                // 给每一段保存稳定对象键，用于回查原件。该业务字段默认不存在。
                .withAdditionalMetadata("source_key", markdownObjectKey)
                // build() 生成配置，不发起网络请求。
                .build();

        // read() 打开 URL 输入流，取得 Markdown 原文，再按标题等规则返回文档。
        // 签名过期或没有读取权限时，打开流会失败。对象地址须在发起请求时有效。
        return new MarkdownDocumentReader(source, config).read();
    }
    ```

    一份档案可能引用多张包装图。如果目标是让某条 B10 记录能点回对应图片，可以把**那张图的对象键**写入那条文档的 `DocumentMetadata.CONTENT_REF.value()`（即 `content_ref`）。应用取得键后再按权限读取对象。上例的 `source_key` 指向整份 Markdown 原件，能直接附给每段。图片引用要根据每段实际对应的图单独填。[Spring 的 Resource 与 URL 资源](https://docs.spring.io/spring-framework/reference/core/resources.html) · [Spring AI 对外部内容引用的示例](https://spring.io/blog/2026/10/28/spring-ai-upsert-own-embeddings/)

    在妆研项目里，实际的原件读取入口是 `storage.openVersion(job.bucket(), job.key(), job.version())`。它拿到指定版本的输入流后，交给 `KnowledgeFileReader` 处理。这与上面 HTTPS 教学示例采用的是两种获取文件的方式。[妆研项目的实际 ETL 入口](/Users/lcq/code/interview_proj/AI智能体从零实现/code/ai-agent/src/main/java/com/lcq/aiagent/kb/etl/EtlWorker.java:74)


#### 【转换（Transform）】切出可检索的证据

1. 基本介绍

    Reader 交过来一份美国历史版 YSL Fusion Ink 包装档案。用户问“B10 在外盒上怎么写”，最有用的一条证据包含 **B10 PORCELAIN、25 ml、SPF18**，还得知道它属于哪个产品、哪个市场、哪个版本。**Transform 决定一条证据包含什么，Load 决定这条证据最后保存到哪里、以后能否找回来。** 下文从同一份输入出发依次讲这两步。

    ```mermaid
    flowchart TD
        R["Reader 返回一组 Document"] --> C["清理正文，保留来源"]
        C --> S["按证据边界或 token 预算切片"]
        S --> O["可选：为每片加关键词、摘要或格式化规则"]
        S --> W["选择写入方式"]
        O --> W
        W --> F["FileDocumentWriter：导出可读样本"]
        W --> A["VectorStore.add：由库调用 EmbeddingModel，再写入"]
        W --> P["已有模型向量：与原片配对，再由支持的库 upsert"]
    ```

    代码均为 Java 21 方法，可放在同一个类中。`reader` 是上一节选好的 `DocumentReader`。用模型的例子通过参数接收配置好的 `ChatModel` 或 `EmbeddingModel`。小节标题中的框架类有固定包名，例子里的 `cleanText`、`splitSections`、`index` 等是本讲义定义的业务方法。先记住三个入口即可。[Spring AI 的 ETL 接口与模块](https://docs.spring.io/spring-ai/reference/api/etl-pipeline.html)

    ```java
    static void index(DocumentReader reader, DocumentTransformer transformer, DocumentWriter writer) {
        List<Document> documents = reader.read();                   // 接口默认委托给 get()
        List<Document> chunks = transformer.transform(documents);  // 接口默认委托给 apply(...)
        if (!chunks.isEmpty()) {
            writer.write(chunks);                                  // 接口默认委托给 accept(...)，返回 void
        }
    }
    ```

    举例说，传 `TokenTextSplitter` 和 `FileDocumentWriter`，就会得到一份磁盘上的切片文本。把 Writer 换成 `PgVectorStore`，同一个 `write(...)` 会经过 `VectorStore.accept(...) → add(...)`，触发向量计算和写库。流程中是否需要模型由实际选用的组件决定。[DocumentTransformer](https://github.com/spring-projects/spring-ai/blob/v2.1.0/spring-ai-commons/src/main/java/org/springframework/ai/document/DocumentTransformer.java) · [DocumentWriter](https://github.com/spring-projects/spring-ai/blob/v2.1.0/spring-ai-commons/src/main/java/org/springframework/ai/document/DocumentWriter.java) · [VectorStore](https://github.com/spring-projects/spring-ai/blob/v2.1.0/spring-ai-vector-store/src/main/java/org/springframework/ai/vectorstore/VectorStore.java)

2. 实现类及其来源

    Spring AI 通过 `DocumentTransformer` 接口组织文档转换。按处理目的，本节分为**数据清洗、文本切分、元数据标注与增强、内容格式化**四个环节。下表中的 Spring AI 组件以 **2.1.0** 为准，阿里扩展以官方对应的 **Spring AI Alibaba Extensions 2.1.0.1** 为准。各组件按资料需要选用。[docs.spring.io](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/document/DocumentTransformer.html?utm_source=chatgpt.com)

    - 数据清洗

        数据清洗负责去掉抽取过程中产生的干扰内容。例如，一份 PDF 每页都有相同的页眉和页脚，直接切分会让这些文字反复出现在切片里。Spring AI 为这类版面问题提供了现成的辅助类。[docs.spring.io](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/reader/ExtractedTextFormatter.html?utm_source=chatgpt.com)

        | 实现类 | 来源与角色 | 主要用途 |
        |---|---|---|
        | `ExtractedTextFormatter` | Spring AI 官方，Reader 使用的文本清洗辅助类 | 在抽取出的文本封装为 `Document` 前，合并连续空行、调整左对齐，或按指定行数删除开头、结尾的文字。适合页眉页脚位置固定的 PDF。[docs.spring.io](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/reader/ExtractedTextFormatter.html?utm_source=chatgpt.com) |

        这里要区分两个处理位置。**读取时清理版面**可以使用 `ExtractedTextFormatter`。**读取完成后，对一批 `Document` 执行统一的业务清洗**，例如过滤空记录、删除商品档案里重复的免责声明，Spring AI 2.1.0 核心 ETL 没有提供通用清洗实现类，这部分规则由业务实现 `DocumentTransformer` 承担。[docs.spring.io](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/document/DocumentTransformer.html?utm_source=chatgpt.com)

        **注意**：上面这个方法并没有实现`DocumentTransformer`接口，从名字直接看，应该称为「抽取阶段文本格式化器」，一般用在抽取阶段的Reader配置中。

    - 文本切分

        文本切分负责确定**一条可检索证据包含多少正文，以及在哪里断开**。Spring AI 官方提供按 Token 切分的实现。阿里扩展另外提供按字符分隔、按句子分组和调用云端服务切分的实现。[docs.spring.io](https://docs.spring.io/spring-ai/reference/api/etl-pipeline.html?utm_source=chatgpt.com)

        | 实现类 | 来源与角色 | 切分依据及适用场景 |
        |---|---|---|
        | `TokenTextSplitter` | Spring AI 官方，本地切分器 | 按目标 Token 数划分长文，在合适位置参考标点断开。2.1 支持相邻切片重叠。适合以模型输入长度为主要约束的资料。[docs.spring.io](https://docs.spring.io/spring-ai/reference/api/etl-pipeline.html?utm_source=chatgpt.com) |
        | `RecursiveCharacterTextSplitter` | Spring AI Alibaba Extensions，本地切分器 | 按字符长度判断一段文字是否过长，默认依次尝试空行、换行、中文标点和空格，仍然过长时再按长度截断。适合段落边界清楚的中文说明书。[阿里官方源码](https://github.com/spring-ai-alibaba/spring-ai-extensions/blob/v2.1.0.1/models/spring-ai-alibaba-dashscope/src/main/java/com/alibaba/cloud/ai/transformer/splitter/RecursiveCharacterTextSplitter.java) |
        | `SentenceSplitter` | **Alibaba Extensions**，包名 `com.alibaba.cloud.ai.transformer.splitter` | 用本地 OpenNLP **英文断句模型**找句子边界，再按 **Token 数**组块。适合英文说明书，运行时无需调用百炼。[Extensions 源码](https://github.com/spring-ai-alibaba/spring-ai-extensions/blob/v2.1.0.1/models/spring-ai-alibaba-dashscope/src/main/java/com/alibaba/cloud/ai/transformer/splitter/SentenceSplitter.java) |
        | `DashScopeDocumentTransformer` | Spring AI Alibaba Extensions，百炼云端切分适配器 | 将文档正文交给 DashScope 切分服务，再把返回的文本块转成多个 `Document`。该版本每次接收一条输入文档，适合已使用百炼文档处理服务的项目。[阿里官方源码](https://github.com/spring-ai-alibaba/spring-ai-extensions/blob/v2.1.0.1/models/spring-ai-alibaba-dashscope/src/main/java/com/alibaba/cloud/ai/dashscope/rag/DashScopeDocumentTransformer.java) |
        | `ParagraphTextSplitter` | 按原文的段落边界切分。 | 如果作者已经把“外盒说明”和“使用方法”分段写好，就可以沿用这个边界。|
        | `SentenceSplitter` | **Alibaba DataAgent**，包名 `com.alibaba.cloud.ai.dataagent.splitter` | 用**中英文标点和换行**识别句子，再按**字符长度**组块。相邻块可以保留若干句，单句过长时也会拆开。适合按标点整理中文商品说明。[DataAgent 源码](https://github.com/spring-ai-alibaba/DataAgent/blob/27e7baa85db868a7364a977031f8f705d5988f1c/data-agent-management/src/main/java/com/alibaba/cloud/ai/dataagent/splitter/SentenceSplitter.java) |
        | `SentenceTextSplitter` | 按完整句子组织切片，相邻切片可保留重叠的句子。 | “外盒色号为 B10 PORCELAIN。”这句话可以完整保留。下一句即使开始讲退款政策，也可能和它进入同一片。|
        | `SemanticTextSplitter` | 用 `EmbeddingModel` 计算相邻句子连同上下文的相似度，结合块长决定在哪里断开。 | 如果原文没有小标题，从介绍外盒色号转到讲退款政策，话题变化就可能成为切分点。**这一步在切分时就要调用嵌入模型**，模型由项目配置。  |


        **继承关系上**，前三个本地切分器都继承 Spring AI 的 `TextSplitter`。它是抽象基类，负责把切分结果组织为子文档。`DashScopeDocumentTransformer` 则直接实现 `DocumentTransformer`，切分工作由云端完成。[Spring AI `TextSplitter` API](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/transformer/splitter/TextSplitter.html) · [阿里扩展源码目录](https://github.com/spring-ai-alibaba/spring-ai-extensions/tree/v2.1.0.1/models/spring-ai-alibaba-dashscope/src/main/java/com/alibaba/cloud/ai)

        **最后三个来自alibaba的dataAgent项目**。[DataAgent 实现源码](https://github.com/spring-ai-alibaba/DataAgent/blob/main/data-agent-management/src/main/java/com/alibaba/cloud/ai/dataagent/splitter/SemanticTextSplitter.java)
    - 元数据标注与增强

        元数据有两类来源。`source_key`、产品 ID、市场和版本等**已知业务信息**，由掌握这些信息的 Reader 或业务代码写入。对于**需要根据正文生成的信息**，Spring AI 官方提供了关键词增强器和摘要增强器。[docs.spring.io](https://docs.spring.io/spring-ai/reference/api/etl-pipeline.html?utm_source=chatgpt.com)

        | 实现类 | 来源与角色 | 主要用途 |
        |---|---|---|
        | `KeywordMetadataEnricher` | Spring AI 官方，关键词增强器 | 调用 `ChatModel` 从每条文档的正文提取关键词，写入 `excerpt_keywords`。例如，一段外盒说明可以提取出产品名和色号。[docs.spring.io](https://docs.spring.io/spring-ai/reference/api/etl-pipeline.html?utm_source=chatgpt.com) |
        | `SummaryMetadataEnricher` | Spring AI 官方，摘要增强器 | 调用 `ChatModel` 为每条文档生成摘要，并可把当前、前一条或后一条文档的摘要附到切片上。相邻关系取决于输入列表的顺序。[docs.spring.io](https://docs.spring.io/spring-ai/reference/api/etl-pipeline.html?utm_source=chatgpt.com) |

        以 YSL 档案为例，整份 Markdown 共用的 `source_key` 可以在切分前标注，让子片继承。`market=US` 只应标在确实属于美国版的记录上。若希望每条包装证据分别拥有自己的关键词，再对切分结果使用 `KeywordMetadataEnricher`。[docs.spring.io](https://docs.spring.io/spring-ai/reference/api/etl-pipeline.html?utm_source=chatgpt.com)

    - 内容格式化

        内容格式化负责把**正文和选定的元数据组织成一段文本**。例如，生成嵌入文本时可以把 `market=US`、`version=historical` 与 `B10 PORCELAIN` 放在一起，同时让较长的对象存储键留在元数据里供应用回查。Spring AI 将“对一批文档应用规则”和“具体如何排版”分给两个类。[docs.spring.io](https://docs.spring.io/spring-ai/docs/current/api/org/springframework/ai/transformer/ContentFormatTransformer.html?utm_source=chatgpt.com)

        | 实现类 | 来源与角色 | 主要用途 |
        |---|---|---|
        | `ContentFormatTransformer` | Spring AI 官方，`DocumentTransformer` 实现类 | 批量为文档应用格式化规则，是这一环节接入 ETL 转换链的组件。[docs.spring.io](https://docs.spring.io/spring-ai/docs/current/api/org/springframework/ai/transformer/ContentFormatTransformer.html?utm_source=chatgpt.com) |
        | `DefaultContentFormatter` | Spring AI 官方，`ContentFormatter` 的默认实现 | 负责实际拼接文本，决定元数据项如何排列、正文放在哪里，以及用于嵌入或推理时分别排除哪些字段。[docs.spring.io](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/document/DefaultContentFormatter.html?utm_source=chatgpt.com) |

#### 【转换（Transform）】文本切分

1. 介绍范围
    Reader 已经按市场读出了商品章节。切分阶段对每一条章节文档选择断点，再把生成的片段包装为 `Document`。下面各切分器是可替换的选项。需要整章保留时可以得到一片，需要将“适用范围”和“外盒标签”分开时可以得到两片。

    | 实现类 | Java 开发包或模块 | 适合的输入 |
    |---|---|---|
    | `TokenTextSplitter` | `org.springframework.ai:spring-ai-commons:2.1.0` | 已按章节整理，需要控制 token 长度的正文 |
    | `RecursiveCharacterTextSplitter` | `com.alibaba.cloud.ai:spring-ai-alibaba-dashscope:2.1.0.1` | 有空行、换行或中文标点的正文，本地运行 |
    | `SentenceSplitter`（Extensions） | 同一 Maven 包，Java 包名 `com.alibaba.cloud.ai.transformer.splitter` | 英文句子，本地 OpenNLP 断句，按 token 组块 |
    | `DashScopeDocumentTransformer` | 同一 Maven 包，Java 包名 `com.alibaba.cloud.ai.dashscope.rag` | 百炼智能文档解析输出的 IDP JSON，调用远端切分接口 |
    | `ParagraphTextSplitter` | Alibaba DataAgent 的 `data-agent-management` 模块 | 空行分段的小节，可合并短段 |
    | `SentenceSplitter`（DataAgent） | 同一 DataAgent 模块 | 按中英文标点和换行断句，按字符组块 |
    | `SemanticTextSplitter` | 同一 DataAgent 模块 | 缺少标题、话题会变化的长文，根据嵌入向量选断点 |

    Spring AI 与 Extensions 示例使用表中的发布版本。三个 DataAgent 类的 Java 包名为 `com.alibaba.cloud.ai.dataagent.splitter`，按项目提交 `27e7baa` 的 API 说明。DataAgent 该提交使用 Spring AI 1.1.2。它的示例在含这些项目类的模块内使用。两个同名的 `SentenceSplitter` 在代码中用完整包名区分。Java 示例的 imports 汇总在末尾。[Spring AI ETL](https://docs.spring.io/spring-ai/reference/api/etl-pipeline.html) · [Extensions 源码](https://github.com/spring-ai-alibaba/spring-ai-extensions/tree/v2.1.0.1) · [DataAgent 依赖版本](https://github.com/spring-ai-alibaba/DataAgent/blob/27e7baa85db868a7364a977031f8f705d5988f1c/pom.xml)

2. **共用输入。** 下面的方法模拟 Reader 返回的一条美国章节。若已持有 Reader 的输出，可直接使用其中对应的文档。这个对象也用于后面检查关键词、相邻摘要和嵌入视图。

    ```java
    static Document usSection() {
        // builder() 开始构造一条 Spring AI 文档。当前还没有切片。
        return Document.builder()
                // id(...) 指定父文档 ID。省略时由默认 ID 生成器生成。
                .id("us-packaging")
                // text(...) 设置正文。两个换行符保留原文的段落边界。
                .text("适用范围：美国历史版 YSL Fusion Ink。\n\n"
                        + "外盒标签：B10 PORCELAIN · 25 ml · SPF18。")
                // metadata(key, value) 每次写一个字段。以下三个业务键均无框架默认值。
                .metadata("source_key", "documents/ysl-packaging.md")
                .metadata("market", "US")
                .metadata("version", "historical")
                // build() 返回一条 Document；这里不调用模型。
                .build();
    }
    ```

1. **`TokenTextSplitter` 按 token 预算切。** 只想采用框架默认值时，完整调用为 `TokenTextSplitter.builder().build().split(section)`。下面展开常用配置。方法接收一批文本章节，返回各章节的子片，`EncodingType` 的包名为 `com.knuddels.jtokkit.api`。

    ```java
    static List<Document> splitByToken(List<Document> sections) {
        // builder() 创建设置窗口和分词规则的 Builder，此时还没有读取 sections。
        var splitter = TokenTextSplitter.builder()
                // withEncodingType(...) 选择本地 token 编码。默认 CL100K_BASE。
                .withEncodingType(EncodingType.CL100K_BASE)
                // withChunkSize(...) 设置目标窗口，单位 token，默认 800，必须 > 0。
                .withChunkSize(400)
                // withChunkOverlap(...) 设置相邻窗口最多重叠的 token 数。2.1 新增，默认 0。
                // 取值满足 0 <= overlap < chunkSize；这里的 40 只作用于同一父文档。
                .withChunkOverlap(40)
                // withPunctuationMarks(...) 替换整组候选标点。默认是英文 . ? ! 和换行。
                // 此处保留默认项，并加入中文句末标点。
                .withPunctuationMarks(List.of('.', '?', '!', '\n', '。', '？', '！'))
                // withMinChunkSizeChars(...) 默认 350，单位是字符索引。
                // 后面还有正文且候选标点索引大于此值时，才考虑提前在标点后收尾。
                .withMinChunkSizeChars(100)
                // withMinChunkLengthToEmbed(...) 默认 5，单位是 Java String 长度。
                // 处理后长度必须严格大于该值才输出。设 0 可保留单独的短色号 B10。
                .withMinChunkLengthToEmbed(0)
                // withKeepSeparator(...) 默认 true，保留片内换行；false 会把平台换行换成空格。
                .withKeepSeparator(true)
                // withMaxNumChunks(...) 默认 10_000，限制主切分循环次数。
                // 达限后如有剩余正文，源码仍可能把它作为一个尾片追加。
                .withMaxNumChunks(10_000)
                // build() 校验参数并创建本地切分器，此时未处理文档。
                .build();

        // split(List<Document>) 逐条处理父文档并返回 List<Document>。
        // 单条可用 split(Document)；作为 DocumentTransformer 时可用 transform(sections)。
        return splitter.split(sections);
    }
    ```

    对 `splitByToken(List.of(usSection()))`，两个短段合起来也不足 400 token，结果是**一片**。要实际看到重叠，将窗口改为 4、重叠改为 1、最短保留长度设为 0。输入 `one two three four five six seven eight`，输出依次是 `one two three four`、`four five six seven`、`seven eight`。窗口按 token 计数，标点阈值和短片过滤按字符计数。[TokenTextSplitter 2.1.0](https://github.com/spring-projects/spring-ai/blob/v2.1.0/spring-ai-commons/src/main/java/org/springframework/ai/transformer/splitter/TokenTextSplitter.java)

    使用 Spring AI 2.1.0 的 `TextSplitter` 基类构造子片时，每片获得新的 ID、父文档元数据、`parent_document_id`、零起始的 `chunk_index` 和同一父文档的 `total_chunks`。默认还会复制父文档的格式化器，可用 `setCopyContentFormatter(false)` 关闭。下文对自行构造子文档的实现单独说明。[TextSplitter 2.1.0](https://github.com/spring-projects/spring-ai/blob/v2.1.0/spring-ai-commons/src/main/java/org/springframework/ai/transformer/splitter/TextSplitter.java)

2. **`RecursiveCharacterTextSplitter` 按分隔符和字符长度切。** 适合正文已有空行或明确标点、又希望限制片长的资料。其长度单位为 Java `String.length()` 的 UTF-16 代码单元。

    ```java
    static List<Document> splitByCharacters(List<Document> sections) {
        // 单参数构造器设置片长上限，必须为正整数。无参构造器默认 1024。
        // 此处取 40，让两个短段各自放得下。单参数构造器采用默认分隔符。
        var splitter = new RecursiveCharacterTextSplitter(40);

        // transform 委托给 apply，逐条读取正文，在本地按分隔符递归切分。
        // 返回 List<Document>，每个子片有自己的 ID、父 ID 和片序。
        return splitter.transform(sections);
    }
    ```

    默认分隔符按顺序为 `\n\n`、`\n`、`。`、`！`、`？`、`；`、`，`、空格。长度已合适的文本原样保留。使用某个分隔符断开后，该分隔符会从结果中消失，已经合适的短段直接输出。要自定顺序，可用双参数构造器 `new RecursiveCharacterTextSplitter(40, new String[]{"\n\n", "\n"})`。传入的数组整体替换默认列表，元素按 Java 正则表达式解释。上面的美国章节第一个空行正好分开“适用范围”和“外盒标签”，实测得到两片。[递归字符切分器源码](https://github.com/spring-ai-alibaba/spring-ai-extensions/blob/v2.1.0.1/models/spring-ai-alibaba-dashscope/src/main/java/com/alibaba/cloud/ai/transformer/splitter/RecursiveCharacterTextSplitter.java)

3. **Extensions 的 `SentenceSplitter` 按英文句子组块。** 适合英文说明书。假设 Reader 返回的某条正文是 `The carton reads B10 PORCELAIN. The bottle contains 25 ml.`。

    ```java
    static List<Document> splitEnglishSentences(List<Document> englishSections) {
        // 参数为每片目标 token 数，无参默认 1024。本例用 10 展示句子分组。
        // 构造时载入 JAR 内的 OpenNLP 英文断句模型，计数采用 CL100K_BASE 编码。
        var splitter = new com.alibaba.cloud.ai.transformer.splitter.SentenceSplitter(10);

        // transform 委托给 apply，在 JVM 中先断句，再按 token 预算依次组块。
        // 返回带父文档元数据和片序的子文档列表。单个超长句可能超过预算。
        return splitter.transform(englishSections);
    }
    ```

    示例输出两片，第一片是外盒色号句，第二片是容量句。把预算改为 400，两句会合为一片。该版本拼接两句时直接追加句子文字，中间不会自动补空格。[英文断句器源码](https://github.com/spring-ai-alibaba/spring-ai-extensions/blob/v2.1.0.1/models/spring-ai-alibaba-dashscope/src/main/java/com/alibaba/cloud/ai/transformer/splitter/SentenceSplitter.java)

4. **`DashScopeDocumentTransformer` 将一条文档交给百炼切分。** 该适配器调用百炼的智能文档解析切分接口。输入 `idpDocument.getText()` 应为百炼智能文档解析所得的 IDP JSON 文本。下面的 `apiKey` 由调用方提供，可将构建好的 `DashScopeApi` 作为 Bean 复用。

    ```java
    static DashScopeApi createDashScopeApi(String apiKey) {
        return DashScopeApi.builder()      // 创建客户端构建器，默认地址为 https://dashscope.aliyuncs.com
                .apiKey(apiKey)            // 百炼 API Key，必填，无默认值
                .build();                  // 创建 HTTP 客户端，此处尚未发送文档
    }

    static List<Document> splitWithDashScope(Document idpDocument, DashScopeApi api) {
        var options = DashScopeDocumentTransformerOptions.builder() // 新建带 SDK 默认值的配置
                .chunkSize(500)            // 切片目标长度，单位为字符。SDK 默认 500
                .overlapSize(100)          // 相邻片冗余长度，单位为字符。SDK 默认 100
                .fileType("idp")           // 输入格式，默认 idp，对应智能文档解析结果
                .language("cn")            // 分词语言，默认 cn
                .build();                  // 返回配置对象。省略 separator(...) 会保留默认分句标识

        // 构造器绑定客户端和上述配置；单参数构造器 new DashScopeDocumentTransformer(api)
        // 自动创建默认 options，省略全部设置时仍向服务发送 SDK 的默认值。
        var transformer = new DashScopeDocumentTransformer(api, options);

        // List.of 将一条输入包成列表。该版本每次调用要求恰好一条输入。
        // transform → apply → api.documentSplit：此时才 POST IDP 正文及切分参数。
        return transformer.transform(List.of(idpDocument));
    }
    ```

    已从上游获得 IDP 解析结果字符串 `idpJson` 时，可完整调用 `splitWithDashScope(new Document(idpJson), createDashScopeApi(apiKey))`。其中 `new Document(idpJson)` 把解析结果作为请求正文。

    自定义分句符用 `separator(String)`，Java 默认值的字符串字面量为 `"|,|，|。|？|！|\\n|\\\\?|\\\\!"`。子片数取决于服务响应，正文取每个块的 `content`，ID 由“输入 ID + 下划线 + 服务块 ID”组成，并复制输入元数据。子片的构造由这个适配器完成。SDK 会主动发送重叠值 100。服务 API 表中“请求省略 overlap_size”的默认值为 50。以上云端步骤依据发布源码和服务接口核对，未发送线上请求。[适配器源码](https://github.com/spring-ai-alibaba/spring-ai-extensions/blob/v2.1.0.1/models/spring-ai-alibaba-dashscope/src/main/java/com/alibaba/cloud/ai/dashscope/rag/DashScopeDocumentTransformer.java) · [Java 配置默认值](https://github.com/spring-ai-alibaba/spring-ai-extensions/blob/v2.1.0.1/models/spring-ai-alibaba-dashscope/src/main/java/com/alibaba/cloud/ai/dashscope/rag/DashScopeDocumentTransformerOptions.java) · [百炼切分 API 输入、输出和计量单位](https://help.aliyun.com/zh/model-studio/document-segmentation-api)

    **DataAgent 的三个 Java 切分器。** 类在 `com.alibaba.cloud.ai.dataagent.splitter` 包，仓库模块为 `data-agent-management`。固定提交使用 Spring AI 1.1.2。下列示例直接使用该提交的类。注释中的“构建器默认”指手工调用 `builder()` 取得的值，“项目配置默认”指 DataAgent 创建 Spring Bean 时传入的值。长度按 Java `String.length()` 计量。[模块依赖](https://github.com/spring-ai-alibaba/DataAgent/blob/27e7baa85db868a7364a977031f8f705d5988f1c/pom.xml#L38) · [项目配置默认值](https://github.com/spring-ai-alibaba/DataAgent/blob/27e7baa85db868a7364a977031f8f705d5988f1c/data-agent-management/src/main/java/com/alibaba/cloud/ai/dataagent/properties/DataAgentProperties.java#L95) · [切分器 Bean 的创建过程](https://github.com/spring-ai-alibaba/DataAgent/blob/27e7baa85db868a7364a977031f8f705d5988f1c/data-agent-management/src/main/java/com/alibaba/cloud/ai/dataagent/config/DataAgentConfiguration.java#L546)

5. **DataAgent 的 `ParagraphTextSplitter` 按自然段组块。** 先按空行识别自然段，多个短段可装入同一片。较长的段落会先按句拆，超长单句再按字符截断。

    ```java
    static List<Document> splitByParagraph(List<Document> documents) {
        // builder() 创建手工配置的构建器，此处不会读取项目的 Spring Bean 配置。
        var splitter = com.alibaba.cloud.ai.dataagent.splitter.ParagraphTextSplitter.builder()
                // chunkSize 是目标字符数。手工构建器初始值为 0，手工调用时请显式给正数，否则非空输入的按长度拆分可能无法推进。
                // DataAgent 项目配置默认 1000。这里用 40，便于观察两个短段的分界。
                .chunkSize(40)
                // 取上一片末尾多少字符作为下一片开头。构建器默认 0，项目配置默认 200。
                // 优先对齐段落边界，实际重叠可能更短。设为 0 关闭重叠。
                .paragraphOverlapChars(0)
                .build();                      // 构建本地切分器，此时未读取正文。
        return splitter.transform(documents);  // 调用 apply，逐文档识别段落、组块，返回子文档。
    }
    ```

    如果两段分别是“适用范围：美国历史版 YSL Fusion Ink。”和“外盒标签：B10 PORCELAIN · 25 ml · SPF18。”，阈值 40、重叠 0 时输出两片。将阈值改为 80，两个短段会合并为一片。段落切分器通过基类为子片补充父 ID、片序和总片数。[段落切分源码](https://github.com/spring-ai-alibaba/DataAgent/blob/27e7baa85db868a7364a977031f8f705d5988f1c/data-agent-management/src/main/java/com/alibaba/cloud/ai/dataagent/splitter/ParagraphTextSplitter.java)

6. **DataAgent 的 `SentenceSplitter` 按中英文句子组块。** DataAgent 的实现使用中英文标点及换行在本地断句，再按字符数把句子组块。下面保留完整 Java 包名，方便与 Extensions 的同名类对照。

    ```java
    static List<Document> splitBySentence(List<Document> documents) {
        // builder() 创建本地按句切分器的构建器。
        var splitter = com.alibaba.cloud.ai.dataagent.splitter.SentenceSplitter.builder()
                // 组块目标，按字符数计。默认 1000；传入非正数时回退到 1000。
                .withChunkSize(40)
                // 相邻片尝试重复的句数。默认 1，0 关闭，负数回退到 1。
                // 上一片的句数大于这个值时，才保留末尾指定数量的句子。
                .withSentenceOverlap(1)
                .build();                      // 构建切分器并确定有效参数，没有模型调用。
        return splitter.transform(documents);  // 调用本类重写的 apply，逐条断句并生成子文档。
    }
    ```

    单句本身超过目标长度时仍会拆开。开启重叠后，结果可能超过目标字符数。该类自行复制原始元数据，并写入 `chunk_index`（每条父文档从 0 开始）、`chunk_size`（实际字符数）和 `splitter_type=sentence`。若还要按父 ID 回查，可在切分前把父 ID 记入来源元数据，再由该实现复制给子片。[DataAgent 句子切分源码](https://github.com/spring-ai-alibaba/DataAgent/blob/27e7baa85db868a7364a977031f8f705d5988f1c/data-agent-management/src/main/java/com/alibaba/cloud/ai/dataagent/splitter/SentenceSplitter.java)

7. **DataAgent 的 `SemanticTextSplitter` 按语义和长度选择断点。** 如果说明书在同一节中连续讲外盒、色号、退换货，按句子长度组块可能混入不同话题。语义切分器另外比较相邻句子窗口的相似度。

    ```java
    static List<Document> splitByMeaning(List<Document> documents, EmbeddingModel model) {
        // builder() 只创建构建器，下面显式给出模型、块长和相似度阈值。
        var splitter = com.alibaba.cloud.ai.dataagent.splitter.SemanticTextSplitter.builder()
                // 多句语义比较用的嵌入模型，由调用方提供，构建器默认 null。
                .embeddingModel(model)
                // 当前片达到此字符数，才允许因话题变化切开。构建器默认 0，项目配置默认 200。
                .minChunkSize(200)
                // 再加一句会超过此上限时另起一片，超长单句按字符截断。手工构建器默认 0，
                // 必须显式给正数；项目配置默认 1000。
                .maxChunkSize(1000)
                // 相邻窗口余弦相似度严格低于此值且满足最小长度时断开。
                // 构建器默认 0.0，项目配置默认 0.5。其他条件相同时，调高阈值更容易切开。
                .similarityThreshold(0.5)
                // 每次嵌入请求最多放入多少个句子窗口。构建器默认 10，须使用正数。
                .embeddingBatchSize(10)
                .build();                      // 只保存配置。到这一步没有请求模型。
        return splitter.transform(documents);  // 逐文档断句，多句时计算窗口向量，再返回子文档。
    }
    ```

    每个窗口取“上一句＋本句＋下一句”，首尾只取实际存在的句子。模型在 `transform(...)` 中按批计算向量，用余弦相似度判断断点。只识别出一句时直接按最大长度处理，跳过模型。上面两段总长度不足 200，使用示例参数时，即使识别为多句并算出了向量，也会合成一片。超长文本则可能先触发长度条件。此处返回切分后的 `Document`，窗口向量只用于选断点。[DataAgent 语义切分源码](https://github.com/spring-ai-alibaba/DataAgent/blob/27e7baa85db868a7364a977031f8f705d5988f1c/data-agent-management/src/main/java/com/alibaba/cloud/ai/dataagent/splitter/SemanticTextSplitter.java)

#### 【转换（Transform）】元数据标注与增强

1. 简介

    外盒片的原文是“外盒标签：B10 PORCELAIN · 25 ml · SPF18。”。要确定它属于美国历史版，读取已知的章节信息。要给它生成关键词、补上前一片的摘要，则在切分后调用模型增强器。

    | 操作 | Java 开发包 | 本例结果 |
    |---|---|---|
    | 已知业务标注 | `org.springframework.ai:spring-ai-commons` | 父文档带 `source_key`、`market=US`、`version=historical`，默认由 Spring 切分基类传给子片 |
    | `KeywordMetadataEnricher` | `org.springframework.ai:spring-ai-model` | 每片增加 `excerpt_keywords` |
    | `SummaryMetadataEnricher` | `org.springframework.ai:spring-ai-model` | 按配置增加当前、前一条或后一条的摘要 |

1. **标注已知字段。** `usSection()` 在创建文档时已经写了这三个字段。如果拿到的是 Reader 已经创建好的美国章节，等价的写法如下。在切分前调用一次即可。市场只标在已确认属于美国版的章节上。

    ```java
    static void markUsSection(Document section, String sourceKey) {
        // getMetadata() 取得当前文档可修改的元数据映射。
        var metadata = section.getMetadata();
        // put(key, value) 新增或覆盖同名键；这三个业务字段均无框架默认值。
        metadata.put("source_key", sourceKey);    // 调用方提供，例如 documents/ysl-packaging.md
        metadata.put("market", "US");             // 该节的适用市场
        metadata.put("version", "historical");    // 该节的商品版本
    }
    ```

2. **`KeywordMetadataEnricher` 为每片提取关键词。** 输入使用上一节 `splitByCharacters(List.of(usSection()))` 返回的两个切片。

    ```java
    static List<Document> addKeywords(List<Document> chunks, ChatModel chatModel) {
        // builder(chatModel) 创建构建器。模型必填，由应用配置。
        var enricher = KeywordMetadataEnricher.builder(chatModel)
                // keywordCount(n) 要求默认提示词生成 n 个关键词，以逗号分隔，n 必须 >= 1。
                // 数量没有可用默认值。数量和自定义模板都省略时，build() 将抛出异常。
                .keywordCount(3)
                // build() 选用内置模板并创建增强器。到这里还未调用模型。
                .build();

        // transform → apply：逐片读取 getText()，填入 {context_str}，每片调用一次 ChatModel。
        // 把模型返回的非 null 文本写入 excerpt_keywords；返回传入的同一列表。
        return enricher.transform(chunks);
    }
    ```

    如果输出要优先保留外盒上的原文，可把要求写进自定义提示词。下面是这条分支的完整调用。

    ```java
    static List<Document> addLabelKeywords(List<Document> chunks, ChatModel chatModel) {
        // PromptTemplate 接收调用方编写的模板。执行时 {context_str} 会被当前片正文替换。
        var template = new PromptTemplate(
                "从原文提取三个关键词，保留色号的原始拼写，用逗号分隔。原文：{context_str}");
        return KeywordMetadataEnricher.builder(chatModel)   // 必填，绑定 ChatModel
                .keywordsTemplate(template)                // 默认未设置；一旦填写就使用该模板
                .build()                                   // 数量要求现在来自模板，keywordCount 将被忽略
                .transform(chunks);                        // 执行提取，结果仍写入 excerpt_keywords
    }
    ```

    **输出。** 两片仍是两条原始证据。对于外盒片，`getText()` 仍然返回标签原文，`getMetadata().get("excerpt_keywords")` 可取到模型生成的字符串，例如“外盒标签、B10 PORCELAIN、SPF18”。具体措辞和数量受模型输出影响。[关键词增强器源码](https://github.com/spring-projects/spring-ai/blob/v2.1.0/spring-ai-model/src/main/java/org/springframework/ai/model/transformer/KeywordMetadataEnricher.java)

3. **`SummaryMetadataEnricher` 生成摘要，并按需借用相邻片摘要。** 输入为一个章节内按原文顺序排列的切片。第一片写适用范围，第二片写外盒标签。

    ```java
    static List<Document> addSummaries(List<Document> oneSection, ChatModel chatModel) {
        // List.of(...) 选择要写的摘要类型。传空列表时，构造器回退为 CURRENT。
        var types = List.of(SummaryType.CURRENT, SummaryType.PREVIOUS);

        // 四个参数依次是模型、要写的类型、摘要提示词字符串、传给摘要模型的文本视图。
        var enricher = new SummaryMetadataEnricher(
                chatModel,                                      // 必填，已配置的 ChatModel
                types,                                          // 本例要本片和前片摘要
                SummaryMetadataEnricher.DEFAULT_SUMMARY_EXTRACT_TEMPLATE,
                                                                // 内置模板，{context_str} 放入本片文本
                MetadataMode.NONE);                             // 本例让模型只读取正文视图
        // 两参数写法 new SummaryMetadataEnricher(chatModel, types) 自动使用内置模板和 ALL 视图。
        // 默认 ALL 会带入已有元数据；刚生成的关键词也可能进入摘要提示。

        // transform → apply：先按输入顺序，各片各生成一份摘要，再按 types 写回。
        return enricher.transform(oneSection);
    }
    ```

    | 摘要类型 | 写入键 | 本例中从哪里取值 |
    |---|---|---|
    | `CURRENT` | `section_summary` | 各片自己的摘要 |
    | `PREVIOUS` | `prev_section_summary` | 第二片借用第一片的“适用范围”摘要。第一片没有前片 |
    | `NEXT` | `next_section_summary` | 如果额外启用，第一片借用第二片的“外盒标签”摘要。第二片没有后片 |

    **输出。** 两片一共生成两份摘要，借用已有摘要无需再次调用模型。前后关系按本次传给 `transform(...)` 的列表判定。即使有 `parent_document_id`，增强器也不会先替调用方分组。下面的整条链按父章节分别执行。[摘要增强器源码](https://github.com/spring-projects/spring-ai/blob/v2.1.0/spring-ai-model/src/main/java/org/springframework/ai/model/transformer/SummaryMetadataEnricher.java)

#### 【转换（Transform）】内容格式化

1. 简介

    同一片“外盒标签”可以有不同的文本视图。计算嵌入时希望带上市场和版本，向用户展示出处时则要取回原件路径。以下两个组件都在 `org.springframework.ai:spring-ai-commons`。

    | 实现类 | 接口 | 职责 |
    |---|---|---|
    | `DefaultContentFormatter` | `ContentFormatter` | 定义字段如何排版，以及哪些字段从嵌入、推理视图排除 |
    | `ContentFormatTransformer` | `DocumentTransformer` | 把规则应用到一批文档，使它们可按指定视图输出 |

1. **配置排除键，再应用到整批切片。** 下面接收已经完成增强的两片。

    ```java
    static List<Document> applyViews(List<Document> enriched) {
        // builder() 创建规则构建器。EMBED 和 INFERENCE 的排除键默认均为空。
        var formatter = DefaultContentFormatter.builder()
                // 可变参数重载逐个追加键。EMBED 保留市场、版本和增强字段，略去内部定位字段。
                .withExcludedEmbedMetadataKeys("source_key", "parent_document_id", "chunk_index", "total_chunks")
                // INFERENCE 独立配置。此例只排除片序及父 ID，保留 source_key 供提示使用。
                .withExcludedInferenceMetadataKeys("parent_document_id", "chunk_index", "total_chunks")
                // build() 返回 ContentFormatter 规则，此时还没有拼出任何一片的文本。
                .build();

        // 单参数构造器接收规则。已有格式化器和新规则均为 DefaultContentFormatter 时，
        // 默认合并两套排除键，沿用文档已有模板。这里只配置排除键，符合该行为。
        var transformer = new ContentFormatTransformer(formatter);
        // transform → apply：逐个更新文档使用的格式化器，返回原列表；此时不调用模型。
        return transformer.transform(enriched);
    }
    ```

2. **读取视图，或为一条文档指定完整排版。** 只想查看批量设置后的嵌入文本，调用 `box.getFormattedContent(MetadataMode.EMBED)` 即可。需要精确指定分隔符和正文模板时，可以直接传入整套规则。

    ```java
    static String formatLabel(Document box) {
        var formatter = DefaultContentFormatter.builder()           // 建立独立规则
                // 单个元数据项的格式。默认 "{key}: {value}"，这里把冒号换成等号。
                .withMetadataTemplate("{key}={value}")
                // 各元数据项的分隔符。默认 System.lineSeparator()，这里改为竖线。
                .withMetadataSeparator(" | ")
                // 整段文字的模板。默认 "{metadata_string}\n\n{content}"。
                // 这里将原文排在前面，元数据放在下一行。
                .withTextTemplate("{content}\n{metadata_string}")
                // EMBED 默认不排除任何键；这里排除四个回查或内部定位键。
                .withExcludedEmbedMetadataKeys("source_key", "parent_document_id", "chunk_index", "total_chunks")
                .build();                                           // 构造这套完整规则
        // setContentFormatter(...) 把整套规则绑定到这条文档。新 Document 原有默认格式化器。
        box.setContentFormatter(formatter);
        // getFormattedContent(...) 在读取时才实际拼接字符串。不会发起模型调用。
        return box.getFormattedContent(MetadataMode.EMBED);
    }
    ```

    只想临时预览这种排版时，也可以调用 `box.getFormattedContent(formatter, MetadataMode.EMBED)`。无参 `getFormattedContent()` 默认使用 `ALL`。单参数 `new ContentFormatTransformer(formatter)` 的第二个构造参数 `disableTemplateRewrite` 默认为 `false`。新旧都为默认格式化器时，传 `true` 会将正文总模板回退到框架默认值，字段模板和分隔符仍沿用文档原有设置。要完整采用上例的自定义模板，可以使用上面的单文档设置方式。[默认格式化器](https://github.com/spring-projects/spring-ai/blob/v2.1.0/spring-ai-commons/src/main/java/org/springframework/ai/document/DefaultContentFormatter.java) · [批量格式化逻辑](https://github.com/spring-projects/spring-ai/blob/v2.1.0/spring-ai-commons/src/main/java/org/springframework/ai/transformer/ContentFormatTransformer.java)

    | 读取方式 | 得到什么 |
    |---|---|
    | `box.getText()` | 外盒原文，适合逐字引用 |
    | `box.getMetadata().get("source_key")` | 原件路径，缺键时得到 `null`，与文本视图的排除设置无关 |
    | `box.getFormattedContent(MetadataMode.EMBED)` | 嵌入视图，应用 EMBED 排除键 |
    | `box.getFormattedContent(MetadataMode.INFERENCE)` | 推理视图，应用 INFERENCE 排除键 |
    | `box.getFormattedContent(MetadataMode.ALL)`、`NONE` | 前者带全部元数据，后者不拼元数据。使用默认总模板时，`NONE` 的字符串仍可能带开头的两个换行 |

3. **将切分、增强和格式化接成一次调用。** 以下方法接收一个已配置的 `DocumentReader` 和 `ChatModel`。假设 Reader 已按市场和章节分好父文档，各父文档已带上自己的来源、市场和版本。对每个章节分别执行整条链，可确保相邻摘要的范围始终在该章内。

    ```java
    static List<Document> transformSections(DocumentReader reader, ChatModel chatModel) {
        // new ...(40) 将本地字符预算设为 40；无参默认 1024。这里用短预算拆开示例两段。
        DocumentTransformer splitter = new RecursiveCharacterTextSplitter(40);

        // builder(chatModel) 绑定必填模型；keywordCount(3) 要求每片三个词。
        // 采用内置提示词时数量必填且须 >= 1；build() 只创建增强器。
        var keywords = KeywordMetadataEnricher.builder(chatModel)
                .keywordCount(3)
                .build();

        // 选择本片及前片摘要，List.of(...) 的顺序不影响类型选择。
        // 四参构造显式使用内置模板和 NONE 视图；二参构造默认 ALL。
        var summaries = new SummaryMetadataEnricher(chatModel,
                List.of(SummaryType.CURRENT, SummaryType.PREVIOUS),
                SummaryMetadataEnricher.DEFAULT_SUMMARY_EXTRACT_TEMPLATE, MetadataMode.NONE);

        // builder() 默认两套排除键都为空，各 with... 只配置相应的文本视图。
        var formatter = DefaultContentFormatter.builder()
                .withExcludedEmbedMetadataKeys("source_key", "parent_document_id",
                        "chunk_index", "total_chunks")           // 嵌入视图隐藏出处键和内部编号
                .withExcludedInferenceMetadataKeys("parent_document_id",
                        "chunk_index", "total_chunks")           // 推理视图保留出处键
                .build();                                       // 得到规则，尚未拼接正文
        var views = new ContentFormatTransformer(formatter);     // 准备批量应用规则

        // andThen(...) 只编排顺序，返回 JDK Function<List<Document>, List<Document>>。
        var pipeline = splitter.andThen(keywords)                // 新建子片，再给每片提关键词
                .andThen(summaries)                             // 在同一章内生成及分配摘要
                .andThen(views);                                // 给最后的切片应用格式规则

        // read() 是 Reader 的读取入口，返回一批章节。每章作为独立批次进入同一条链。
        List<Document> sections = reader.read();
        var result = new ArrayList<Document>();
        for (Document section : sections) {
            // List.of(section) 把本章包装为一条输入；apply(...) 才真正执行上述四个组件。
            // addAll(...) 把本章可能产生的多片按顺序收进最终结果。
            result.addAll(pipeline.apply(List.of(section)));
        }
        return result;
    }
    ```

1. **调用并查看结果。** 方法接收应用中配置好的 `ChatModel`。这里用一条固定的美国章节提供 Reader 输入，便于复现输出位置。

    ```java
    static void inspectUsBox(ChatModel chatModel) {
        // DocumentReader 的 get()/read() 在本例返回恰好一条父文档。
        DocumentReader reader = () -> List.of(usSection());
        // 执行完整链。一个父章节生成两片，两次关键词生成、两次摘要生成。
        List<Document> documents = transformSections(reader, chatModel);
        // 这一份固定输入的第 0 片是“适用范围”，第 1 片是“外盒标签”。
        Document box = documents.get(1);
        System.out.println(box.getText());                                // 原文，适合引用
        System.out.println(box.getFormattedContent(MetadataMode.EMBED));  // 实际拼出的嵌入文本
        System.out.println(box.getMetadata().get("source_key"));          // 回查原件，缺键返回 null
    }
    ```

    | 用本例检查 | 可核对的结果 |
    |---|---|
    | `box.getText()` | `外盒标签：B10 PORCELAIN · 25 ml · SPF18。` |
    | `box.getMetadata().get("parent_document_id")`、`get("chunk_index")`、`get("total_chunks")` | `us-packaging`、`1`、`2` |
    | `getFormattedContent(MetadataMode.EMBED)` | 含市场、版本、关键词、本片和前片摘要、正文。排除了对象键和上述三个内部字段。多个元数据字段的显示顺序不作约定。 |
    | `box.getMetadata().get("source_key")` | `documents/ysl-packaging.md` |

    **示例中的类型。** 以下为 Spring AI 2.1.0 主链和本地切分示例的主要导入。DataAgent 的同名类已在其方法内写出全名，使用对应的项目依赖。

    ```java
    import java.util.ArrayList;
    import java.util.List;
    import com.knuddels.jtokkit.api.EncodingType;
    import org.springframework.ai.chat.model.ChatModel;
    import org.springframework.ai.chat.prompt.PromptTemplate;
    import org.springframework.ai.document.DefaultContentFormatter;
    import org.springframework.ai.document.Document;
    import org.springframework.ai.document.DocumentReader;
    import org.springframework.ai.document.DocumentTransformer;
    import org.springframework.ai.document.MetadataMode;
    import org.springframework.ai.embedding.EmbeddingModel;
    import org.springframework.ai.model.transformer.KeywordMetadataEnricher;
    import org.springframework.ai.model.transformer.SummaryMetadataEnricher;
    import org.springframework.ai.model.transformer.SummaryMetadataEnricher.SummaryType;
    import org.springframework.ai.transformer.ContentFormatTransformer;
    import org.springframework.ai.transformer.splitter.TokenTextSplitter;
    import com.alibaba.cloud.ai.transformer.splitter.RecursiveCharacterTextSplitter;
    import com.alibaba.cloud.ai.dashscope.api.DashScopeApi;
    import com.alibaba.cloud.ai.dashscope.rag.DashScopeDocumentTransformer;
    import com.alibaba.cloud.ai.dashscope.rag.DashScopeDocumentTransformerOptions;
    ```

    **示例验证。** 使用 Java 21 运行了 Spring AI 2.1.0 主链和 Extensions 的两个本地切分器。三个 DataAgent 方法使用固定提交的实现及 Spring AI 1.1.2 验证。聊天模型和嵌入模型使用固定响应检查调用过程、切片数和元数据。百炼示例核对了 SDK 和 API 的输入约定，未发送线上请求。



#### 【加载（Load）】从文档切片写到目标存储

美国历史版 YSL Fusion Ink 的包装说明已经切成了两条证据。一条写适用范围，另一条写“外盒标签：B10 PORCELAIN · 25 ml · SPF18。”。T 阶段返回这些切片时，它们还是 JVM 里的对象。要让后续请求也能查到外盒原文，L 阶段把切片交给写入器。本文的项目主线是把正文、元数据和向量写到 PostgreSQL，原始 Markdown 继续保存在对象存储。

1. **接口与输入输出**

    | 业务动作 | 接口与入口 | 输入 → 输出 |
    |---|---|---|
    | E 阶段读取资料 | `DocumentReader.read()`，默认委托给 `get()` | Reader 绑定的文件或业务数据源 → `List<Document>` |
    | L 阶段写入结果 | `DocumentWriter.write(chunks)`，默认委托给 `accept(chunks)` | `List<Document>` → `void`。结果保存在写入目标中 |
    | 入库后查回证据 | `VectorStoreRetriever.similaritySearch(request)` | 问题与查询条件 → 命中的 `List<Document>` |

    `DocumentWriter` 继承 Java 的 `Consumer<List<Document>>`。`VectorStore` 同时继承 `DocumentWriter` 与 `VectorStoreRetriever`（接口支持多继承），所以同一个 `PgVectorStore` 对象可以在导入任务中负责写入，在问答请求中负责检索。文件写入器只需实现写入接口。[ETL 接口](https://docs.spring.io/spring-ai/reference/api/etl-pipeline.html#_etl_interfaces) · [VectorStore 2.1 API](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/vectorstore/VectorStore.html)

2. **按写入目标选组件**

    Spring AI 使用 **2.1.0**，Spring AI Alibaba Extensions 使用 **2.1.0.1**。表中的开发包写的是 Maven `artifactId`。Spring AI 的 `groupId` 为 `org.springframework.ai`，阿里扩展为 `com.alibaba.cloud.ai`，LangChain4j 为 `dev.langchain4j`。一次普通导入选一个索引后端，需要人工检查时再额外导出文本。[Spring AI Alibaba 版本对应关系](https://www.java2ai.com/en/docs/versions/)

    | 来源 | 实现类或入口 | 开发包 | 适合的输入和目标 |
    |---|---|---|---|
    | Spring AI | **`FileDocumentWriter`** | `spring-ai-commons` | 已切好的文档 → 人可阅读的文本文件 |
    | Spring AI | **`SimpleVectorStore`** | `spring-ai-vector-store` | 已切好的文档 → 内存索引，可另存 JSON 快照 |
    | Spring AI | **`PgVectorStore`** | `spring-ai-pgvector-store` | 已切好的文档或已有向量 → PostgreSQL/pgvector |
    | Spring AI | `ElasticsearchVectorStore` | `spring-ai-elasticsearch-store` | 已切好的文档 → Elasticsearch 索引 |
    | Spring AI | `RedisVectorStore` | `spring-ai-redis-store` | 已切好的文档 → 支持向量搜索的 Redis 索引 |
    | Alibaba Extensions | `AnalyticDbVectorStore`、</br>`OceanBaseVectorStore`、</br>`OpenSearchVectorStore`、</br>`TablestoreVectorStore`、</br>`TairVectorStore` | 下文按后端列出五个包 | 自己切好的文档或已有向量 → 相应的数据库或检索服务 |
    | Alibaba Extensions | `DashScopeCloudStore`、</br>`DashScopeRagApi` | `spring-ai-alibaba-dashscope` | 已登记的百炼文件 ID，或要上传的原件 → 百炼托管知识库 |
    | LangChain4j | `PgVectorEmbeddingStore` | `langchain4j-pgvector` | LangChain4j 的 `TextSegment` 与 `Embedding` → PostgreSQL/pgvector |

3. **共用输入与写入入口**

    正式导入时，直接使用上一节 `transformSections(reader, chatModel)` 的返回值。若只练习 L，可以用下面两条固定样本。显式指定 UUID 后，重复运行同一示例就能检查相同记录。`source_key` 指向整份原件，`id` 标识库中的一条切片。

    ```java
    static List<Document> sampleChunks() {
        // 这些字段是业务已知的信息。Map.of(...) 给两个样本提供相同的原件和版本。
        var source = Map.<String, Object>of(
                "source_key", "documents/ysl-packaging.md",
                "market", "US", "version", "historical",
                "parent_document_id", "us-packaging", "total_chunks", 2);

        // builder() 开始构造一条记录。id(...) 省略时默认生成 ID。
        // 各用一份可写的元数据副本，chunk_index 在这个父章节内从 0 计数。
        var scope = Document.builder().id("00000000-0000-4000-8000-000000000001")
                .text("适用范围：美国历史版 YSL Fusion Ink。")
                .metadata(new HashMap<>(source)).metadata("chunk_index", 0).build();
        var label = Document.builder().id("00000000-0000-4000-8000-000000000002")
                .text("外盒标签：B10 PORCELAIN · 25 ml · SPF18。")
                .metadata(new HashMap<>(source)).metadata("chunk_index", 1).build();

        // build() 只生成 Java 对象。到这里没有写文件、访问数据库或调用模型。
        return List.of(scope, label);
    }

    static void writeChunks(DocumentWriter writer, List<Document> chunks) {
        // 本例把空批次直接跳过，也避免空输入覆盖已有的文本样本。
        if (chunks.isEmpty()) {
            return;
        }
        // 返回 void。文件 Writer 执行自己的 accept(...)。
        // 向量库的默认 accept(...) 转到 add(...)，由具体后端执行写入。
        writer.write(chunks);
    }
    ```

#### 【加载（Load）】文本导出 · 用 `FileDocumentWriter` 核对切片

**开发包**为 `org.springframework.ai:spring-ai-commons:2.1.0`，Java 类为 `org.springframework.ai.writer.FileDocumentWriter`。假设 T 阶段输出了美国章节的“适用范围”和“外盒标签”两片。想核对切片边界、原文和出处，可以直接把它们导出到文本文件。

```java
static void exportSample(List<Document> chunks, File target) {
    // target 由调用方提供。文件可以尚未存在，父目录须已经存在。
    var writer = new FileDocumentWriter(
            target.getPath(),  // fileName 必填，相对路径按 JVM 的工作目录解析
            true,              // withDocumentMarkers 默认 false，true 为每片写序号和页码标记
            MetadataMode.ALL,  // metadataMode 默认 NONE，ALL 按该片的格式化器输出全部元数据和正文
            false);            // append 默认 false，已有文件从头覆盖，true 才追加

    // 构造器只保存设置。write(...) → accept(...) 在这里打开文件，按列表顺序逐片写入并关闭。
    // 每片真正输出的是 doc.getFormattedContent(metadataMode)。返回 void，全程无需嵌入模型。
    writeChunks(writer, chunks);
}
```

**默认与输出。** `new FileDocumentWriter(path)` 等价于上例传 `false, MetadataMode.NONE, false`。双参数构造器 `new FileDocumentWriter(path, true)` 仅打开文档标记。要检查上一阶段配置的嵌入文本，可在四参数构造器传 `MetadataMode.EMBED`。导出 `ALL` 时，`market`、`source_key` 和原文可在同一份样本中核对。

`withDocumentMarkers=true` 时，本次调用的片序从 0 开始。两个 Markdown 切片缺少 PDF 的 `page_number` 和 `end_page_number`，标记会显示 `### Doc: 0, pages:[null,null]` 和 `### Doc: 1, pages:[null,null]`。关闭标记时，Writer 只依次写各片格式化后的字符串，片间没有单独添加的分隔符。直接向 Writer 传空列表时，覆盖模式也会清空文件。上例统一使用 `writeChunks(...)`，由入口先判断空批次。[FileDocumentWriter 2.1.0 源码](https://github.com/spring-projects/spring-ai/blob/v2.1.0/spring-ai-commons/src/main/java/org/springframework/ai/writer/FileDocumentWriter.java)

#### 【加载（Load）】本地验证 · 用 `SimpleVectorStore` 写入、保存和查回

**开发包**为 `org.springframework.ai:spring-ai-vector-store:2.1.0`，Java 类为 `org.springframework.ai.vectorstore.SimpleVectorStore`。目标是关闭当前实例后，仍能从本地索引快照查到外盒上的 `B10 PORCELAIN`。写入、保存、恢复、查询有各自的执行入口。

```java
static List<Document> checkLocalIndex(List<Document> chunks, EmbeddingModel model,
        File snapshot, String question) {
    // builder(model) 绑定调用方提供的模型，build() 创建空的内存索引。
    var store = SimpleVectorStore.builder(model).build();

    // add(...) 对每片调用一次 model.embed(document)，随后按文档 ID 写入内存。
    // 2.1.0 的这个实现拒绝空列表，返回类型为 void。
    if (!chunks.isEmpty()) {
        store.add(chunks);
    }

    // save(File) 把当前整个索引写成 UTF-8 JSON，包括 ID、正文、元数据和向量。
    // 文件已存在时覆盖，父目录须存在，此处不重新计算向量。
    store.save(snapshot);

    // 新实例使用与建索引时相同向量空间的模型，供稍后的问题向量化使用。
    var restored = SimpleVectorStore.builder(model).build();
    // load(File) 用快照替换该实例已有索引，也支持 load(Resource)。读取时不调用模型。
    restored.load(snapshot);

    // builder() 只创建查询配置，以下参数均在 similaritySearch(...) 时生效。
    var request = SearchRequest.builder()
            .query(question)                     // 查询文本，默认空串，这里传“美国历史版 B10 外盒怎么写？”
            .filterExpression("market == 'US'")  // 默认无过滤，只保留带美国市场元数据的记录
            .topK(1)                             // 最多返回几条，默认 4，可设置非负整数
            .similarityThreshold(0.0)            // 余弦相似度下限，默认 0.0，取值 [0,1]
            .build();                            // 返回 SearchRequest，尚未执行查询

    // 到此才调用 model.embed(question)。先过滤元数据，再计算候选的余弦相似度，
    // 按分数从高到低返回至多一条 Document。没有满足条件的记录时返回空列表。
    return restored.similaritySearch(request);
}
```

**读回内容。** 对返回的 `List<Document>` 先检查 `isEmpty()`。命中外盒片时，`hits.get(0).getText()` 是切片原文，`getMetadata().get("source_key")` 可以回查原件，`getScore()` 是本次查询的相似度。两片都带 `market=US` 时，市场过滤保留两个候选。能否将外盒片排第一取决于模型和问题，`topK(1)` 只限制条数。

**再写一次会怎样？** 同一 ID 再次 `add`，仍会调用模型计算新向量，然后覆盖该 ID 的内存记录。新 ID 会新增一条。这个实现逐片写入，一批中途失败时，前面已成功的片仍在内存。只改内存不会自动更新磁盘，下一次 `save` 才重写整份快照。上节 Writer 导出的 TXT 用于人工阅读，`load` 读取的是 `SimpleVectorStore.save` 生成的 JSON 快照。[SimpleVectorStore 2.1.0 源码](https://github.com/spring-projects/spring-ai/blob/v2.1.0/spring-ai-vector-store/src/main/java/org/springframework/ai/vectorstore/SimpleVectorStore.java) · [SearchRequest 2.1.0 源码](https://github.com/spring-projects/spring-ai/blob/v2.1.0/spring-ai-vector-store/src/main/java/org/springframework/ai/vectorstore/SearchRequest.java)

#### 【加载（Load）】项目入库 · 用 `PgVectorStore` 保存切片

T 阶段已经返回“适用范围”和“外盒标签”两条 `Document`。普通写入把两条切片交给 `PgVectorStore`，由它调用配置好的 `EmbeddingModel` 生成向量，再写 PostgreSQL。开发包是 `org.springframework.ai:spring-ai-pgvector-store:2.1.0`。使用 Spring Boot 自动配置时，对应 starter 为 `org.springframework.ai:spring-ai-starter-vector-store-pgvector`。下面演示通过 Java Builder 创建 Bean。

1. **配置表和索引。** 把这个方法放在 Spring 配置类中。`JdbcTemplate` 连接已配置的 PostgreSQL 数据库，`EmbeddingModel` 使用应用选定的模型。例中约定模型返回 1536 维，如果模型配置使用其他维度，请改为其实际输出维度。

    ```java
    @Bean
    PgVectorStore cosmeticsStore(JdbcTemplate jdbc, EmbeddingModel model) {
        // builder(jdbc, model) 绑定数据库客户端和嵌入模型，两者均由调用方提供。
        return PgVectorStore.builder(jdbc, model)
                // schemaName(...) 默认 public，vectorTableName(...) 默认 vector_store。
                .schemaName("public")
                .vectorTableName("cosmetics_chunks")
                // idType(...) 默认 UUID。T 阶段若交来 UUID 格式的子片 ID，可直接保存。
                .idType(PgVectorStore.PgIdType.UUID)
                // dimensions(...) 单位为每条向量的数值个数。这里指定 1536，建表为 vector(1536)。
                // 省略时，在需要新建表时先取 model.dimensions()，取不到有效大小才回退 1536。
                .dimensions(1536)
                // distanceType(...) 默认余弦距离，决定查询算子和索引用的比较方式。
                .distanceType(PgVectorStore.PgDistanceType.COSINE_DISTANCE)
                // indexType(...) 默认 HNSW，IVFFLAT 是另一种近似索引。NONE 跳过向量索引创建。
                .indexType(PgVectorStore.PgIndexType.HNSW)
                // 模型请求默认按 TokenCountBatchingStrategy 分批。需要自定义时可传 batchingStrategy(...)。
                // maxDocumentBatchSize(...) 单位为每批写 SQL 的文档条数，默认 10_000。
                // 此处每 200 条执行一批 JDBC 写入，模型端另按 BatchingStrategy 分批。
                .maxDocumentBatchSize(200)
                // initializeSchema(...) 默认 false。本例在首次使用的独立业务表上开启自动初始化。
                .initializeSchema(true)
                // vectorTableValidationsEnabled(...) 默认 false。开启后检查名称、必需列，
                // 指定了 dimensions 时，还核对表中实际的向量维度。
                .vectorTableValidationsEnabled(true)
                // build() 构造 Java 对象。Bean 交给 Spring 后，由容器执行初始化回调。
                .build();
    }
    ```

    生命周期里的 `afterPropertiesSet()` 才运行初始化 SQL。示例启用初始化后会尝试启用 `vector`、`hstore`，使用 UUID 时还启用 `uuid-ossp`，然后按需创建 schema、表和 HNSW 索引。相应扩展必须已安装在数据库服务器上，执行账户需要对应权限。已有迁移脚本创建表时可保留 `initializeSchema(false)`。如果在普通 Java 方法中手动 `build()`，且希望执行初始化或表校验，应在首次使用之前调用 `store.afterPropertiesSet()` 一次。默认 `removeExistingVectorStoreTable=false`，已有表不会因改了 Builder 的维数而自动改列类型。[PgVectorStore 2.1.0 源码](https://github.com/spring-projects/spring-ai/blob/v2.1.0/vector-stores/spring-ai-pgvector-store/src/main/java/org/springframework/ai/vectorstore/pgvector/PgVectorStore.java) · [PGvector 配置](https://docs.spring.io/spring-ai/reference/api/vectordbs/pgvector.html)

    | 入库列 | 默认名及保存内容 |
    |---|---|
    | 主键 | `id`，取自 `Document.getId()`。默认按 UUID 解析，`us-packaging` 这种业务字符串适合放进元数据，或者显式使用 `PgIdType.TEXT` 及匹配的文本主键表。 |
    | 正文 | `content`，存 `getText()` 返回的原文，B10 标签可直接用于引用。 |
    | 元数据 | `metadata`，存该片完整的元数据映射。应用可从中取回市场、商品版本和 `source_key`。 |
    | 向量 | `embedding`，存用于检索的一条向量。若已有表使用其他列名，2.1 可通过 `contentFieldName(...)`、`metadataFieldName(...)`、`embeddingFieldName(...)` 分别映射。 |

2. **写入 T 的结果。** 得到上面的 Bean 后，普通导入只调用一次 `writeChunks(store, chunks)`。也可以把非空列表直接交给 `store.add(chunks)`。在这个实现中，两种写法走同一条链。以 `sampleChunks()` 返回的两片为例，实际执行顺序如下。

    | 到了哪一行 | 对这两条样本做什么 |
    |---|---|
    | `DocumentWriter.write(chunks)` → `VectorStore.accept(chunks)` | 把这批文档交给 `PgVectorStore.add(...)` |
    | `PgVectorStore.doAdd(...)` → `embeddingModel.embed(documents, options, batchingStrategy)` | 先按模型请求预算分批，再为每片生成一个向量。两个短片可以在一次模型请求中完成。OpenAI 适配器默认按文档的 `EMBED` 视图取文本 |
    | `JdbcTemplate.batchUpdate(...)` | 将切片 ID、`getText()` 原文、整份元数据和向量分别写入 `id`、`content`、`metadata`、`embedding` 四列 |

    **输出。** 新表中有两行。命中外盒那一行时，`content` 保留“外盒标签：B10 PORCELAIN · 25 ml · SPF18。”，`metadata` 中仍有 `source_key`。即使 T 阶段的 `EMBED` 视图排除了 `source_key`，这个字段也会随元数据入库。按相同 ID 再写会更新该行的正文、整份元数据和向量。若一次重新切分生成了全新的 ID，旧行需按旧 ID 单独回收。[PgVectorStore 2.1.0 写入源码](https://github.com/spring-projects/spring-ai/blob/v2.1.0/vector-stores/spring-ai-pgvector-store/src/main/java/org/springframework/ai/vectorstore/pgvector/PgVectorStore.java) · [OpenAI 嵌入配置](https://docs.spring.io/spring-ai/reference/api/embeddings/openai-embeddings.html)

3. **已经有向量时如何写。** 有些项目用独立批处理任务计算向量。对同一个 `PgVectorStore`，已有向量时改走 `upsert(...)`。方法接收 T 返回的切片和同一索引版本的离线结果。向量取自与检索问题相兼容的模型，长度与数据库列一致。这里按切片 ID 配对，外部任务即使乱序返回也能找到各自的原文。

    ```java
    static List<EmbeddedDocument> pairVectors(List<Document> chunks, Map<String, float[]> vectorsById) {
        var entries = new ArrayList<EmbeddedDocument>(chunks.size());
        for (Document chunk : chunks) {
            // getId() 取原切片 ID。离线任务也用它标识这条结果。
            float[] vector = vectorsById.get(chunk.getId());
            if (vector == null) {
                throw new IllegalArgumentException("该切片缺少向量：" + chunk.getId());
            }
            // 构造器把原文档与自己的向量绑定，校验数组非空、各项有限，并复制数组。
            entries.add(new EmbeddedDocument(chunk, vector));
        }
        return entries;   // 至此只是配好数据，还没有写数据库。
    }

    static void writePrepared(PgVectorStore store, List<Document> chunks, Map<String, float[]> vectorsById) {
        var entries = pairVectors(chunks, vectorsById);
        // Spring AI 2.1 的 upsert 返回 void。空批次直接结束。
        // PgVectorStore 用传入向量执行 JDBC 批写。相同 ID 替换整条记录，这里不再请求模型。
        store.upsert(entries);
    }
    ```

    | 配套类型 | 开发包 | 它在写入时负责什么 |
    |---|---|---|
    | `EmbeddingModel`、`OpenAiEmbeddingModel` | `spring-ai-model`、`spring-ai-openai` | 前者是嵌入接口，后者是项目选用的适配器。调用 `model.getEmbeddingContent(chunk)` 可查看该适配器批量嵌入时采用的文本 |
    | `TokenCountBatchingStrategy` | `spring-ai-model` | 决定一次模型请求装几条切片。无参默认按 `CL100K_BASE` 计数，8191 token 预留 10% 后的有效预算为 7372。默认按 `NONE` 视图估算，若 T 给嵌入文本增加很多元数据，可给策略配置与模型一致的格式化器和视图 |
    | `EmbeddedDocument` | `spring-ai-vector-store` | 包装一条 `Document` 和一个 `float[]`，交给支持预计算写入的后端。上面的 `PgVectorStore` 支持这个入口，`SimpleVectorStore` 对非空 `upsert` 不提供实现 |

    `maxDocumentBatchSize` 控制的是每批 SQL 写多少行，`TokenCountBatchingStrategy` 控制的是每次模型请求处理多少文本。需要自己算向量时，批量入口为 `model.embed(chunks, EmbeddingOptions.builder().build(), batchingStrategy)`，返回与输入顺序对应的 `List<float[]>`。同一批文档在“Store 计算向量”和“应用提供已有向量”两种入口中选一种即可。[Spring AI 2.1 预计算向量](https://spring.io/blog/2026/10/28/spring-ai-upsert-own-embeddings/) · [Token 分批实现](https://github.com/spring-projects/spring-ai/blob/v2.1.0/spring-ai-model/src/main/java/org/springframework/ai/embedding/TokenCountBatchingStrategy.java)

#### 【加载（Load）】换用 Elasticsearch 或 Redis

这两个 Spring AI 实现都可以复用开头的 `writeChunks(writer, chunks)`。下面给出各自的 Bean 配置，分别在选用该后端的应用中使用。客户端连接和模型由应用提供。若只用 PostgreSQL，前面的 `cosmeticsStore` 就足够。

1. **Elasticsearch。** 开发包为 `org.springframework.ai:spring-ai-elasticsearch-store`。`Rest5Client` 使用 `co.elastic.clients.transport.rest5_client.low_level` 包中的类型。

    ```java
    @Bean
    ElasticsearchVectorStore elasticStore(Rest5Client client, EmbeddingModel model) {
        var options = new ElasticsearchVectorStoreOptions();
        // 指定切片写入的索引。默认名为 spring-ai-document-index。
        options.setIndexName("cosmetics-chunks");
        // 示例模型输出 1536 维，映射应与模型一致。
        options.setDimensions(1536);
        return ElasticsearchVectorStore.builder(client, model)
                .options(options)          // 把索引配置绑定到本实例。
                .initializeSchema(true)    // 默认 false。本例让 Spring 初始化时按需创建索引。
                .build();                  // 返回 Store，业务代码随后调用 writeChunks(store, chunks)。
    }
    ```

    若应用选择了这个 Bean，`writeChunks(store, sampleChunks())` 会把两条样本写到 `cosmetics-chunks`。后续可通过同一 Store 的 `similaritySearch(...)` 检索。[Spring AI Elasticsearch 配置](https://docs.spring.io/spring-ai/reference/api/vectordbs/elasticsearch.html)

2. **Redis。** 开发包为 `org.springframework.ai:spring-ai-redis-store`。需要支持 JSON 和向量搜索的 Redis 部署。这里的 `RedisClient` 来自 `redis.clients.jedis`，`MetadataField` 是 `RedisVectorStore.MetadataField`。

    ```java
    @Bean
    RedisVectorStore redisStore(RedisClient client, EmbeddingModel model) {
        return RedisVectorStore.builder(client, model)
                .indexName("cosmetics-idx")   // 默认 spring-ai-index，指定查哪些记录。
                .prefix("cosmetics:")         // 默认 embedding:，指定这些记录的键前缀。
                .metadataFields(              // 声明检索结果需要返回的字段，以及它们的索引类型。
                        MetadataField.tag("market"), MetadataField.tag("version"),
                        MetadataField.tag("source_key"), MetadataField.numeric("chunk_index"))
                .initializeSchema(true)       // 默认 false。本例在 Spring 初始化时按需建立索引。
                .build();                     // 返回 Store，业务代码随后调用 writeChunks(store, chunks)。
    }
    ```

    Redis 会保存写入的元数据，搜索结果会带回配置中声明的字段。本例特地声明 `source_key`，这样命中 B10 后仍能拿到原件键。选用其中一个 Bean 后，导入任务都可以把它作为 `DocumentWriter` 注入并调用同一个方法。[Spring AI Redis 配置及元数据返回规则](https://docs.spring.io/spring-ai/reference/api/vectordbs/redis.html)

#### 【加载（Load）】其他 Java 生态 · LangChain4j 写入 PostgreSQL

`PgVectorEmbeddingStore` 适合已有 LangChain4j 检索代码的 Java 应用。开发包为 `dev.langchain4j:langchain4j-pgvector:1.24.1-beta34`。它实现 `EmbeddingStore<TextSegment>`。沿用前面准备好的 `List<EmbeddedDocument>`，将每片的正文、元数据和向量转换成 LangChain4j 的类型，即可沿用同一批嵌入结果。

1. **配置独立的索引表。** 可以连接同一个 PostgreSQL 实例。两套适配器的默认列名不同，本例给 LangChain4j 使用单独的表。应用可在启动时创建下列对象并复用。

    ```java
    static PgVectorEmbeddingStore createLangChainStore(DataSource dataSource, int dimensions) {
        return PgVectorEmbeddingStore.datasourceBuilder() // 使用应用已有的 JDBC 数据源
                .datasource(dataSource)                    // 指定连接哪个数据库
                .table("beauty_langchain_chunks")           // 表名由调用方指定
                .dimension(dimensions)                     // 建表时必填，与已算好的向量维数一致
                .createTable(true)                         // 默认 true，缺表时创建
                .build();                                  // 按上述配置连接数据库并初始化表
    }
    ```

2. **将 B10 切片和已有向量写入。** 本例接收正文非空的文本切片，保留原有 UUID。示例中的 `source_key`、`market` 是字符串，`chunk_index` 是整数，都可以直接映射。此版本的 `Metadata` 接受 `String`、`UUID`、`Integer`、`Long`、`Float`、`Double`。如果业务元数据中含列表、布尔值或嵌套对象，须先约定如何表示这些值。

    ```java
    static void writeLangChainChunks(PgVectorEmbeddingStore store, List<EmbeddedDocument> entries) {
        var ids = new ArrayList<String>(entries.size());
        var vectors = new ArrayList<Embedding>(entries.size());
        var segments = new ArrayList<TextSegment>(entries.size());

        for (EmbeddedDocument entry : entries) {
            var chunk = entry.document();                      // 取回与向量配对的 Spring AI 切片
            ids.add(chunk.getId());                            // 复用原 ID，数据库按 UUID 解析
            vectors.add(Embedding.from(entry.embedding()));    // 将已有 float[] 包装为 LangChain4j 向量
            var fields = Metadata.from(chunk.getMetadata());   // 复制并校验元数据
            segments.add(TextSegment.from(chunk.getText(), fields)); // 正文和元数据作为一个切片
        }

        // 三个列表的同一位置表示同一片。addAll 返回 void，有数据时在这里执行 JDBC 批写。
        // 已有 ID 更新对应行。直接使用上面的向量，整个方法无需再调用嵌入模型。
        store.addAll(ids, vectors, segments);
    }
    ```

    `Embedding`、`Metadata`、`TextSegment` 的包名依次为 `dev.langchain4j.data.embedding`、`dev.langchain4j.data.document`、`dev.langchain4j.data.segment`。表中 `embedding_id` 仍是 B10 切片的 ID，`text` 是外盒原文，元数据保留其来源。默认检索模式为向量检索，选择 `HYBRID` 时可结合 PostgreSQL 全文检索。[LangChain4j PGVector 开发包与配置](https://docs.langchain4j.dev/integrations/embedding-stores/pgvector/) · [批量写入接口](https://docs.langchain4j.dev/apidocs/dev/langchain4j/store/embedding/pgvector/PgVectorEmbeddingStore.html) · [元数据类型](https://docs.langchain4j.dev/apidocs/dev/langchain4j/data/document/Metadata.html)

#### 【加载（Load）】完整调用 · 导入一次，按问题查回 B10

实际项目里有两个入口。**导入任务**在用户上传资料或重建索引时运行，调用 `writeChunks(...)` 后完成 L。**问答请求**使用已经建好的索引，只在 `similaritySearch(...)` 时生成问题向量并查询。示例沿用前一节的 `transformSections(reader, chatModel)`。若单独练习本节，可用 `writeChunks(store, sampleChunks())` 得到两条固定记录。

```java
static void importArchive(DocumentReader reader, ChatModel chatModel, PgVectorStore store) {
    // 前一章的完整 E、T 调用。read() 读取章节，再在章内切分、增强和配置视图。
    List<Document> chunks = transformSections(reader, chatModel);
    // 调用前面定义的统一入口。写入执行完毕时，这批切片已交给 PostgreSQL。
    writeChunks(store, chunks);
}

static List<Document> findUsBox(VectorStoreRetriever index, String question) {
    var request = SearchRequest.builder()
            .query(question)    // 本次问题。省略时默认空字符串。
            .filterExpression("market == 'US' && version == 'historical'"
                    + " && source_key == 'documents/ysl-packaging.md'") // 默认无过滤，此处锁定该原件。
            .topK(1)                       // 默认 4。本例只取排第一的候选。
            .similarityThreshold(0.0)      // 默认 0.0。这是分数阈值。
            .build();                     // 到这里仅建好了请求。
    // 传入 PgVectorStore 时，这一行先嵌入问题，再执行带筛选条件的相似度查询。
    // 返回 List<Document>，可能为空，每个命中包含正文、元数据及本次查询的分数。
    return index.similaritySearch(request);
}

static void inspectImportedBox(PgVectorStore store) {
    // 使用已经完成导入的 store。本方法本身只查询，可按不同问题重复调用。
    var hits = findUsBox(store, "美国历史版 B10 在外盒上怎么写？");
    if (hits.isEmpty()) {
        System.out.println("没有找到符合条件的包装记录");
        return;
    }
    var box = hits.get(0);
    System.out.println(box.getText());                       // 输出能引用的原文。
    System.out.println(box.getMetadata().get("source_key")); // 输出回查原件所需的对象键。
    System.out.println(box.getScore());                      // 输出本次检索的分数。
}
```

**可以核对的结果**

| 检查位置 | 本例查什么 |
|---|---|
| PostgreSQL 中该原件的行数 | 在一张新表中写入这两片，得到两行。用同一批固定样本 ID 再写，仍是两行 |
| `box.getText()` | 外盒片命中时为“外盒标签：B10 PORCELAIN · 25 ml · SPF18。” |
| `box.getMetadata().get("source_key")` | `documents/ysl-packaging.md`。应用可用它回查对象存储中的原件 |
| `box.getScore()` | 由本次问题、嵌入模型和库中候选共同决定。`topK(1)` 规定返回数量，不保证外盒片一定排第一 |

如果想检查“到底有没有写入”，可以直接在 PostgreSQL 执行下面这条查询。它不会调用模型，因此能把入库结果和检索排序分别核对。

```sql
SELECT id, content, metadata->>'chunk_index' AS chunk_index,
       metadata->>'source_key' AS source_key, vector_dims(embedding) AS dimensions
FROM public.cosmetics_chunks
WHERE metadata->>'source_key' = 'documents/ysl-packaging.md'
ORDER BY (metadata->>'chunk_index')::integer;
```

**Java 类型速查**

| 开发包 | 主线中使用的类型及 Java 包名 |
|---|---|
| `org.springframework.ai:spring-ai-commons` | `org.springframework.ai.document` 下的 `Document`、`DocumentReader`、`DocumentWriter`、`MetadataMode`。文件写入器为 `org.springframework.ai.writer.FileDocumentWriter` |
| `org.springframework.ai:spring-ai-model` | `org.springframework.ai.embedding` 下的 `EmbeddingModel`、`EmbeddingOptions`、`TokenCountBatchingStrategy`。T 阶段使用的 `ChatModel` 在 `org.springframework.ai.chat.model` |
| `org.springframework.ai:spring-ai-vector-store` | `org.springframework.ai.vectorstore` 下的 `VectorStore`、`VectorStoreRetriever`、`SimpleVectorStore`、`SearchRequest`、`EmbeddedDocument` |
| `org.springframework.ai:spring-ai-pgvector-store` | `org.springframework.ai.vectorstore.pgvector.PgVectorStore`。`@Bean` 来自 `org.springframework.context.annotation`，`JdbcTemplate` 来自 `org.springframework.jdbc.core` |
| 其他 Spring 后端 | `ElasticsearchVectorStore`、`ElasticsearchVectorStoreOptions` 位于 `org.springframework.ai.vectorstore.elasticsearch`。`RedisVectorStore` 位于 `org.springframework.ai.vectorstore.redis` |
| 外部生态 | 百炼三个示例使用 `com.alibaba.cloud.ai.dashscope.rag` 下的类型。LangChain4j 的数据库实现为 `dev.langchain4j.store.embedding.pgvector.PgVectorEmbeddingStore` |

**验证范围。** 使用 Java 21、Spring AI 2.1.0、PostgreSQL 17.12 和 pgvector 0.8.0，验证了文件导出、JSON 快照恢复、PG 普通写入及预计算写入。将前一章的 `transformSections(...)` 接入本章后，一条美国章节分成两片，查询命中“外盒标签：B10 PORCELAIN · 25 ml · SPF18。”并返回 `documents/ysl-packaging.md`。用固定 UUID 重复写入，表里仍为两行。聊天模型和嵌入模型在验证时使用固定响应，分数仅用于检查调用过程。LangChain4j 示例也在独立 PostgreSQL 表上验证了同 ID 重写及读回。Elasticsearch、Redis、OceanBase 及百炼示例已对照相应发布包编译，未连接这些服务。其余阿里后端列出的写入行为按 2.1.0.1 发布源码核对。

### RAG 全流程增强

假设 YSL Fusion Ink 的包装资料已经过 ETL，切片和出处都已入库。用户先说“我想查美国历史版 YSL Fusion Ink 粉底液”，接着追问“那 B10 的外盒上怎么写？”要答对这句，系统得做三件不同的事：**检索前补齐用户在问什么，检索中找到可能回答问题的切片，检索后挑出真正支持回答的原文**。最后再把用户的问题和证据一起交给回答模型。

#### 整体架构图

1. 简图

    ```mermaid
    flowchart TD
        E["离线 ETL · 读取原件，切片，保留出处"] --> I["索引 · 正文、向量、可过滤字段"]
        U["用户追问与会话历史"] --> A["ChatClient 进入 RetrievalAugmentationAdvisor"]
        A --> P["检索前 · 补全追问，按需改写或扩展"]
        P --> R["检索中 · DocumentRetriever 逐条召回"]
        I --> R
        R --> V["向量检索 · 找意思相近的正文"]
        R --> K["可选关键词支路 · 找文件或正文词项"]
        V --> J["统一为切片 · 融合各支路，合并各问法"]
        K --> J
        J --> S["检索后 · 筛选、重排，按需补齐证据"]
        S --> D{"还有可用证据？"}
        D -->|"有"| G["原问题 + 带出处的证据"]
        D -->|"无"| N["空上下文提示"]
        G --> M["ChatModel 生成回答"]
        N --> M
        M --> O["应用返回答案，展示可回查的引用"]
    ```

    图中有两种容易混淆的合并。**同一句问题走全文和向量两条支路**时，混合检索器可以先融合两路排名。**同一个问题扩展出几种问法**时，Advisor 再用 `DocumentJoiner` 合并各次检索的结果。只有一路、只有一个问法，也能走完整条链。下面的 Java 主例使用 PgVector 单路召回，文件名加向量、Elasticsearch 的替换实现放在附录。[Spring AI 模块化 RAG](https://docs.spring.io/spring-ai/reference/api/retrieval-augmented-generation.html) · [2.1.0 Advisor 实现](https://github.com/spring-projects/spring-ai/blob/v2.1.0/spring-ai-rag/src/main/java/org/springframework/ai/rag/advisor/RetrievalAugmentationAdvisor.java)

    | 处理位置 | 接收什么 | B10 示例在这一步得到什么 |
    |---|---|---|
    | 离线准备 | 原件、文件标识、版本 | 一条保留 `B10 PORCELAIN` 原文的切片，带切片 ID 和可回查的出处。 |
    | 检索前 | 当前追问、已有对话 | 可单独执行的查询，如“美国历史版 YSL Fusion Ink 的 B10 在外盒上怎么写？” |
    | 检索中 | 查询、可访问的知识库范围 | 多条候选，可能同时有外盒原文、同色号零售页和其他色号的说明。 |
    | 检索后 | 原问题、候选切片 | 把能证明**美国历史版、B10、外盒字样**的原文排在前面，保留对应出处。 |
    | 生成与返回 | 原问题、选中的证据 | 示例答复“美国历史版外盒写作 **B10 PORCELAIN**”，并能从引用打开对应原件。 |

    **离线准备怎样影响在线效果。** 文件名适合帮助找到那份档案，正文切片负责提供外盒上印的字。保存文件时保留稳定的 `file_id`，切片保留自身 ID 和能定位原件的 `source_key`、页码或章节。整份档案同时收录多个市场时，把市场标到能确定归属的章节或记录上。采用向量检索时，导入和查询使用相匹配的嵌入模型、维度与编码配置。替换为不同向量空间的模型，原有切片需要重新计算向量。这里沿用 Load 已经配置的 `PgVectorStore`。[Spring AI PGvector](https://docs.spring.io/spring-ai/reference/api/vectordbs/pgvector.html)

2. 具体类图

    ```mermaid
    flowchart TD
        C["ChatClient"] --> A["RetrievalAugmentationAdvisor"]

        subgraph RAG["Spring AI 模块化 RAG"]
            A --> Q["QueryTransformer / QueryExpander"]
            Q --> R["DocumentRetriever"]
            R --> J["DocumentJoiner"]
            J --> P["DocumentPostProcessor"]
            P --> U["QueryAugmenter"]
        end

        subgraph Retriever["检索器实现层"]
            R --> V["VectorStoreDocumentRetriever"]
            R --> H["HybridElasticsearchRetriever"]
            R --> Y["HyDeRetriever"]
            R --> D["自定义 DocumentRetriever"]
            R --> B["DashScopeRagDocumentRetriever"]
        end

        subgraph Store["向量存储层"]
            V --> VS["VectorStore"]
            Y --> VS
            VS --> PG["PgVectorStore"]
            VS --> ES["ElasticsearchVectorStore"]
            VS --> RD["RedisVectorStore"]
            VS --> SM["SimpleVectorStore"]
        end

        subgraph DAO["数据库访问层"]
            PG --> JDBC["JdbcTemplate"]
            ES --> EC["ElasticsearchClient"]
            H --> EC
            D --> JDBC
            D --> EO["ElasticsearchOperations"]
            D --> N["Neo4jClient"]
            EO --> EC
        end

        JDBC --> PGDB["PostgreSQL / pgvector"]
        EC --> ESDB["Elasticsearch"]
        N --> NDB["Neo4j"]
        B --> CLOUD["百炼知识库"]

        U --> M["ChatModel：生成回答"]
    ```

3. RAG基本组件的继承关系图谱
    ```mermaid
    classDiagram
        direction TB

        class Function {
            <<interface>>
        }
        class BiFunction {
            <<interface>>
        }

        namespace PreRetrieval {
            class QueryTransformer {
                <<interface>>
                transform()
            }
            class QueryExpander {
                <<interface>>
                expand()
            }
            class CompressionQueryTransformer
            class RewriteQueryTransformer
            class TranslationQueryTransformer
            class MultiQueryExpander
        }

        namespace Retrieval {
            class DocumentRetriever {
                <<interface>>
                retrieve()
            }
            class VectorStoreDocumentRetriever
            class DocumentJoiner {
                <<interface>>
                join()
            }
            class ConcatenationDocumentJoiner
        }

        namespace PostRetrieval {
            class DocumentPostProcessor {
                <<interface>>
                process()
            }
            class DecisionDocumentFilter
            class DecisionDocumentReranker
        }

        namespace Generation {
            class QueryAugmenter {
                <<interface>>
                augment()
            }
            class ContextualQueryAugmenter
        }

        Function <|-- QueryTransformer
        Function <|-- QueryExpander
        Function <|-- DocumentRetriever
        Function <|-- DocumentJoiner

        BiFunction <|-- DocumentPostProcessor
        BiFunction <|-- QueryAugmenter

        QueryTransformer <|.. CompressionQueryTransformer
        QueryTransformer <|.. RewriteQueryTransformer
        QueryTransformer <|.. TranslationQueryTransformer

        QueryExpander <|.. MultiQueryExpander

        DocumentRetriever <|.. VectorStoreDocumentRetriever
        DocumentJoiner <|.. ConcatenationDocumentJoiner

        DocumentPostProcessor <|.. DecisionDocumentFilter
        DocumentPostProcessor <|.. DecisionDocumentReranker

        QueryAugmenter <|.. ContextualQueryAugmenter
    ```
4. 向量存储与检索器
    ```mermaid
    classDiagram
        direction TB

        class Consumer {
            <<interface>>
            accept()
        }

        class DocumentWriter {
            <<interface>>
            write()
        }

        class VectorStoreRetriever {
            <<interface>>
            similaritySearch()
        }

        class VectorStore {
            <<interface>>
            add()
            delete()
            upsert()
        }

        class AbstractObservationVectorStore {
            <<abstract>>
            doAdd()
            doDelete()
            doSimilaritySearch()
        }

        Consumer <|-- DocumentWriter

        DocumentWriter <|-- VectorStore
        VectorStoreRetriever <|-- VectorStore

        VectorStore <|.. AbstractObservationVectorStore

        AbstractObservationVectorStore <|-- PgVectorStore
        AbstractObservationVectorStore <|-- ElasticsearchVectorStore
        AbstractObservationVectorStore <|-- RedisVectorStore
        AbstractObservationVectorStore <|-- SimpleVectorStore

        DocumentWriter <|.. FileDocumentWriter

        class DocumentRetriever {
            <<interface>>
            retrieve(Query)
        }

        DocumentRetriever <|.. VectorStoreDocumentRetriever

        VectorStoreDocumentRetriever ..> VectorStore : 调用

        VectorStoreDocumentRetriever ..> SearchRequest : 构建
        VectorStoreRetriever ..> SearchRequest : 接收

        FilterExpressionBuilder ..> FilterExpression : 构建
        SearchRequest ..> FilterExpression : 保存过滤条件

        AbstractObservationVectorStore ..> EmbeddingModel : 依赖
        PgVectorStore ..> JdbcTemplate : 执行SQL
        ElasticsearchVectorStore ..> ElasticsearchClient : 执行查询
    ```

5. Alibaba扩展

    ```mermaid
    classDiagram
        direction TB

        class DocumentRetriever {
            <<interface>>
            retrieve(Query)
        }

        DocumentRetriever <|.. VectorStoreDocumentRetriever

        DocumentRetriever ..> HybridElasticsearchRetriever : 可选实现
        DocumentRetriever ..> HyDeRetriever : 可选实现
        DocumentRetriever ..> DashScopeRagDocumentRetriever : 可选实现

        HybridElasticsearchRetriever ..> ElasticsearchClient
        HybridElasticsearchRetriever ..> EmbeddingModel

        HyDeRetriever ..> HyDeTransformer
        HyDeRetriever ..> VectorStore

        DashScopeRagDocumentRetriever ..> DashScopeRagApi
    ```

6. 流程编排

    ```mermaid
    classDiagram
        direction TB

        class Ordered {
            <<interface>>
        }
        class Advisor {
            <<interface>>
        }
        class CallAdvisor {
            <<interface>>
        }
        class StreamAdvisor {
            <<interface>>
        }
        class BaseAdvisor {
            <<interface>>
        }

        Ordered <|-- Advisor
        Advisor <|-- CallAdvisor
        Advisor <|-- StreamAdvisor

        CallAdvisor <|-- BaseAdvisor
        StreamAdvisor <|-- BaseAdvisor

        BaseAdvisor <|.. QuestionAnswerAdvisor
        BaseAdvisor <|.. RetrievalAugmentationAdvisor

        QuestionAnswerAdvisor ..> VectorStore

        RetrievalAugmentationAdvisor ..> QueryTransformer
        RetrievalAugmentationAdvisor ..> QueryExpander
        RetrievalAugmentationAdvisor ..> DocumentRetriever
        RetrievalAugmentationAdvisor ..> DocumentJoiner
        RetrievalAugmentationAdvisor ..> DocumentPostProcessor
        RetrievalAugmentationAdvisor ..> QueryAugmenter

        ChatClient ..> Advisor : 使用
        ChatClient ..> ChatModel : 调用
    ```

7. 数据库组件
    ```mermaid
    classDiagram
        direction TB

        class JdbcOperations {
            <<interface>>
        }
        class JdbcAccessor {
            <<abstract>>
        }

        JdbcOperations <|.. JdbcTemplate
        JdbcAccessor <|-- JdbcTemplate

        class DocumentOperations {
            <<interface>>
        }
        class SearchOperations {
            <<interface>>
        }
        class ScriptOperations {
            <<interface>>
        }
        class SqlOperations {
            <<interface>>
        }

        class ElasticsearchOperations {
            <<interface>>
        }

        DocumentOperations <|-- ElasticsearchOperations
        SearchOperations <|-- ElasticsearchOperations
        ScriptOperations <|-- ElasticsearchOperations
        SqlOperations <|-- ElasticsearchOperations

        ElasticsearchOperations <|.. AbstractElasticsearchTemplate
        AbstractElasticsearchTemplate <|-- ElasticsearchTemplate

        ElasticsearchTemplate ..> ElasticsearchClient

        class Neo4jClient {
            <<interface>>
        }
    ```



8. 整体流程

    ```mermaid
    flowchart TD
        A["ChatClient · 用户请求"] --> B["原始 Query"]

        subgraph RAA["RetrievalAugmentationAdvisor"]

            subgraph PRE["① 检索前增强 · Pre-Retrieval"]

                subgraph TRANS[".queryTransformers()"]
                    direction TB
                    T1["CompressionQueryTransformer<br/>历史压缩、指代补全"]
                    T2["RewriteQueryTransformer<br/>查询改写"]
                    T3["TranslationQueryTransformer<br/>按需翻译"]
                    T1 --> T2 --> T3
                end

                subgraph EXP[".queryExpander()"]
                    E["MultiQueryExpander<br/>多查询扩展"]
                end

                subgraph QUERIES["List&lt;Query&gt;"]
                    direction LR
                    Q1["Query 1"]
                    Q2["Query 2"]
                    Q3["Query 3"]
                end

                T3 --> E
                E --> Q1 & Q2 & Q3
            end

            subgraph RET["② 检索中增强 · Retrieval"]

                subgraph RETRIEVER[".documentRetriever() · HybridElasticsearchRetriever"]
                    direction LR
                    R1["retrieve(Q1)"]
                    R2["retrieve(Q2)"]
                    R3["retrieve(Q3)"]
                end

                subgraph DOCS["多组独立召回结果"]
                    direction LR
                    D1["List&lt;Document&gt;<br/>候选组 1"]
                    D2["List&lt;Document&gt;<br/>候选组 2"]
                    D3["List&lt;Document&gt;<br/>候选组 3"]
                end

                R1 --> D1
                R2 --> D2
                R3 --> D3

                subgraph JOIN[".documentJoiner()"]
                    J["ConcatenationDocumentJoiner<br/>合并、去重、排序"]
                end

                D1 & D2 & D3 --> J
                J --> C["List&lt;Document&gt;<br/>统一候选列表"]
            end

            subgraph POST["③ 检索后增强 · Post-Retrieval"]
                subgraph PROCESS[".documentPostProcessors()"]
                    direction TB
                    P1["DecisionDocumentFilter<br/>候选过滤"]
                    P2["DecisionDocumentReranker<br/>模型精排、TopK截断"]
                    P1 --> P2
                end

                P2 --> F["List&lt;Document&gt;<br/>最终证据列表"]
            end

            subgraph AUG["④ 生成前增强 · Augmentation"]
                subgraph AUGMENTER[".queryAugmenter()"]
                    U["ContextualQueryAugmenter<br/>上下文拼接"]
                end

                U --> X["增强后的 Query"]
            end

            Q1 --> R1
            Q2 --> R2
            Q3 --> R3
            C --> P1
            F --> U
        end

        B --> T1
        B -. 原始 Query .-> P1
        B -. 原始 Query .-> P2
        B -. 原始 Query .-> U

        X --> M["ChatModel"]
        M --> Z["最终回答"]

        style PRE fill:#3b82f610,stroke:#3b82f6
        style RET fill:#0d948810,stroke:#0d9488
        style POST fill:#f59e0b10,stroke:#d97706
        style AUG fill:#8b5cf610,stroke:#8b5cf6
    ```

#### 检索前增强 · 把追问变成能查的查询

1. 简介

    “那 B10 的外盒上怎么写？”有色号，却省掉了产品、市场和版本。这三项已经在上一轮出现，可以用会话历史补回。如果上文也没交代市场，向用户确认比让模型猜一个市场可靠。产品代号、年份、市场和“仅查这份文件”等限定要在改写后仍然成立。

    | 场景 | Spring AI 组件 | 对查询做什么 |
    |---|---|---|
    | 用户说“那它的 B10 呢” | `CompressionQueryTransformer` | 结合对话历史，把依赖上文的追问改成独立问句。传入当前请求的历史，模型才知道“它”指哪款产品。 |
    | 问题完整，但表述口语化 | `RewriteQueryTransformer` | 针对目标检索系统重写检索用语。比如保留 `B10`，让“盒子上印啥”也能查到“外盒标识”。默认目标系统为 `vector store`。 |
    | 中文问题，需要查英文资料 | `TranslationQueryTransformer` | 按配置的目标语言翻译查询。用英文检索外盒资料时保留产品名和色号，回答仍可用中文。 |
    | 同一事实有几种常用说法 | `MultiQueryExpander` | 生成多条检索问法，例如“B10 外盒标识”和“B10 packaging label”。每个变体都会增加一次召回。 |

2. 示例
    这些组件位于 `org.springframework.ai:spring-ai-rag`。前三种通过 `QueryTransformer.transform(query)` 返回一条查询，扩展器通过 `QueryExpander.expand(query)` 返回多条。Advisor 默认直接使用输入查询。配置多个转换器时按声明顺序执行，然后再扩展。下面只启用**会话补全和多查询扩展**。[Spring AI 检索前组件](https://docs.spring.io/spring-ai/reference/api/retrieval-augmented-generation.html#_pre_retrieval) · [2.1.0 多查询扩展器](https://github.com/spring-projects/spring-ai/blob/v2.1.0/spring-ai-rag/src/main/java/org/springframework/ai/rag/preretrieval/query/expansion/MultiQueryExpander.java)

    ```java
    static CompressionQueryTransformer prepare(ChatModel queryModel) {
        return CompressionQueryTransformer.builder()
                .chatClientBuilder(ChatClient.builder(queryModel)) // 独立客户端，避免再次触发 RAG。
                .build();   // 这里只创建组件。执行 transform(query) 时才请求模型。
    }

    static MultiQueryExpander expandWith(ChatModel queryModel) {
        return MultiQueryExpander.builder()
                .chatClientBuilder(ChatClient.builder(queryModel))
                .numberOfQueries(2)      // 生成 2 个变体。组件默认 3 个变体。
                .includeOriginal(true)   // 默认 true，保留交给扩展器的那句查询。
                .build();                // 执行 expand(query) 时才请求模型。
    }
    ```

    `includeOriginal(true)` 中的“原查询”指**进入扩展器的那一句**。在这条链上，它是补全后的“美国历史版 YSL Fusion Ink …”，最初那句“那 B10 …”另外保留。在模型按要求生成两个变体时，此例共检索三次。独立问句已经足够准确时，可以只启用会话补全。

#### 检索中增强 · 找到足够的候选证据

1. 简介

    检索器接收 `Query`，执行 `retrieve(query)`，返回 `List<Document>`。以 PgVector 为例，`VectorStoreDocumentRetriever` 将查询转换成 Spring AI 的 `SearchRequest`，交给 Load 阶段用过的 `PgVectorStore.similaritySearch(...)`。业务接口对外收什么请求对象可以自行设计。这里只有向量库调用需要使用框架的 `SearchRequest`。[检索器 API](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/rag/retrieval/search/VectorStoreDocumentRetriever.html)

    ```java
    static DocumentRetriever vectorRetriever(VectorStore store, String knowledgeId) {
        var scope = new FilterExpressionBuilder()
                .eq("knowledge_id", knowledgeId).build(); // 已授权范围，入库时已写此字段。
        return VectorStoreDocumentRetriever.builder()
                .vectorStore(store)          // 项目可以直接传 Load 用过的 PgVectorStore。
                .filterExpression(scope)     // 默认无字段过滤。此例绑定一个知识库。
                .topK(20)                    // 每条查询最多返回 20 片，框架默认 4。
                .similarityThreshold(0.0)    // 默认 0.0，用初始命中观察分数分布。
                .build();                    // retrieve(query) 才会通过向量库计算向量并查询。
    }
    ```

    | 参数 | 控制什么 | 调整 B10 查询时看什么 |
    |---|---|---|
    | `filterExpression` | 哪些记录有资格返回。默认无字段过滤。 | 先落实请求可读的库或文件。如果只有文件名写了“美国历史版”，可以搜文件名。要按 `market='US'` 过滤，就得有粒度正确的字段。 |
    | `topK` | 每次向量查询最多返回几条。默认 4，此例设 20。 | 正确切片在第 8，取 4 会漏掉。3 条问法各取 20，合并前最多 60 条命中，重复切片按 ID 处理。 |
    | `similarityThreshold` | 向量检索的最低相似度门槛，默认 0.0。 | 提高门槛可能连正确的外盒记录也排掉。先看标注样本的分数分布，再选阈值。BM25、RRF 和模型重排分各有量纲。 |

    请求级过滤会优先于检索器默认条件。如果用户又指定“只查此文件”，服务端先把库权限、文件权限与所选文件合成完整条件，再交给各条检索支路。底层 SQL 如何执行过滤由数据库和索引决定。[Spring AI 检索过滤](https://docs.spring.io/spring-ai/reference/api/retrieval-augmented-generation.html#_vectorstoredocumentretriever) · [SearchRequest 默认值](https://docs.spring.io/spring-ai/docs/2.1.x/api/constant-values.html#org.springframework.ai.vectorstore.SearchRequest.DEFAULT_TOP_K)

1. 基本介绍

    检索器接收 `Query`，执行 `retrieve(query)`，返回 `List<Document>`。检索前的改写、翻译和扩展决定用什么问题查；检索器决定使用什么方法查、到哪里查；合并器再将多组结果整理成候选列表。

    ```mermaid
    flowchart TD
        Q[检索前返回 Query] --> R[DocumentRetriever]
        R --> V[向量检索]
        R --> K[全文检索]
        R --> S[结构化检索]
        R --> G[知识图谱检索]
        V --> J[候选合并]
        K --> J
        S --> J
        G --> J
        J --> P[检索后处理]
    ```

    图中的四种基础方法可以择一使用，也可以并行、级联或动态选择。Spring AI 的 `DocumentRetriever` 继承 `Function<Query, List<Document>>`，抽象方法是 `retrieve(Query)`，默认 `apply(Query)` 调用 `retrieve(...)`。因此，下面的业务实现可以用 lambda 或具体实现类表示。`VectorStoreRetriever` 则属于向量库层，接收 `SearchRequest`，两者不是继承关系。[DocumentRetriever 2.1.0 源码](https://github.com/spring-projects/spring-ai/blob/v2.1.0/spring-ai-rag/src/main/java/org/springframework/ai/rag/retrieval/search/DocumentRetriever.java) · [Spring AI RAG](https://docs.spring.io/spring-ai/reference/api/retrieval-augmented-generation.html)

2. 实现类及其来源

    Spring AI 以 2.1.0 为例，Alibaba Extensions 以 2.1.0.1 为例。以下均为 Java 组件。数据库访问工具不是 `DocumentRetriever` 的实现类，业务需要将结果映射成 `Document`。

    | 组件 | Maven 开发包 | 用途与运行条件 |
    |---|---|---|
    | `DocumentRetriever`、`Query`、`VectorStoreDocumentRetriever` | `org.springframework.ai:spring-ai-rag` | 通用检索接口、查询对象、向量检索适配器 |
    | `SearchRequest`、`FilterExpressionBuilder`、`VectorStoreRetriever` | `org.springframework.ai:spring-ai-vector-store` | 向量库查询参数、过滤表达式与查询接口 |
    | `PgVectorStore` | `org.springframework.ai:spring-ai-pgvector-store` | PostgreSQL/pgvector 向量检索，可复用 L 阶段的 Bean |
    | `JdbcTemplate`、`NamedParameterJdbcTemplate` | `org.springframework:spring-jdbc` | 执行全文 SQL、结构化 SQL、文件名查询与证据回查，需已配置 DataSource |
    | `ElasticsearchOperations` | `org.springframework.data:spring-data-elasticsearch` | ES 原生全文查询等；需部署 Elasticsearch |
    | `Neo4jClient` | `org.springframework.data:spring-data-neo4j` | 执行 Cypher，需已有 Neo4j 图谱 |
    | `HybridElasticsearchRetriever`、`HyDeRetriever`、`HyDeTransformer` | `com.alibaba.cloud.ai:spring-ai-alibaba-rag`，可通过 `spring-ai-alibaba-starter-rag` 引入 | 前者连接自建 ES 或云 ES，融合全文与向量；后两者使用配置的模型生成假设文档再查向量库，算法不绑定百炼 |
    | `DashScopeRagDocumentRetriever` | `com.alibaba.cloud.ai:spring-ai-alibaba-dashscope`，可通过 `spring-ai-alibaba-starter-dashscope` 引入 | 百炼托管知识库专用，依赖业务空间 API Key、空间 ID 和知识库或检索服务 ID |
    | `DocumentJoiner`、`ConcatenationDocumentJoiner` | `org.springframework.ai:spring-ai-rag` | 合并多组检索结果，默认实现按 ID 去重并按原分数排序，不是 RRF |

    [Spring AI RAG](https://docs.spring.io/spring-ai/reference/api/retrieval-augmented-generation.html) · [阿里 RAG 组件](https://www.java2ai.com/integration/rag/retrieval-augmented-generation/) · [阿里百炼知识库](https://www.java2ai.com/integration/rag/bailian-knowledge/) · [Spring JDBC](https://docs.spring.io/spring-framework/reference/data-access/jdbc/core.html)

2. 用什么依据找 · 四种检索方法

    | 方法 | 怎么查 | 在美妆知识库里怎样用 | 依赖什么 |
    |---|---|---|---|
    | 向量检索 | 将问题编码成向量，按距离取相近的切片。HNSW 是可选的近似向量索引。 | 用户说“盒子上印的字”，仍可能命中写着“包装标识”的切片。相邻色号、不同版本的描述也可能很相似。 | 查询与入库使用匹配的嵌入模型和配置。候选需保留原文。 |
    | 全文检索 | 分词后用倒排索引找包含相应词项的文件或切片，再按词项相关性排序。 | 文件名里查 `YSL Fusion Ink` 找产品档案，正文里查 `B10` 找标签。两种搜索返回的粒度分别是文件与切片。 | PostgreSQL 可用 `tsvector`、GIN 和 `ts_rank_cd`。Elasticsearch 默认全文评分是 BM25。中文要验证实际分词。色号应作为完整词项可查。 |
    | 结构化检索 | 对已保存的字段做等值、范围或组合查询。可独立返回记录，也可给全文或向量召回加条件。 | 已知文件 ID 时直接查该文件。若报价表有产品、规格、日期和金额，可用 SQL 精确取某天价格及证据 ID。 | 必须有粒度正确的字段。仅在文件名写了“美国历史版”时，标题可参与词项检索。按 `market='US'` 过滤则要求记录确有这个字段。 |
    | 知识图谱检索 | 从已识别的实体沿指定关系查节点和证据。Java 可用 `Neo4jClient` 执行带参数的 Cypher。 | 问“哪些历史版本与这一版共用外盒设计，各有什么原始资料？”可沿“版本 → 外盒设计 ← 其他版本”遍历，再取支持关系的证据切片。 | 建库时已有实体、关系和出处。若资料只存了切片向量，需先建立这些关系。 |

    全文检索是否能查到同义表达，受分词、词典和同义词配置影响。向量、全文哪种召回率更高，要用实际问题和已知证据比较。[Elasticsearch 评分](https://www.elastic.co/docs/solutions/search/ranking) · [PostgreSQL 全文排序](https://www.postgresql.org/docs/17/textsearch-controls.html) · [pgvector 混合检索](https://github.com/pgvector/pgvector#hybrid-search) · [Cypher 模式匹配](https://neo4j.com/docs/cypher-manual/current/clauses/match/)

    **同一句“查 B10”在数据库中可以有三种含义。** 下例假设查询已限定到可读的记录，`body_terms` 是已给正文建立的词项列，`embedding` 是向量列，`$1` 是已算好的查询向量。

    | 查询片段 | 数据库实际比较什么 |
    |---|---|
    | `WHERE body_terms @@ plainto_tsquery('simple', 'B10')` | 这条切片的正文有没有匹配词项。若要按词项相关度排序，可再用 `ts_rank_cd(body_terms, ...)`。 |
    | `WHERE metadata->>'shade' = 'B10'` | 标注的色号是否等于 B10。即使正文没有重复写色号，也可以命中。 |
    | `ORDER BY embedding <=> $1::vector LIMIT 20` | 按与问题向量的余弦距离选出候选，结果中也可能有 B20 等相似说明。 |

3.  多种方法怎样配合 · 三种组织策略

    - 并行混合检索 · 让不同线索各自找证据

        同一个问题分别查正文词项和向量。关键词一路容易抓住 `B10`，向量一路容易找回“外盒标识”的不同表达。两路都在授权范围内独立取候选，即使其中一路为空，另一路的命中仍能进入结果。

        ```mermaid
        flowchart TD
        Q["美国历史版 B10 的外盒怎么写"] --> T["正文词项检索"]
        Q --> V["切片向量检索"]
        T --> F["按切片 ID 融合两份排名"]
        V --> F
        F --> C["候选证据"]
        ```

        **RRF** 根据每条切片在各路的名次计算融合分。假设常数取 60，某切片在两路分别排第 2、第 4，贡献为 `1/62 + 1/64 ≈ 0.0318`。仅在一路排第 1 的切片得 `1/61 ≈ 0.0164`。计算只用名次，无须让 BM25 与余弦相似度采用同一量纲。**0.7 语义 + 0.3 关键词**属于另一种加权方案，应先明确各路分数如何归一化，权重由验证集决定。**模型重排**则读取问题与候选正文再评分，按需接在融合之后。[RRF 定义与计算](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/reciprocal-rank-fusion) · [Elastic 混合检索](https://www.elastic.co/docs/solutions/search/hybrid-search)

    - 级联检索 · 上一步决定下一步能查哪里

        先用一种方法缩小范围，再在这个范围里做更细的检索。“向量广召回 → 关键词过滤 → 元数据筛选”是一种顺序。人工整理过文件名时，也可以先搜标题再查正文。

        ```mermaid
        flowchart TD
        Q["文件名匹配 YSL Fusion Ink"] --> F["候选文件 ID"]
        F --> A["在候选文件中查 B10 外盒切片"]
        Q -->|"标题漏写产品名"| M["目标文件未入选"]
        A --> E["返回原文与来源"]
        ```

        级联适合用户点名产品、文件或手册的查询。它的代价也很具体。如果正确文件第一步漏选，下一级再精确也看不到那个文件。用户明确指定“只查这份文件”时，这个范围应当保留。文件范围只是系统根据标题推测时，可以另开一条全库切片召回。

    - 动态路由 · 根据问题选择一条或多条路径

        路由器可以先用 Java 规则实现。用户已指定文件时走文件内检索。存在可靠报价字段且用户问某日价格时查 SQL。用户问自然语言包装描述时走全文加向量。已有图谱、问题又需要沿关系找证据时，才启用图查询。

        ```mermaid
        flowchart TD
        Q["问题与可用字段"] --> R{"选择检索路径"}
        R -->|"文件已指定"| F["文件内查切片"]
        R -->|"型号和日期齐全，查价格"| S["查询报价记录"]
        R -->|"开放式描述"| H["全文与向量并行"]
        R -->|"跨实体关系"| G["图查询并取出处"]
        ```

        路由选中单路时，直接返回这一路的候选。选中多路时，再统一证据 ID 并融合。路由发生在执行检索之前，路由是否调用模型由项目决定。多查询扩展改变“用几种问法去搜”。并行混合检索改变“同一问法走几种检索方法”。两者可以组合，但请求数也会增加。

        **这一阶段的出口是合并后的候选列表。** 默认 `ConcatenationDocumentJoiner` 按切片 ID 保留首次出现的记录，再按分数降序排。它适合合并同一检索器对多种问法的命中。若正文 BM25 和向量各给一份排名，可在检索器内先做 RRF，再把已经融合的切片交给 Advisor。下一阶段才拿原问题重新审视这些候选。[Spring AI 默认合并器](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/rag/retrieval/join/ConcatenationDocumentJoiner.html)



#### 【检索中】用什么依据找 · 四种基础检索方法

1. 简介

    | 方法 | 实际依据 | 适用场景 | 模型调用 |
    |---|---|---|---|
    | 向量检索 | 向量距离、相似度 | “盒子上印的字”匹配“包装标识” | 普通查询需生成查询向量 |
    | 全文检索 | 倒排索引与词项相关度 | B10、SPF18、型号、文件名 | 无需嵌入模型 |
    | 结构化检索 | 字段等值、范围与组合条件 | 已知文件 ID、市场、日期等 | 查询本身无需模型 |
    | 知识图谱检索 | 实体与关系遍历 | 查询不同历史版本之间的共同外盒设计 | 已有实体 ID 时查询无需模型 |

1. **`VectorStoreDocumentRetriever`：向量检索。** 使用上一章已配置的向量库。下面将授权知识库条件绑定到检索器。

    ```java
    static DocumentRetriever vectorRetriever(VectorStore store, String knowledgeId) {
        var scope = new FilterExpressionBuilder()
                .eq("knowledge_id", knowledgeId) // 等值过滤，值由服务端授权结果提供。
                .build(); // 生成 Filter.Expression，此时没有查询数据库。
        return VectorStoreDocumentRetriever.builder()
                .vectorStore(store) // 必填，无默认值，复用 PgVectorStore Bean。
                .filterExpression(scope) // 默认无过滤；本例只查已授权知识库。
                .topK(20) // 默认 4，每条查询最多返回 20 片。
                .similarityThreshold(0.0) // 默认 0.0，向量相似度门槛。
                .build(); // 创建检索器，不发起查询。
    }

    // store 与 knowledgeId 由应用提供。
    DocumentRetriever vector = vectorRetriever(store, knowledgeId);
    List<Document> denseHits = vector.retrieve(new Query(question));
    // retrieve 内部构建 SearchRequest → similaritySearch → 查询向量化 → 数据库查询。
    ```

    提高阈值可能排掉正确证据；增大 topK 能扩大候选集合，但增加后续处理成本。`Query.context` 中的 `VectorStoreDocumentRetriever.FILTER_EXPRESSION` 优先于默认过滤条件，所以必须由服务端生成完整授权条件，不能任由前端或模型覆盖。下文组合方法假定 `Query.context` 不含不可信的过滤覆盖值。[向量检索配置](https://docs.spring.io/spring-ai/reference/api/retrieval-augmented-generation.html#_vectorstoredocumentretriever) · [PgVectorStore](https://docs.spring.io/spring-ai/reference/api/vectordbs/pgvector.html)

2. **全文检索：使用 `JdbcTemplate` 执行词项查询。** B10 是色号，不需要先生成向量；用倒排索引找正文包含该词项的切片。`keywordOf` 是应用提供的查询词选择函数，例如本次明确搜索 `B10`；真实项目可以用检索前处理结果生成词项，不应把本例的固定 B10 写成所有问题的规则。

    ```java
    static DocumentRetriever keywordRetriever(JdbcTemplate jdbc, String knowledgeId,
            Function<Query, String> keywordOf) {
        return query -> { // 这是 DocumentRetriever.retrieve 的业务实现。
            String words = keywordOf.apply(query); // 取得本次搜索词，不必是完整问句。
            if (words == null || words.isBlank()) return List.of(); // 无词时跳过该支路。
            return jdbc.query("""
                    SELECT v.id, v.content, v.metadata,
                        ts_rank_cd(v.body_terms, s.q) AS score
                    FROM vector_store v
                    CROSS JOIN plainto_tsquery('simple', ?) AS s(q)
                    WHERE v.metadata->>'knowledge_id' = ?
                    AND v.body_terms @@ s.q
                    ORDER BY score DESC, v.id
                    LIMIT 20
                    """, chunkMapper(), words, knowledgeId);
            // query(...) 绑定参数、执行 SQL，RowMapper 将每一行转成 Document。
            // LIMIT 20 是业务设置，无 Spring AI 默认值；此处没有模型调用。
        };
    }

    // 固定测试问题的关键词已经确认是 B10。
    DocumentRetriever keyword = keywordRetriever(jdbc, knowledgeId, q -> "B10");
    List<Document> keywordHits = keyword.retrieve(new Query(question));
    ```

    `plainto_tsquery('simple', ...)` 将输入转换成词项查询，多个有效词之间使用 AND；`@@` 判断是否匹配，`ts_rank_cd` 按匹配及词项距离等信息评分。这里的 PostgreSQL 排序不是 BM25。若采用 Elasticsearch，可通过 Spring Data `ElasticsearchOperations.search(NativeQuery, 实体类型)` 执行 `match`/`multi_match`，把 `SearchHit` 中的原 ID、正文、元数据和得分映射成 Spring AI 文档；该方案需要 ES 索引和一致的字段映射。两种全文方案是并列选择。[PostgreSQL 全文查询](https://www.postgresql.org/docs/17/textsearch-controls.html) · [Spring Data Elasticsearch Operations](https://docs.spring.io/spring-data/elasticsearch/reference/elasticsearch/template.html) · [Elasticsearch 评分](https://www.elastic.co/docs/solutions/search/ranking)

3. **结构化检索：使用 SQL 直接查字段。** 用户已经在界面选择了一份档案，或者后端已确认色号、市场等条件，就可以直接查字段，不一定再计算向量。这里选取 `file_id` 和 `shade` 已明确的例子；若项目不维护 `shade`，不要增加这一条件，改用全文或文件内向量检索。


    ```java
    static DocumentRetriever structuredRetriever(JdbcTemplate jdbc, String knowledgeId,
            String fileId, String shade) {
        // fileId 与 shade 是调用方核验过的业务参数，不是任意 SQL 片段。
        return query -> jdbc.query("""
                SELECT id, content, metadata, 1.0 AS score
                FROM vector_store
                WHERE metadata->>'knowledge_id' = ?
                AND metadata->>'file_id' = ?
                AND metadata->>'shade' = ?
                ORDER BY id
                LIMIT 20
                """, chunkMapper(), knowledgeId, fileId, shade);
        // retrieve 才执行 SQL，返回满足全部条件的切片。
        // 1.0 是本例的固定分，不代表计算出了向量相似度；ORDER BY id 只是确定返回顺序。
    }
    DocumentRetriever structured = structuredRetriever(jdbc, knowledgeId, fileId, "B10");
    List<Document> exactHits = structured.retrieve(new Query(question));
    ```
    这个示例的检索条件全部来自应用，因此 `query` 的文本不参与 SQL；适合确定性的检索请求。结构化条件也可以传给向量检索的 `filterExpression(...)`，实现字段过滤与语义排序。该操作的性能取决于实际字段索引和 SQL 执行计划。

4. **知识图谱检索：`Neo4jClient` 查关系，再回查证据。** 例如用户问“哪些其他历史版本与美国版共用一种外盒设计？”。以下是可选方案，要求项目先建立 `Version`、`Package` 与 `Chunk` 节点、`USES_PACKAGE` 及 `SUPPORTED_BY` 关系。`Chunk.id` 对应 PostgreSQL 中同一条证据的 ID；源版本 ID 已由应用解析并核验。不要把图谱中尚未构建的关系当作现成数据。

    ```mermaid
    flowchart LR
        A[美国历史版] -->|USES_PACKAGE| P[外盒设计]
        B[其他历史版] -->|USES_PACKAGE| P
        B -->|SUPPORTED_BY| C[证据切片 ID]
        C --> D[PostgreSQL 原文]
    ```

    ```java
    static DocumentRetriever graphRetriever(Neo4jClient neo4j, JdbcTemplate jdbc,
            String knowledgeId, String versionId) {
        var namedJdbc = new NamedParameterJdbcTemplate(jdbc); // 支持 :ids 集合参数。
        return query -> {
            var ids = neo4j.query("""
                    MATCH (v:Version)-[:USES_PACKAGE]->(p:Package)
                        <-[:USES_PACKAGE]-(other:Version)-[:SUPPORTED_BY]->(c:Chunk)
                    WHERE v.id = $versionId AND v.knowledge_id = $kb
                    AND other.knowledge_id = $kb AND c.knowledge_id = $kb
                    AND other <> v
                    RETURN DISTINCT c.id AS id
                    ORDER BY id LIMIT 20
                    """) // 定义 Cypher 查询，未执行。
                    .bind(versionId).to("versionId") // 绑定实体 ID，无默认值。
                    .bind(knowledgeId).to("kb") // 绑定已授权库。
                    .fetch().all().stream() // all() 真正访问 Neo4j。
                    .map(row -> (String) row.get("id")) // 获取证据切片 ID。
                    .toList();
            if (ids.isEmpty()) return List.of(); // 不构造空 IN 条件。
            return namedJdbc.query("""
                    SELECT id, content, metadata, 1.0 AS score
                    FROM vector_store
                    WHERE metadata->>'knowledge_id' = :kb AND id::text IN (:ids)
                    ORDER BY id
                    """, Map.of("kb", knowledgeId, "ids", ids), chunkMapper());
            // 通过原 ID 回查实际切片，再次校验知识库范围。
        };
    }

    DocumentRetriever graph = graphRetriever(neo4j, jdbc, knowledgeId, versionId);
    List<Document> graphHits = graph.retrieve(new Query("哪些其他版本共用这种包装？"));
    ```

    以上示例返回图谱关系对应的原始证据，未调用 EmbeddingModel。实体识别、关系抽取和图谱构建是其他工作；没有图谱的知识库不能直接使用此方法。[Neo4jClient](https://docs.spring.io/spring-data/neo4j/reference/appendix/neo4j-client.html) · [Cypher MATCH](https://neo4j.com/docs/cypher-manual/current/clauses/match/)


#### 多种方法怎样配合 · 三种组合策略

1. **并行混合检索：向量与关键词分别召回，再融合。**

    ```mermaid
    flowchart TD
        Q[Query] --> V[向量检索 Top20]
        Q --> K[全文检索 Top20]
        V --> R[RRF 融合]
        K --> R
        R --> D[候选切片 Top20]
    ```

    RRF（Reciprocal Rank Fusion，倒数排名融合） 对同一切片在各路排名的倒数贡献求和。此例常数 `k=60`，第 1 名贡献 `1/61`，第 2 名贡献 `1/62`。它不直接相加向量相似度与全文分数。两路使用同一套原始切片 ID。以下 `rrf` 是业务自定义函数，不是 Spring AI 原生 Joiner。

    ```java
    static List<Document> rrf(List<List<Document>> rankings, int limit) {
        Map<String, Document> byId = new HashMap<>();
        Map<String, Double> scores = new HashMap<>();
        for (var ranking : rankings) {
            Set<String> seen = new HashSet<>(); // 避免同一路内重复计分。
            for (int i = 0; i < ranking.size(); i++) {
                Document d = ranking.get(i);
                if (!seen.add(d.getId())) continue;
                byId.putIfAbsent(d.getId(), d); // 保留原文和出处。
                scores.merge(d.getId(), 1.0 / (60 + i + 1), Double::sum);
            }
        }
        return scores.entrySet().stream()
                .sorted(Map.Entry.<String, Double>comparingByValue().reversed()
                        .thenComparing(Map.Entry::getKey)) // 按融合分降序，同分按 ID。
                .limit(limit) // 业务设定合并后的候选数量。
                .map(e -> {
                    Document d = byId.get(e.getKey());
                    Document hit = d.mutate().score(e.getValue()).build(); // 用融合分替换本次结果分数。
                    hit.setContentFormatter(d.getContentFormatter()); // 保留已有格式化器。
                    return hit;
                }).toList();
    }

    static DocumentRetriever parallelRetriever(DocumentRetriever vector,
            DocumentRetriever keyword, Executor executor) {
        return query -> {
            // executor 由应用配置和管理。supplyAsync 将两路任务提交给同一受控线程池。
            var a = CompletableFuture.supplyAsync(() -> vector.retrieve(query), executor);
            var b = CompletableFuture.supplyAsync(() -> keyword.retrieve(query), executor);
            return rrf(List.of(a.join(), b.join()), 20); // 等待两路，再融合为至多 20 条。
        };
    }

    DocumentRetriever hybrid = parallelRetriever(vector, keyword, retrievalExecutor);
    List<Document> hybridHits = hybrid.retrieve(new Query(question));
    ```

    候选上限和 RRF 常数均是应用配置，不是 Spring AI Builder 的默认值。任一路为空仍可融合另一支路；任一路异常则本例抛出，生产中另行定义超时、降级与异常记录，不能把错误默默当作空命中。若 RAA 还启用多查询扩展，则各问法会调用这个检索器；外层默认 Joiner 不会再累计同 ID 的融合贡献。[RRF 原理](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/reciprocal-rank-fusion)

    **Alibaba 的现成混合检索器。** 若已有 Elasticsearch（正文和向量存于同一 ES 索引），可以使用 `HybridElasticsearchRetriever`，无需自己写两路 SQL 和 RRF。不是百炼专用组件。其 `options`、`client` 和 `embeddingModel` 来自应用配置，ES 集群须支持所选 RRF 功能。本例保留上一稿的 2.1.0.1 构建方式，具体默认值见发布源码；本次未能重新打开该版本源码，故不把未经重验的默认值写成确定结论。

    ```java
    var esHybrid = HybridElasticsearchRetriever.builder()
            .elasticsearchClient(client) // 已配置的 ElasticsearchClient。
            .vectorStoreOptions(options) // 已有索引与向量字段配置。
            .embeddingModel(embeddingModel) // 必须与入库向量空间匹配。
            .topK(10) // 本例最多取 10 条。
            .useRrf(true) // 显式启用 RRF。
            .build(); // 组装检索器。
    var esScope = new FilterExpressionBuilder().eq("knowledge_id", knowledgeId).build();
    var esQuery = Query.builder().text(question)
            .context(Map.of(HybridElasticsearchRetriever.FILTER_EXPRESSION, esScope,
                    HybridElasticsearchRetriever.BM25_FILED, "content"))
            .build(); // 旧稿采用的常量拼写 BM25_FILED；使用对应发布包时核实。
    List<Document> esHits = esHybrid.retrieve(esQuery); // 发起检索。
    ```

    [阿里官方混合检索说明](https://www.java2ai.com/integration/rag/retrieval-augmented-generation/)

2. **级联检索：先找文件，再在文件内查切片。** 这对应人工预标记文件名的方案。不需要为每个业务字段写 AI 抽取器，只需要可靠的 `file_id` 与文件标题索引。

    ```mermaid
    flowchart LR
        Q[Query] --> T[文件名全文检索]
        T --> F[候选 file_id]
        F --> V[候选文件内向量检索]
        V --> D[证据切片]
    ```

    ```java
    static DocumentRetriever cascadeRetriever(VectorStore store, JdbcTemplate jdbc,
            String knowledgeId, Function<Query, String> titleWordsOf) {
        return query -> {
            String titleWords = titleWordsOf.apply(query); // 提供适合搜索文件名的词。
            if (titleWords == null || titleWords.isBlank()) return List.of();
            List<String> ids = jdbc.queryForList("""
                    SELECT f.file_id FROM kb_file f
                    CROSS JOIN plainto_tsquery('simple', ?) AS s(q)
                    WHERE f.knowledge_id = ? AND f.title_terms @@ s.q
                    ORDER BY ts_rank_cd(f.title_terms, s.q) DESC, f.file_id
                    LIMIT 5
                    """, String.class, titleWords, knowledgeId);
            // 第一次查询已结束。5 是业务设置的文件上限。
            if (ids.isEmpty()) return List.of(); // 严格级联未命中则结束，不查全库。
            var f = new FilterExpressionBuilder();
            var scope = f.and(f.eq("knowledge_id", knowledgeId),
                    f.in("file_id", ids.toArray())).build(); // 库权限 AND 文件 ID 列表。
            var request = SearchRequest.builder()
                    .query(query.text()) // 用完整问题向量化，不是只用文件名关键词。
                    .filterExpression(scope) // 默认无过滤，此处必须限制候选文件。
                    .topK(20) // 默认 4，候选文件合计最多 20 片。
                    .similarityThreshold(0.0) // 默认 0.0。
                    .build(); // 创建查询请求。
            return store.similaritySearch(request); // 第二次查询，计算向量并召回切片。
        };
    }

    DocumentRetriever cascade = cascadeRetriever(store, jdbc, knowledgeId, q -> "YSL Fusion Ink");
    List<Document> cascadedHits = cascade.retrieve(new Query(question));
    ```

    文件标题漏词时，这条路径可能完全漏掉正确证据。若文件范围不是用户明确指定的，可以用上一节的 `parallelRetriever(vector, cascade, retrievalExecutor)` 让全库向量与文件级联两路并行；这是另一种混合策略。两路均需遵守真实权限。若希望避免两路重复计算查询向量，可以使用 2.1 的预计算查询向量重载（见向量库相关 API）。

3. **动态路由：根据问题类型选择检索器。** 不需要同时执行所有检索方法。可以先用已有的业务请求参数进行路由；若需要模型识别意图，由应用将其输出验证为有限枚举，不让模型决定授权范围。

    ```mermaid
    flowchart TD
        Q[Query] --> R{识别检索需求}
        R -->|文件已指定且字段已知| S[结构化检索]
        R -->|跨实体关系| G[图谱检索]
        R -->|精确词项| K[全文检索]
        R -->|自然语言| V[向量或混合检索]
        S --> D[返回候选]
        G --> D
        K --> D
        V --> D
    ```

    ```java
    // 业务自定义枚举，不是 Spring AI 内置类型。
    enum RetrievalMode { VECTOR, KEYWORD, STRUCTURED, GRAPH, HYBRID, CASCADE }

    static DocumentRetriever routingRetriever(
            Map<RetrievalMode, DocumentRetriever> routes,
            Function<Query, RetrievalMode> choose) {
        return query -> {
            RetrievalMode mode = choose.apply(query); // 路由器选择策略，默认值由业务规定。
            var target = routes.get(mode); // 根据枚举选已装配好的检索器。
            if (target == null) throw new IllegalArgumentException("未配置检索策略: " + mode);
            return target.retrieve(query); // 只执行被选中的检索器。
        };
    }

    // 下面用已由应用确认的本次检索模式演示，也可换成规则或模型分类器。
    Map<RetrievalMode, DocumentRetriever> routes = Map.of(
            RetrievalMode.VECTOR, vector, RetrievalMode.KEYWORD, keyword,
            RetrievalMode.STRUCTURED, structured, RetrievalMode.GRAPH, graph,
            RetrievalMode.HYBRID, hybrid, RetrievalMode.CASCADE, cascade);
    DocumentRetriever routing = routingRetriever(routes, q -> RetrievalMode.HYBRID);
    List<Document> routedHits = routing.retrieve(new Query(question));
    ```

    这里的固定 HYBRID 只用来展示一次调用，换成基于当前请求的 `choose` 才是真正动态路由。未部署的后端不注册到 routes。实际项目可让服务端根据已验证的文件选择、报价查询条件或关系查询意图来选择策略，未识别时采用混合检索。权限错误不能通过回退到全库检索绕过。


#### 检索后增强 · 从候选里选出能引用的证据

假设前 20 条里已经有美国外盒记录，排第 1 的却是反复写着 `B10` 的零售页。此时再生成一种相似问法，并不能直接判断哪份资料能证明“外盒上怎么写”。检索后处理拿到**用户原始问题和已合并的候选**，可以逐条判断相关性、调整次序，或补上读懂原文所需的表头。接口为 `DocumentPostProcessor.process(query, documents)`。[Spring AI 检索后处理](https://docs.spring.io/spring-ai/reference/api/retrieval-augmented-generation.html#_post_retrieval) · [Advisor 的实际调用顺序](https://github.com/spring-projects/spring-ai/blob/v2.1.0/spring-ai-rag/src/main/java/org/springframework/ai/rag/advisor/RetrievalAugmentationAdvisor.java)

| 操作 | Java 组件 | 实际业务区别 |
|---|---|---|
| 筛选 | `DecisionDocumentFilter`，Spring AI 2.1，使用 `DecisionModel` | 问“这片还要不要留下”。例如检查一条切片是否与所问资料有关。市场和权限有可靠字段时，应在召回时直接限制，节省后续评判。 |
| 重排 | `DecisionDocumentReranker`，Spring AI 2.1，使用 `DecisionModel` | 问“已召回的切片，哪条更能回答原问题”。同样包含 B10，外盒原文通常应排在零售标题前。默认保留全部候选，本例设为最多 3 片。 |
| 补表头、标题或相邻段 | 通过 `DocumentPostProcessor` 实现项目规则 | 一片只有“B10 / 25 ml”时，把同文件、同版本、同一张表的表头带上。查询仅返回授权范围内的相邻内容，并控制发送给模型的总长度。 |

**初排**发生在召回时，例如按向量距离或 BM25 排名。**重排**只在已有候选里重新评估。框架的 `DecisionDocumentReranker` 对每个候选执行决策，将重排分放入 `decision.rerank.score`。因此先看目标证据有没有进候选，再决定是否值得付出逐片评判的成本。对于本例的短追问，后处理收到的是“那 B10 的外盒上怎么写？”。如排序依赖市场、版本，可在召回时落实可靠的范围条件，或由自定义后处理显式使用对话上下文。[2.1.0 重排器](https://github.com/spring-projects/spring-ai/blob/v2.1.0/spring-ai-rag/src/main/java/org/springframework/ai/rag/postretrieval/document/DecisionDocumentReranker.java) · [2.1.0 文档筛选器](https://github.com/spring-projects/spring-ai/blob/v2.1.0/spring-ai-rag/src/main/java/org/springframework/ai/rag/postretrieval/document/DecisionDocumentFilter.java)

#### 从检索后接到生成 · 让回答能回到原文

检索前的增强改变“去搜什么”。这里的 `ContextualQueryAugmenter.augment(query, documents)` 改变“回答模型能看到什么”。默认将各片的 `getText()` 用换行拼接。要让模型回答“B10 PORCELAIN [切片ID]”，就把真实 ID 和原文一起放进上下文，并在应用侧用 ID 回查文件名、页码或图像。若市场、版本只存在元数据里，也要将回答所需的字段加入格式化结果。[2.1.0 上下文增强器](https://github.com/spring-projects/spring-ai/blob/v2.1.0/spring-ai-rag/src/main/java/org/springframework/ai/rag/generation/augmentation/ContextualQueryAugmenter.java)

```java
static ContextualQueryAugmenter augmenter() {
    return ContextualQueryAugmenter.builder()
            .documentFormatter(docs -> docs.stream()
                    .map(d -> "[" + d.getId() + "] " + d.getText())
                    .collect(Collectors.joining("\n\n")))  // 让模型看见可回查的切片 ID。
            .promptTemplate(new PromptTemplate("""
                    根据下列证据回答问题。保留外盒原文，每项事实后附支持它的 [切片ID]。
                    如果证据未写明所问内容，请说明缺少哪项记录。
                    问题：{query}
                    证据：
                    {context}
                    """))
            .allowEmptyContext(false)   // 默认 false。证据为空时使用下方提示。
            .emptyContextPromptTemplate(new PromptTemplate(
                    "请告诉用户，当前知识库没有可用于核实这一问题的资料。"))
            .build();                   // augment(query, docs) 只组装文本。
}
```

| 到达生成前的情况 | 这条链怎样处理 |
|---|---|
| 有切片，且能证明外盒字样 | 将原问题、切片 ID 与原文交给 `ChatModel`。输出可以保留 `B10 PORCELAIN` 原样，并标出引用。 |
| 有切片，但只找到零售商品名 | 列表非空，仍走正常提示。提示词要求指出证据缺哪项，避免用零售页推断外盒印字。 |
| 召回为零，或筛选后为空 | `allowEmptyContext(false)` 是默认值，切换为空上下文提示，随后仍调用回答模型。设为 `true` 会把原问题交给模型自由回答。若产品要求固定回复且跳过模型调用，可在业务编排里根据空结果直接返回。 |
| 检索服务超时 | 业务层按检索异常处理，向用户报告本次查询暂未完成。 |


## RAG 实现

### 组件在当前项目里的位置

当前后端用 Spring AI 2.1.0，OpenAI Starter 已配置 `ChatModel` 和 `EmbeddingModel`。`FirstAppServiceImpl` 通过 `ChatClient` 发送请求。新版教程用 `ApplicationRunner` 在启动时把样本文档导入内存向量库，再把 `QuestionAnswerAdvisor` 注册到知识库客户端。对照现有工程，组件这样接：

1. **导入时准备向量库。** 读取器和切分器产出 `Document`。把这些片段交给 `VectorStore`，由它使用现有的 `EmbeddingModel` 向量化。问答时复用这份索引。
2. **问答时增加检索 Advisor。** `SessionMemoryAdvisor` 提供对话历史，`QuestionAnswerAdvisor` 从向量库取相关资料，给本轮 prompt 加上证据。专用知识库客户端可像教程一样用 `.defaultAdvisors(...)` 注册，复用现有 FirstApp 客户端时可以只在知识库请求上添加。按默认顺序，Session Memory 先记录用户原来的提问，之后才做知识增强。
3. **输出时决定怎么展示证据。** `.call().content()` 只取正文。同步调用如果还要取命中文档，可以通过 `.chatClientResponse()` 读取 Advisor 的上下文，再用文档的元数据组织出处。SSE 可以继续由现有代码输出回答片段，若要展示出处，需要在应用的响应协议中提供来源字段或事件。

[Spring AI QuestionAnswerAdvisor](https://docs.spring.io/spring-ai/reference/api/retrieval-augmented-generation.html#_questionansweradvisor) · [Spring AI ChatClient](https://docs.spring.io/spring-ai/reference/api/chatclient.html) · [Advisor 执行顺序](https://docs.spring.io/spring-ai/reference/api/advisors.html#_advisor_order)

### Spring AI 2.1 类与依赖对照

表中的模块都属于 Maven 的 `org.springframework.ai`，沿用项目的 2.1.0 BOM 管理版本。

| 用途 | 类与包名 | 所在模块或接入依赖 |
| --- | --- | --- |
| ETL 抽象 | `Document`、`DocumentReader`、`DocumentTransformer`、`DocumentWriter` 都在 `org.springframework.ai.document` | `spring-ai-commons` |
| 纯文本读取与 token 切分 | `org.springframework.ai.reader.TextReader`、`org.springframework.ai.transformer.splitter.TokenTextSplitter` | `spring-ai-commons` |
| Markdown 读取 | `org.springframework.ai.reader.markdown.MarkdownDocumentReader` | `spring-ai-markdown-document-reader` |
| PDF 读取 | `PagePdfDocumentReader`、`ParagraphPdfDocumentReader` 都在 `org.springframework.ai.reader.pdf` | `spring-ai-pdf-document-reader` |
| Office 等格式的文本抽取 | `org.springframework.ai.reader.tika.TikaDocumentReader` | `spring-ai-tika-document-reader` |
| 关键词与摘要增强 | `KeywordMetadataEnricher`、`SummaryMetadataEnricher` 都在 `org.springframework.ai.model.transformer` | `spring-ai-model` |
| 向量存储与查询 | `VectorStore`、`VectorStoreRetriever`、`SimpleVectorStore`、`SearchRequest` 都在 `org.springframework.ai.vectorstore` | `spring-ai-vector-store`，引入基础 RAG Advisor 时会一并带入 |
| 基础 RAG | `org.springframework.ai.chat.client.advisor.vectorstore.QuestionAnswerAdvisor` | `spring-ai-vector-store-advisor` |
| 模块化 RAG | `org.springframework.ai.rag.advisor.RetrievalAugmentationAdvisor` | `spring-ai-rag` |
| 召回与重排 | `VectorStoreDocumentRetriever` 在 `org.springframework.ai.rag.retrieval.search`，`DecisionDocumentFilter` 和 `DecisionDocumentReranker` 在 `org.springframework.ai.rag.postretrieval.document` | `spring-ai-rag`，决策组件还要有可用的 `DecisionModel` |
| 向量持久化 | `org.springframework.ai.vectorstore.pgvector.PgVectorStore` | `spring-ai-starter-vector-store-pgvector` |

[Spring AI 2.1.0 BOM](https://github.com/spring-projects/spring-ai/blob/v2.1.0/spring-ai-bom/pom.xml) · [文档读取与 ETL](https://docs.spring.io/spring-ai/reference/api/etl-pipeline.html) · [RAG 模块与依赖](https://docs.spring.io/spring-ai/reference/api/retrieval-augmented-generation.html) · [PGvector 集成](https://docs.spring.io/spring-ai/reference/api/vectordbs/pgvector.html)

### 检索与上下文增强

「在线检索」小节可以先独立跑通。问答接线时，`QuestionAnswerAdvisor` 提供基础向量检索与上下文组装。需要分别装配查询转换、检索器和重排时，使用 `RetrievalAugmentationAdvisor`。最后的 `ContextualQueryAugmenter` 负责把证据正文加入提示词，出处由应用从命中文档元数据中读取。 [Spring AI 模块化 RAG](https://docs.spring.io/spring-ai/reference/api/retrieval-augmented-generation.html#_modules)

### 基础问答的最小接线（QuestionAnswerAdvisor）

下面用 `QuestionAnswerAdvisor` 给现有 FirstApp 接一个基础问答入口。假设 `vectorStore` 已完成入库，`chatClient` 是现有 FirstApp 的客户端，`conversationId` 是当前会话 ID。模块化检索的完整构建见上文「从创建组件到完成一次检索」。 [Spring AI 基础 RAG Advisor](https://docs.spring.io/spring-ai/reference/api/retrieval-augmented-generation.html#_questionansweradvisor)

```java
var ragAdvisor = QuestionAnswerAdvisor.builder(vectorStore)
        .searchRequest(SearchRequest.builder().topK(3).build())
        .build();

var response = chatClient.prompt()
        .user(question)
        .advisors(SessionAdvisors.session(conversationId))
        .advisors(ragAdvisor)
        .call()
        .chatClientResponse();

var hits = response.context().get(QuestionAnswerAdvisor.RETRIEVED_DOCUMENTS);
```

## 工具调用

### Tool Calling 的实现原理与组件

1. 简介
    **Tool Calling（工具调用）让模型在回答过程中，请求应用执行一个具体的函数。** 以 Spring AI 2.1.0 为例，模型负责选择工具、填写参数，Java 应用负责执行方法，`ToolCallingAdvisor` 负责把执行结果送回模型。理解这套机制，可以顺着三个问题看：**模型怎么知道有哪些工具？模型选中工具后谁来执行？执行完谁决定是否继续？** [docs.spring.io](https://docs.spring.io/spring-ai/reference/api/tools.html?utm_source=chatgpt.com)

2. 整体架构图

    ```mermaid
    flowchart TD
        A["ChatClient · 用户请求"] --> B["Prompt · 用户消息与历史消息"]

        subgraph REG["① 工具定义与注册 · Tool Registration"]

            subgraph DEF["工具定义方式"]
                direction LR
                D1["@Tool / @ToolParam"]
                D2["Function / BiFunction<br/>Supplier / Consumer"]
                D3["自定义 ToolCallback"]
            end

            subgraph CALLBACK["工具封装"]
                direction LR
                C1["MethodToolCallback<br/>方法反射封装"]
                C2["FunctionToolCallback<br/>函数式接口封装"]
            end

            D1 --> T["ToolCallbacks.from()"]
            T --> C1
            D2 --> C2

            C1 & C2 & D3 --> C["ToolCallback<br/>统一工具接口"]

            C --> TD["ToolDefinition<br/>名称、描述、JSON Schema"]
            C --> TM["ToolMetadata<br/>直接返回、人工审批"]

            C --> P["ToolCallbackProvider<br/>可选的批量提供方式"]

            C --> R[".tools() / .defaultTools()"]
            P --> R

            R --> O["ToolCallingChatOptions<br/>本轮可用工具列表"]

            CT[".toolContext()"] --> O
        end

        B --> REQ["ChatClientRequest"]
        O --> REQ

        subgraph TCA["ToolCallingAdvisor · 工具调用循环"]

            subgraph MODEL["② 模型调用 · Model Invocation"]

                CH["CallAdvisorChain / StreamAdvisorChain<br/>nextCall() / nextStream()"]

                CH --> M["ChatModel<br/>call() / stream()"]

                M --> API["大模型 API<br/>消息 + 工具定义"]

                API --> CR["ChatResponse"]

                CR --> G["Generation"]
                G --> AM["AssistantMessage"]

                AM --> CHECK{"ToolExecutionEligibilityChecker<br/>是否需要执行工具？"}

            end

            subgraph EXEC["③ 工具解析与执行 · Tool Execution"]

                MAN["ToolCallingManager<br/>executeToolCalls()"]

                MAN --> DM["DefaultToolCallingManager"]

                DM --> TCALL["AssistantMessage.ToolCall<br/>id、name、arguments"]

                TCALL --> FIND["从本轮 ToolCallback 列表<br/>按工具名称查找"]

                FIND --> EXIST{"找到对应工具？"}

                EXIST -->|是| SAFE["执行条件检查<br/>调用次数限制、人工审批"]

                EXIST -->|否| RES["ToolCallbackResolver<br/>可选的名称解析回退"]

                RES --> SAFE

                SAFE -->|允许执行| CALL["ToolCallback.call<br/>arguments, ToolContext"]

                CALL --> MC["MethodToolCallback"]
                CALL --> FC["FunctionToolCallback"]
                CALL --> CC["自定义 ToolCallback"]

                MC --> J["参数反序列化<br/>反射执行 Java Method"]

                FC --> F["参数反序列化<br/>执行 Java 函数"]

                J & F --> RESULT["Java 返回对象"]

                RESULT --> CONV["ToolCallResultConverter<br/>结果序列化"]

                CONV --> STR["String · 工具执行结果"]
                CC --> STR

                CALL -. 执行异常 .-> ERR["ToolExecutionExceptionProcessor"]

                ERR -->|转换为工具错误响应| STR

            end

            subgraph RET["④ 工具结果处理 · Tool Response"]

                STR --> TR["ToolResponseMessage.ToolResponse<br/>id、name、responseData"]

                TR --> TRM["ToolResponseMessage"]

                TRM --> TER["ToolExecutionResult<br/>conversationHistory / returnDirect"]

                TER --> DIRECT{"returnDirect？"}

                DIRECT -->|false| HISTORY["更新本轮消息历史<br/>AssistantMessage + ToolResponseMessage"]

                HISTORY --> NEXT["构建下一次 ChatClientRequest"]

            end

            CHECK -->|是| MAN
            NEXT --> CH

        end

        REQ --> CH

        TD -. 提供工具定义 .-> API
        TM -. 提供执行属性 .-> SAFE
        O -. 提供可用工具 .-> FIND
        CT -. 提供应用侧上下文 .-> CALL

        CHECK -->|否| FINAL["返回 ChatClientResponse"]
        DIRECT -->|true| FINAL

        SAFE -->|需要人工审批| WAIT["退出当前循环<br/>由应用处理审批"]
        SAFE -->|达到限制且终止| STOP["返回限制响应"]

        WAIT --> FINAL
        STOP --> FINAL

        FINAL --> OUT[".content() / .chatResponse()<br/>.chatClientResponse()"]

        style REG fill:#3b82f610,stroke:#3b82f6
        style MODEL fill:#0d948810,stroke:#0d9488
        style EXEC fill:#f59e0b10,stroke:#d97706
        style RET fill:#8b5cf610,stroke:#8b5cf6
    ```

### 工具定义 · 模型怎么知道有哪些工具

1. 简介

    Spring AI 2.1.0 提供**三种常用定义方式**，另外开放了一个底层接口供自定义实现。选哪一种，主要看你手里已有的是普通 Java 方法、函数式对象，还是一套需要自行接入的调用协议。[docs.spring.io](https://docs.spring.io/spring-ai/reference/api/tools.html?utm_source=chatgpt.com)

    | 定义方式 | 适合什么情况 | 谁负责把模型参数转换成 Java 入参 |
    |---|---|---|
    | **① `@Tool` 注解** | 方法由自己维护，希望把工具说明直接写在方法上 | Spring AI 自动创建的 `MethodToolCallback` |
    | **② `MethodToolCallback` 编程式定义** | 已有一个普通方法，希望在接入时指定工具名、说明和执行对象 | 手动构建的 `MethodToolCallback` |
    | **③ `FunctionToolCallback` 函数式定义** | 已有 `Function`、`Supplier` 等函数式对象或方法引用 | `FunctionToolCallback`，按指定的输入类型转换 |
    | **④ 直接实现 `ToolCallback`** | 已有自定义协议，或需要自己控制 JSON 解析、调用分发和结果格式 | 自定义实现的 `call(...)` |

    这四种写法最终都要回答同样的两个问题。**模型需要什么信息才能发起调用？Java 收到调用后执行哪段代码？** 第一个问题由 `ToolDefinition` 回答，第二个问题由 `ToolCallback.call(...)` 回答。下面用同一个日期差工具把它们串起来。[docs.spring.io](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/tool/definition/ToolDefinition.html?utm_source=chatgpt.com)

1. **注解方式** · 用 `@Tool` 声明自己维护的方法

    先把日期运算写成普通 Java 代码。四个示例共用这一段，输入 `2024-02-28`、`2024-03-01`，计算结果都是 `2`。

    ```java
    import java.time.LocalDate;
    import java.time.temporal.ChronoUnit;

    class DateMath {
        public static long between(String start, String end) {
            return ChronoUnit.DAYS.between(LocalDate.parse(start), LocalDate.parse(end));
        }
    }
    ```

    如果可以直接维护工具类，给方法加 `@Tool`，给参数加 `@ToolParam` 即可。方法型示例假定 Java 编译时保留了参数名（`-parameters`），这样反射可以读到 `start` 和 `end`。[docs.spring.io](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/tool/annotation/Tool.html?utm_source=chatgpt.com)

    ```java
    import org.springframework.ai.tool.annotation.Tool;
    import org.springframework.ai.tool.annotation.ToolParam;

    class DateTools {

        // 工具名默认取方法名 daysBetween。description 帮助模型判断何时使用它。
        @Tool(description = "计算从开始日期到结束日期经过的天数，同一天返回 0")
        public long daysBetween(
                @ToolParam(description = "开始日期，格式 yyyy-MM-dd") String start,
                @ToolParam(description = "结束日期，格式 yyyy-MM-dd") String end) {

            return DateMath.between(start, end);
        }
    }
    ```

    **加完注解，模型怎样才看得到？** 应用把 `new DateTools()` 传给 `.tools(...)` 后，框架读取标注的方法，把它们转换成回调，再把工具定义随请求交给模型。也可以先用 `ToolCallbacks.from(...)` 将这一步展开，分别检查工具说明和执行结果。[docs.spring.io](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/support/ToolCallbacks.html?utm_source=chatgpt.com)

    ```java
    import org.springframework.ai.support.ToolCallbacks;
    import org.springframework.ai.tool.ToolCallback;
    import org.springframework.ai.tool.definition.ToolDefinition;

    ToolCallback callback = ToolCallbacks.from(new DateTools())[0]; // 示例类只有一个工具。
    ToolDefinition definition = callback.getToolDefinition();      // 取出模型可见的说明。

    String name = definition.name();           // daysBetween
    String purpose = definition.description(); // 工具何时使用、能计算什么
    String schema = definition.inputSchema();  // JSON Schema，描述 start、end 和必填项

    // 直接在 Java 中执行回调，可以独立验证参数绑定与日期计算，无需请求模型。
    String result = callback.call("""
            {"start":"2024-02-28","end":"2024-03-01"}
            """);                              // 返回字符串 "2"
    ```

    这里值得区分两种 JSON。`inputSchema()` 描述的是**允许传什么**，例如 `start` 是一个必填字符串。`call(...)` 收到的是**这一次实际传了什么**，例如 `"start":"2024-02-28"`。`@ToolParam` 里的日期格式说明帮助模型填写参数，真正解析并检查日期的是 `LocalDate.parse(...)`。[docs.spring.io](https://docs.spring.io/spring-ai/reference/api/tools.html?utm_source=chatgpt.com)

    **注解属性速查**

    | 属性 | 默认值 | 实际作用 |
    |---|---|---|
    | `@Tool.name` | `""`，使用 Java 方法名 | 模型请求调用时使用的名称。同一请求中的工具名须唯一。 |
    | `@Tool.description` | `""`，使用 Java 方法名 | 告诉模型工具能做什么、什么时候调用。方法名较抽象时，应写明用途。 |
    | `@ToolParam.description` | `""` | 说明参数含义、单位、格式。例如“开始日期，格式 yyyy-MM-dd”。 |
    | `@ToolParam.required` | `true` | 标记输入 Schema 中的必填项。设为 `false` 后，Java 方法也应能处理参数缺失的情况。 |
    | `@Tool.returnDirect` | `false` | 默认将结果送回模型组织回答。设为 `true` 可将工具结果直接返回调用方；同一轮调用多个工具时，需全部开启才会直接返回。 |
    | `@Tool.resultConverter` | `DefaultToolCallResultConverter.class` | 指定谁将 Java 返回值转换为工具响应字符串。 |
    | `@Tool.requiresConfirmation` | `false` | **2.1.0 新增。** 设为 `true` 时，默认工具管理器会等待应用提交确认决定再处理调用。 |

    `@Tool` 和 `@ToolParam` 均自 **1.0.0** 提供。[docs.spring.io](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/tool/annotation/Tool.html?utm_source=chatgpt.com)

2. 方法方式 · 用 `MethodToolCallback` 接入已有 Java 方法

    现在假设已有的工具库只提供 `DateMath.between(...)`。它的源码可以原样保留，应用在接入时决定向模型公开的名称是 `daysBetween`。这里需要做两件事：先构建**工具说明**，再绑定**真正执行的方法**。[docs.spring.io](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/tool/support/ToolDefinitions.html?utm_source=chatgpt.com)

    ```java
    import java.lang.reflect.Method;
    import org.springframework.ai.tool.ToolCallback;
    import org.springframework.ai.tool.method.MethodToolCallback;
    import org.springframework.ai.tool.support.ToolDefinitions;

    static ToolCallback methodTool() throws NoSuchMethodException {
        // 1. 按 Java 方法名和参数类型，定位真正执行的 public 方法。
        Method method = DateMath.class.getMethod("between", String.class, String.class);

        // 2. 从方法签名生成输入 Schema，再指定模型看到的名称和说明。
        var definition = ToolDefinitions.builder(method)
                .name("daysBetween")
                .description("计算两个 yyyy-MM-dd 日期之间经过的天数，同一天返回 0")
                .build();

        // 3. 将工具说明与执行入口绑定成一个回调。
        return MethodToolCallback.builder()
                .toolDefinition(definition) // 模型看到 daysBetween。
                .toolMethod(method)         // Java 实际调用 DateMath.between(...)。
                .build();                   // 本例是静态方法，可以省略 toolObject。
    }
    ```

    如果 `between` 是某个服务对象的**实例方法**，构建时还要加 `.toolObject(service)`，框架才知道在哪个实例上调用它。若方法签名和已有注解提供的信息已经够用，`ToolDefinitions.from(method)` 可以直接生成定义。注意两个相近的名字：**`ToolDefinitions.from(method)` 返回工具说明，`ToolCallbacks.from(object)` 返回可执行的回调数组。** [docs.spring.io](https://docs.spring.io/spring-ai/reference/api/tools.html?utm_source=chatgpt.com)

3. 函数方式 · 用 `FunctionToolCallback` 接入函数式对象

    日期差有两个业务参数，Java 的 `Function<I,O>` 只有一个输入位置，因此可以用一个 `DateRange` 同时承载两个日期。这样模型仍然填写 `start`、`end`，Java 函数收到的是一个已经构造好的 `DateRange`。[docs.spring.io](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/tool/function/FunctionToolCallback.html?utm_source=chatgpt.com)

    ```java
    import java.util.function.Function;
    import org.springframework.ai.tool.ToolCallback;
    import org.springframework.ai.tool.annotation.ToolParam;
    import org.springframework.ai.tool.function.FunctionToolCallback;

    record DateRange(
            @ToolParam(description = "开始日期，格式 yyyy-MM-dd") String start,
            @ToolParam(description = "结束日期，格式 yyyy-MM-dd") String end) {}

    static ToolCallback functionTool() {
        Function<DateRange, Long> calculate =
                range -> DateMath.between(range.start(), range.end());

        return FunctionToolCallback.builder("daysBetween", calculate)
                .description("计算从开始日期到结束日期经过的天数，同一天返回 0")
                .inputType(DateRange.class) // 用这个类型生成 Schema，并将输入 JSON 读成 DateRange。
                .build();                   // 得到可注册的 FunctionToolCallback。
    }
    ```

    这条链里，`.inputType(DateRange.class)` 同时服务于**定义和执行**。定义时框架据此生成字段说明，执行时框架据此还原 Java 对象。需要精确指定给模型看的 Schema 时，Builder 还提供 `.inputSchema(...)`。[docs.spring.io](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/tool/function/FunctionToolCallback.Builder.html?utm_source=chatgpt.com)

    | 支持的 Java 接口 | 模型提供什么 | 适合的工具 |
    |---|---|---|
    | `Function<I,O>` | 一个输入对象 `I` | 给定起止日期，返回天数。 |
    | `BiFunction<I,ToolContext,O>` | 一个输入对象 `I`；第二个参数由应用提供 | 根据输入日期和应用传入的用户时区计算结果。两个日期仍放在 `I` 中。 |
    | `Supplier<O>` | 无业务输入 | 读取服务器当前时间。 |
    | `Consumer<I>` | 一个输入对象 `I` | 接收一条记录并执行操作，Java 函数本身无返回值。 |

    `FunctionToolCallback` 自 **1.0.0** 提供。`ToolContext` 里的时区、租户 ID 等值可以由应用通过 `.toolContext(...)` 传入，工具执行时直接读取。[docs.spring.io](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/tool/function/FunctionToolCallback.html?utm_source=chatgpt.com)

4. 底层扩展 · 直接实现 `ToolCallback`

    如果工具已经有自己的调用协议，例如收到 JSON 后需要转发给另一个服务，可以直接实现 `ToolCallback`。最小实现只需覆盖两个方法：`getToolDefinition()` 提供说明，`call(String)` 处理原始 JSON 并返回结果。下面仍做日期运算，便于看到前两种内置回调替你完成了哪些工作。[docs.spring.io](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/tool/ToolCallback.html?utm_source=chatgpt.com)

    ```java
    import org.springframework.ai.tool.ToolCallback;
    import org.springframework.ai.tool.definition.ToolDefinition;
    import org.springframework.ai.util.json.schema.JsonSchemaGenerator;
    import tools.jackson.databind.json.JsonMapper;

    class DateCallback implements ToolCallback {

        private final JsonMapper mapper = JsonMapper.builder().build();

        private final ToolDefinition definition = ToolDefinition.builder()
                .name("daysBetween")
                .description("计算两个 yyyy-MM-dd 日期之间经过的天数，同一天返回 0")
                .inputSchema(JsonSchemaGenerator.generateForType(DateRange.class))
                .build();

        @Override
        public ToolDefinition getToolDefinition() {
            return definition; // 准备模型请求时，框架从这里取得工具说明。
        }

        @Override
        public String call(String toolInput) {
            DateRange range = mapper.readValue(toolInput, DateRange.class); // 自己解析输入。
            long days = DateMath.between(range.start(), range.end());      // 自己选择执行逻辑。
            return Long.toString(days);                                    // 自己决定输出格式。
        }
    }
    ```

    `getToolMetadata()` 和 `call(String, ToolContext)` 都有默认实现。自定义工具需要读取应用上下文时，可以再覆盖带 `ToolContext` 的重载。`JsonSchemaGenerator.generateForType(...)` 用 Java 类型生成 Schema；对应的方法型入口叫 `generateForMethodInput(method)`。[docs.spring.io](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/tool/ToolCallback.html?utm_source=chatgpt.com)

5. 定义完成后 · 四种写法怎样进入同一次模型请求

    下面四行是四种**可替换的注册写法**。因为示例公开的名称都叫 `daysBetween`，每次选其中一行即可。`.tools(...)` 支持带注解的普通对象、已经构建好的 `ToolCallback`，也支持批量提供工具的 `ToolCallbackProvider`。[docs.spring.io](https://docs.spring.io/spring-ai/reference/api/tools.html?utm_source=chatgpt.com)

    ```java
    // 假设 chatModel 支持工具调用。选择上述任一工具作为本次请求的输入。
    Object tool = new DateTools();       // ① 注解对象
    // Object tool = methodTool();       // ② 已绑定 Java 方法的回调
    // Object tool = functionTool();     // ③ 已绑定 Java 函数的回调
    // Object tool = new DateCallback(); // ④ 自定义回调

    String answer = ChatClient.create(chatModel)
            .prompt()                    // 创建本次请求。
            .user("请用工具计算，2024-02-28 到 2024-03-01 相差几天？")
            .tools(tool)                 // 把所选工具加入本次模型可用的工具集合。
            .call()                      // 选择同步调用方式。
            .content();                  // 触发调用，等待工具循环结束并取得回答正文。
    ```

    若每次请求都使用同一套工具，可在 `ChatClient.builder(chatModel)` 上调用 `.defaultTools(...)`。2.1.0 中，请求级 `.tools(...)` 会追加到客户端默认集合。把回调声明为 `@Bean` 则方便注入和复用，具体哪次模型请求能看到它，仍由注册位置决定。[docs.spring.io](https://docs.spring.io/spring-ai/reference/api/tools.html?utm_source=chatgpt.com)

6. 工具定义与注册组件速查

    工具注解、定义和回调的核心 Maven 开发包是 `org.springframework.ai:spring-ai-model`，客户端入口是 `org.springframework.ai:spring-ai-client-chat`。上述三个常用定义入口 `@Tool`、`MethodToolCallback`、`FunctionToolCallback` 均自 **1.0.0** 提供。[central.sonatype.com](https://central.sonatype.com/artifact/org.springframework.ai/spring-ai-model?utm_source=chatgpt.com)

    | 组件 | 在哪一步用 | 解决什么问题 |
    |---|---|---|
    | `ToolDefinition` / `DefaultToolDefinition` | 描述工具 | 保存模型可见的 `name`、`description`、`inputSchema`。后者是默认实现。[docs.spring.io](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/tool/definition/ToolDefinition.html?utm_source=chatgpt.com) |
    | `ToolDefinitions` / `JsonSchemaGenerator` | 生成说明 | 前者从 Java `Method` 生成完整工具定义。后者专门生成输入 Schema，可接收方法或 Java 类型。[docs.spring.io](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/tool/support/ToolDefinitions.html?utm_source=chatgpt.com) |
    | `ToolCallback` | 封装单个工具 | 同时提供说明入口和执行入口。`MethodToolCallback`、`FunctionToolCallback` 是两个内置实现。[docs.spring.io](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/tool/ToolCallback.html?utm_source=chatgpt.com) |
    | `ToolMetadata` / `DefaultToolMetadata` | 配置执行行为 | 保存 `returnDirect`、`requiresConfirmation` 等框架执行属性。编程式定义可通过 `.toolMetadata(...)` 设置。[docs.spring.io](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/tool/metadata/ToolMetadata.html?utm_source=chatgpt.com) |
    | `ToolCallResultConverter` / `DefaultToolCallResultConverter` | 执行后转换结果 | 方法或函数返回 `long`、对象、列表后，转换器把它变成工具响应字符串。编程式入口为 `.toolCallResultConverter(...)`。[docs.spring.io](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/tool/execution/DefaultToolCallResultConverter.html?utm_source=chatgpt.com) |
    | `ToolContext` | 补充运行时输入 | 应用直接向工具传递时区、租户 ID 等上下文。模型只需填写公开 Schema 中的业务参数。[docs.spring.io](https://docs.spring.io/spring-ai/reference/api/tools.html?utm_source=chatgpt.com) |
    | `ToolCallbacks` | 转换工具对象 | `ToolCallbacks.from(new DateTools())` 返回 `ToolCallback[]`。一个类声明多个工具时，可以逐个检查名称和 Schema。[docs.spring.io](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/support/ToolCallbacks.html?utm_source=chatgpt.com) |
    | `ToolCallbackProvider` | 批量提供工具 | `MethodToolCallbackProvider` 从带注解的方法建立一批回调；`StaticToolCallbackProvider` 包装一批已有回调。统一出口是 `getToolCallbacks()`。[docs.spring.io](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/tool/ToolCallbackProvider.html?utm_source=chatgpt.com) |
    | `ToolCallbackResolver` | 运行时按名称查找 | `resolve(name)` 用于从已知工具中按名查找。本轮已显式注册的工具可以直接匹配；2.1.0 默认关闭对本轮集合之外工具的名称回退。[docs.spring.io](https://docs.spring.io/spring-ai/reference/api/tools.html?utm_source=chatgpt.com) |

    回到标题里的问题：**模型知道有哪些工具，是因为本次请求携带了这些工具的 `ToolDefinition`。** 当它返回 `daysBetween` 和两个日期时，应用才会找到对应的 `ToolCallback` 执行。要单独验证自己定义的工具，最直接的两个入口就是 **`getToolDefinition().inputSchema()` 看模型该怎么填，`call(json)` 看 Java 实际怎么算**。[docs.spring.io](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/tool/ToolCallback.html?utm_source=chatgpt.com)

#### 二、工具注册 · 一次完整的调用怎么写

下面的 `chatModel` 是一个支持工具调用的 `ChatModel`。从构建客户端到取得回答，完整的同步调用链如下。[docs.spring.io](https://docs.spring.io/spring-ai/reference/api/tools.html?utm_source=chatgpt.com)

```java
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.chat.model.ChatModel;

static String ask(ChatModel chatModel) {
    ChatClient client = ChatClient.builder(chatModel) // 选择与哪个模型通信。
            .build();                                // 构建客户端，此时没有请求模型。

    return client.prompt()                           // 创建本次请求。
            .user("请用工具计算，2024-02-28 到 2024-03-01 相差几天？")
            .tools(new DateTools())                  // 把这个对象上标注的工具加入本次请求。
            .call()                                  // 选择同步调用方式。
            .content();                              // 触发执行，等待工具循环结束，取最终回答正文。
}
```

这里有两个容易混在一起的 `call`。**`ChatClient` 链上的 `.call()` 选择同步模式，`ToolCallback.call(...)` 才执行 Java 工具。** 如果希望同一个客户端的每次请求都能使用 `DateTools`，可以在 `build()` 前调用 `.defaultTools(new DateTools())`。在 2.1.0 中，请求上的 `.tools(...)` 会在客户端默认工具的基础上追加。[docs.spring.io](https://docs.spring.io/spring-ai/reference/api/chatclient.html?utm_source=chatgpt.com)

#### 三、工具执行 · 从第一次模型响应到最终回答

上面的 Java 代码只取了一次 `.content()`，内部却可能请求模型多次。图中展示默认的结果回传路径。[docs.spring.io](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/chat/client/advisor/ToolCallingAdvisor.html?utm_source=chatgpt.com)

```mermaid
flowchart TD
    A["ChatClient 收到问题和可用工具"] --> B["ToolCallingAdvisor 经 ChatModel 请求模型"]
    B --> C{"模型返回什么？"}
    C -->|"普通回答"| D["结束，返回回答"]
    C -->|"工具名和参数"| E["ToolCallingManager 找到对应的 ToolCallback"]
    E --> F["MethodToolCallback 执行 Java 方法"]
    F --> G["把工具调用及其结果加入本轮消息"]
    G --> B
```

用刚才的日期问题走一遍，就能看到各组件之间实际传的是什么。

| 顺序 | 谁在工作 | 本步的输入与输出 |
|---|---|---|
| 1 | `ChatModel` | 把用户问题和工具定义发给模型。模型可以直接回答，也可以请求调用 `daysBetween`。[docs.spring.io](https://docs.spring.io/spring-ai/reference/api/tools/chatmodel-tool-calling.html?utm_source=chatgpt.com) |
| 2 | 模型 → `AssistantMessage` | 假设模型选择调用工具，响应中会带调用 ID、工具名 `daysBetween` 和参数 `{"start":"2024-02-28","end":"2024-03-01"}`。此时 Java 方法还没有执行。[docs.spring.io](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/chat/messages/AssistantMessage.ToolCall.html?utm_source=chatgpt.com) |
| 3 | `ToolCallingAdvisor` → `ToolCallingManager` | Advisor 发现工具请求，调用 `executeToolCalls(prompt, response)`。默认实现 `DefaultToolCallingManager` 按工具名查找本次请求中的回调并执行。[docs.spring.io](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/model/tool/ToolCallingManager.html?utm_source=chatgpt.com) |
| 4 | `MethodToolCallback` | 将两个日期字符串传给 Java 方法。方法返回 `2`，结果转换器把它转成工具响应内容。`ToolResponseMessage` 携带该结果，通过调用 ID 对应到刚才的请求。[docs.spring.io](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/tool/method/MethodToolCallback.html?utm_source=chatgpt.com) |
| 5 | `ToolCallingAdvisor` → `ChatModel` | 把原问题、模型发出的工具请求和工具结果一起送回模型。模型据此回答“两天”。如果模型又请求另一个工具，就继续循环。[docs.spring.io](https://docs.spring.io/spring-ai/reference/api/tools/chatmodel-tool-calling.html?utm_source=chatgpt.com) |

所以，这个例子走完默认路径是 **两次模型调用、一次 Java 方法调用**。第一次模型调用决定“用哪个工具、填什么参数”，第二次模型调用根据真实结果组织回答。若模型第一轮就直接回答，Java 工具的执行次数就是零。[docs.spring.io](https://docs.spring.io/spring-ai/reference/api/tools.html?utm_source=chatgpt.com)

#### 四、组件与版本速查

下表按 Spring AI 官方 Java API 的 `Since` 标记列版本。Maven `groupId` 均为 `org.springframework.ai`。[GitHub](https://github.com/spring-projects/spring-ai/blob/main/pom.xml?utm_source=chatgpt.com)

| 组件 | Maven `artifactId` | 加入版本 | 主要职责 |
|---|---|---|---|
| `@Tool`、`@ToolParam` | `spring-ai-model` | 1.0.0 | 声明工具及参数。参数默认必填。[docs.spring.io](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/tool/annotation/Tool.html?utm_source=chatgpt.com) |
| `ToolDefinition`、`ToolCallback` | `spring-ai-model` | 1.0.0 | 前者描述工具契约，后者提供取得定义和执行工具的统一入口。[docs.spring.io](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/tool/definition/ToolDefinition.html?utm_source=chatgpt.com) |
| `MethodToolCallback`、`FunctionToolCallback` | `spring-ai-model` | 1.0.0 | 分别把 Java 方法和函数式对象适配成工具。[docs.spring.io](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/tool/method/MethodToolCallback.html?utm_source=chatgpt.com) |
| `ToolCallingManager`、`ToolExecutionResult` | `spring-ai-model` | 1.0.0 | 前者执行本轮工具请求，后者提供包含工具结果的消息历史，以及是否直接返回的标志。[docs.spring.io](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/model/tool/ToolCallingManager.html?utm_source=chatgpt.com) |
| `ToolCallingAdvisor` | `spring-ai-client-chat` | **2.0.0** | 在 `ChatClient` 的 Advisor 链中驱动整个循环。使用默认配置并注册工具时，由框架自动接入。[docs.spring.io](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/chat/client/advisor/ToolCallingAdvisor.html?utm_source=chatgpt.com) |

读代码时还有两个开关值得认出来。**`@Tool(returnDirect = true)`** 控制执行之后怎么办，默认 `false`，即把结果送回模型。如果同一轮请求了多个工具，只有它们全部设为 `true` 时才直接返回。**`@Tool(requiresConfirmation = true)`** 控制执行之前怎么办，这是 **2.1.0** 加入的属性，默认 `false`；开启后，默认管理器会暂停，等待应用提交确认决定。[docs.spring.io](https://docs.spring.io/spring-ai/reference/api/tools.html?utm_source=chatgpt.com)

### 工具执行 · 从第一次模型响应到最终回答

沿用上一节的问题：“2024-02-28 到 2024-03-01 相差几天？结束日期是星期几？”客户端可以看到四个日期工具。假设模型在第一次回复里选了 `daysBetween` 和 `dayOfWeek`，两者都采用默认值 `returnDirect = false`。这条路径会有 **两次模型调用、两次 Java 工具调用**。第二次请求模型时，两个计算结果都已经在消息历史里。[Spring AI 工具调用循环](https://docs.spring.io/spring-ai/reference/api/tools/chatmodel-tool-calling.html)

1. **谁驱动工具调用循环**

    `ChatClient` 注册工具后，默认由 `ToolCallingAdvisor` 驱动循环。`ChatModel` 每次向模型发出一个请求，`ToolCallingManager` 执行一次回复中请求的那一批工具。图中的 `ToolCall` 可以有多项，同一工具也可以用不同参数被请求多次。[工具调用架构](https://docs.spring.io/spring-ai/reference/api/tools.html) · [ToolCallingManager API](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/model/tool/ToolCallingManager.html)

    ```mermaid
    flowchart TD
        C["ChatClient 发起请求"] --> A["ToolCallingAdvisor 进入下一段调用链"]
        A --> M["ChatModel 返回 ChatResponse"]
        M --> H{"hasToolCalls()"}
        H -->|"否"| F["返回模型回答"]
        H -->|"是，一项或多项"| B["ToolCallingManager.executeToolCalls()"]
        B -->|"本批获准执行"| K["逐项按工具名找到 ToolCallback"]
        subgraph G["同一条模型回复请求的两项工具"]
            D["MethodToolCallback 调用 daysBetween"]
            W["FunctionToolCallback 调用 dayOfWeek"]
        end
        K --> D
        K --> W
        D --> T["ToolExecutionResult 汇集本批结果"]
        W --> T
        T --> R{"returnDirect()"}
        R -->|"整批直接返回"| O["返回工具结果"]
        R -->|"回传模型，默认"| P["用 conversationHistory() 组成下一次 Prompt"]
        P --> A
        B -->|"本批需要确认"| V["Advisor 返回待确认的 ChatResponse"]
        V -->|"应用提交本批各项决定"| X["管理器执行获准项，为拒绝项写入说明"]
        X --> T
    ```

2. **跟一遍消息，看看结果怎样对应到调用**

    下表的 `c1`、`c2` 是示意用的调用 ID。工具名决定执行哪段 Java 代码，调用 ID 把一次请求和它的结果配成一对。即使模型两次选中 `daysBetween`，也能分清哪个结果属于哪组日期。[工具请求结构](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/chat/messages/AssistantMessage.ToolCall.html) · [工具响应结构](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/chat/messages/ToolResponseMessage.ToolResponse.html)

    | 顺序 | 组件与方法 | 本例传递的数据 |
    |---|---|---|
    | ① 发送问题 | `ChatClient.prompt().user(...).call().chatResponse()` | 应用提交日期问题。模型收到问题和本次可用工具的名称、说明、参数 Schema。 |
    | ② 接到工具请求 | `ChatResponse.hasToolCalls()`、`AssistantMessage.getToolCalls()` | 模型返回两项请求。示例为 `c1 → daysBetween({"start":"2024-02-28","end":"2024-03-01"})` 和 `c2 → dayOfWeek({"date":"2024-03-01"})`。后者假设函数的入参字段名为 `date`。 |
    | ③ 执行 Java | `ToolCallingManager.executeToolCalls(prompt, reply)` → 对应的 `ToolCallback.call(...)` | 方法型回调把开始、结束日期交给 `DateTools.daysBetween`。函数型回调把结束日期交给计算星期的函数。两个结果分别是 2 天、星期五。 |
    | ④ 写入工具响应 | `ToolCallResultConverter.convert(...)` → `ToolResponseMessage` | 回调将返回值转成工具响应文本。管理器组装回复，每项都带 `id`、`name` 和 `responseData`。星期几的具体文本格式由该工具决定。 |
    | ⑤ 再次询问模型 | `result.conversationHistory()` → 下一次模型请求 | 消息包括原问题、带两项调用的助手消息、两项工具结果。模型可以据此回答“相差 2 天，结束日期是星期五”，也可以继续请求工具。 |

    若模型第一轮就给出普通回答，应用只请求模型 **1 次**，工具执行 **0 次**。若模型先问日期差，看到结果后才请求星期几，再根据结果回答，则是 **3 次模型调用、2 次工具调用**。调用次数取决于模型把请求分在几轮，以及工具的返回设置。[同步循环与直接返回](https://docs.spring.io/spring-ai/reference/api/tools/chatmodel-tool-calling.html)

3. **展开 Java 调用链**

    在普通 `ChatClient` 请求里，上一节的 `.call().content()` 就能取得最终正文。想看清 Advisor 每一轮在做什么，可以直接用 `ChatModel` 写出等价的同步主流程。这里传入已配置的模型、管理器和上一节构建的工具集合，日期工具均使用默认的免确认设置。[ChatModel 工具调用](https://docs.spring.io/spring-ai/reference/api/tools/chatmodel-tool-calling.html) · [工具执行结果 API](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/model/tool/ToolExecutionResult.html)

    ```java
    import java.util.List;

    import org.springframework.ai.chat.model.ChatModel;
    import org.springframework.ai.chat.model.ChatResponse;
    import org.springframework.ai.chat.prompt.Prompt;
    import org.springframework.ai.model.tool.ToolCallingChatOptions;
    import org.springframework.ai.model.tool.ToolCallingManager;
    import org.springframework.ai.model.tool.ToolExecutionResult;
    import org.springframework.ai.tool.ToolCallback;

    static ChatResponse askWithTools(ChatModel model, ToolCallingManager manager,
            List<ToolCallback> tools, String question) {

        // 这里直接使用 ChatModel。传入本次请求所需的完整工具集合。
        var options = ToolCallingChatOptions.builder()
                .toolCallbacks(tools)                 // 绑定工具回调，供模型获取定义、管理器执行。
                .build();                             // 生成选项。此时尚未调用模型或工具。
        var prompt = new Prompt(question, options);   // 初次请求携带用户问题和工具选项。
        ChatResponse reply = model.call(prompt);      // 请求模型一次，拿到回答或工具请求。

        while (reply.hasToolCalls()) {                // 同一条回复只要包含一项工具请求就进入循环。
            var result = manager.executeToolCalls(prompt, reply); // 执行这条回复请求的整批工具。

            if (result.returnDirect()) {              // 本批所有工具都要求直接返回时成立。
                var outputs = ToolExecutionResult.buildGenerations(result); // 将工具结果转成响应项。
                return new ChatResponse(outputs, reply.getMetadata());
            }

            // 默认路径。保留已有消息、刚才的助手调用和工具响应，沿用工具选项。
            prompt = new Prompt(result.conversationHistory(), options);
            reply = model.call(prompt);               // 模型可作答，也可提出下一批调用。
        }
        return reply;                                 // 当前回复是普通回答，循环结束。
    }
    ```

4. **需要人工确认时，执行停在哪里**

    `@Tool(requiresConfirmation = true)` 在 **2.1.0** 加入。默认策略下，只要回复里有一项需要确认，管理器就会在本批任何工具执行之前抛出 `ToolCallConfirmationRequiredException`。使用 `ChatClient` 时，Advisor 捕获它并交回一份待确认的 `ChatResponse`。应用用 `.call().chatResponse()` 读取整份响应，单取 `.content()` 可能只得到空正文。直接使用上面的手动循环时，异常交给调用方处理。[工具确认与恢复](https://docs.spring.io/spring-ai/reference/api/tools/tool-call-confirmation.html)

    | 时机 | 方法 | 应用要做的事 |
    |---|---|---|
    | 识别暂停 | `ToolCallDecisions.awaitingDecision(reply)` | 返回触发确认的调用键。普通响应返回空列表。应用保留这次请求和原始回复，等待决定。 |
    | 展示调用 | `reply.getResult().getOutput().getToolCalls()`、`ToolCallDecisions.toolCallKeys(message)` | 按顺序展示工具名、参数和对应键。键通常是调用 ID。ID 缺失或重复时，框架用 `#0`、`#1` 等位置键区分。 |
    | 提交决定 | `ToolCallDecisions.of(...)` | 用 `ToolCallDecision.allow(key)` 或 `deny(key, message)` 记录决定。决定须覆盖原回复里的**每一项调用**，包括同批中原先无须确认的工具。 |
    | 恢复执行 | `manager.executeToolCalls(prompt, reply, decisions)` | 传回保存的原请求、原回复和决定。获准的工具执行，拒绝项以说明作为结果。然后按 `result.returnDirect()` 选择直接返回或将结果回传模型。 |

#### 四、组件与版本速查

以下按执行时要查的问题排列。版本列记录组件或指定能力首次提供的正式版本。Maven 坐标的 `groupId` 均为 `org.springframework.ai`。例如，`ToolCallingManager` 分两行列出。执行工具的接口在 **1.0.0** 已有，接收审批决定的重载在 **2.1.0** 加入。[管理器接口与重载版本](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/model/tool/ToolCallingManager.html)

| 想查什么 | 组件或方法 | Maven artifactId | 加入版本 |
|---|---|---|---|
| 怎样声明方法和参数 | `@Tool` 标记方法，`@ToolParam` 描述输入。工具名默认取方法名，参数默认必填。[工具注解](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/tool/annotation/Tool.html) · [参数注解](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/tool/annotation/ToolParam.html) | `spring-ai-model` | 1.0.0 |
| 模型能看到什么 | `ToolDefinition` 保存工具名、说明和输入 Schema。`ToolCallback.getToolDefinition()` 取出这份说明。[工具定义](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/tool/definition/ToolDefinition.html) | `spring-ai-model` | 1.0.0 |
| 谁真正执行 Java | `ToolCallback.call(...)` 是统一入口。`MethodToolCallback` 执行绑定的方法，`FunctionToolCallback` 调用绑定的函数式对象。[方法回调](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/tool/method/MethodToolCallback.html) · [函数回调](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/tool/function/FunctionToolCallback.html) | `spring-ai-model` | 1.0.0 |
| 怎样取得一组回调 | `ToolCallbacks.from(...)` 从注解对象生成回调数组。`ToolCallbackProvider.getToolCallbacks()` 让一个提供器交出一组回调。[工具集合](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/support/ToolCallbacks.html) · [提供器](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/tool/ToolCallbackProvider.html) | `spring-ai-model` | 1.0.0 |
| 工具在哪些请求可见 | `ChatClient.Builder.defaultTools(...)` 配客户端默认工具，`ChatClientRequestSpec.tools(...)` 给当前请求追加工具。[客户端注册入口](https://docs.spring.io/spring-ai/reference/api/tools.html) | `spring-ai-client-chat` | 方法名 1.0.0，多种工具来源统一接入 2.0.0 |
| 应用怎样传入工具和上下文 | `ToolCallingChatOptions` 承载底层请求的工具选项。`ToolContext.getContext()` 让工具读取应用传入的时区等数据。[工具选项](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/model/tool/ToolCallingChatOptions.html) · [工具上下文](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/chat/model/ToolContext.html) | `spring-ai-model` | 1.0.0 |
| 谁决定是否再请求模型 | `ToolCallingAdvisor` 驱动 `ChatClient` 的工具调用循环。1.x 中这段循环由各模型实现处理。[Advisor API](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/chat/client/advisor/ToolCallingAdvisor.html) · [架构变化](https://docs.spring.io/spring-ai/reference/api/tools/chatmodel-tool-calling.html) | `spring-ai-client-chat` | **2.0.0** |
| 谁执行一批调用 | `ToolCallingManager.executeToolCalls(prompt, reply)` 是执行入口，`DefaultToolCallingManager` 是默认实现。[管理器 API](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/model/tool/ToolCallingManager.html) | `spring-ai-model` | 1.0.0 |
| Java 返回值如何进入消息 | `ToolCallResultConverter.convert(...)` 将方法或函数的返回值转成文本。`ToolResponseMessage` 承载带调用 ID 的工具响应。[结果转换器](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/tool/execution/ToolCallResultConverter.html) · [工具响应消息](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/chat/messages/ToolResponseMessage.html) | `spring-ai-model` | 1.0.0 |
| 执行完怎样取结果 | `ToolExecutionResult.conversationHistory()` 取下一次请求需要的消息，`returnDirect()` 判断本批结果是否直接返回。[执行结果](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/model/tool/ToolExecutionResult.html) | `spring-ai-model` | 1.0.0 |
| 审批决定怎样传回 | `ToolCallConfirmationPolicy` 判定是否需要确认，`ToolCallDecision` 表示单项决定，`ToolCallDecisions` 汇总整批决定，并作为 `executeToolCalls(...)` 的第三个参数。[确认机制](https://docs.spring.io/spring-ai/reference/api/tools/tool-call-confirmation.html) | `spring-ai-model` | **2.1.0** |

**执行环节的常用默认值**

| 设置 | 2.1.0 默认值 | 改动后会怎样 |
|---|---|---|
| `@Tool.returnDirect` | `false` | 默认把结果送回模型。设为 `true` 可直接交回工具结果。同批多项工具都设为 `true` 时才走直接返回分支。[直接返回](https://docs.spring.io/spring-ai/reference/api/tools/chatmodel-tool-calling.html) |
| `@Tool.requiresConfirmation` | `false` | 按默认策略，设为 `true` 会在执行本批工具之前暂停。Spring Boot 全局配置 `spring.ai.tools.confirmation.enabled` 默认是 `true`，表示管理器会遵循工具上的标记。[确认策略与默认值](https://docs.spring.io/spring-ai/reference/api/tools/tool-call-confirmation.html) |
| `maxCallsPerTool` / `maxTotalToolCalls` | `40` / `150` | 设置一次用户提问内单个工具和全部工具的调用上限。计数依据是本轮的工具调用，单次模型回复可以请求多项。[调用上限](https://docs.spring.io/spring-ai/reference/api/tools.html#_tool_call_limits) |


## MCP 协议

本章采用 **Spring AI 2.1.0、MCP Java SDK 2.2.0**，运行代码分在两个 Spring Boot 应用里。服务端提供日期方法，宿主已配置支持 Tool Calling 的 `ChatModel`。两端可用同一份 `org.springframework.ai:spring-ai-bom:2.1.0` 管理 Spring AI 依赖。文末另列旧版接入方式。[Spring AI 2.1.0 发布说明](https://spring.io/blog/2026/11/20/spring-ai-2-1-0-GA-available-now/)

1. 先看调用图 · 模型、宿主和服务端各做什么

    **Host 是整个宿主应用**，例如桌面助手、IDE、云平台上的智能体，或自己编写的 Java 聊天应用。宿主里的 `ChatClient` 面向模型，**MCP Client** 则面向 MCP Server。一个宿主可以配置多个服务连接，例如日历和地图各一条。**MCP Server** 管理自己提供的工具、资源和提示模板，并在收到对应请求时处理它们。[三种角色](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture)

    ```mermaid
    flowchart TD
        subgraph HOST["宿主应用 · Spring AI"]
            H["ChatClient 注册工具提供器"]
            D["SyncMcpToolCallbackProvider 解析可用工具"]
            A["ToolCallingAdvisor 驱动模型调用"]
            Q{"ChatResponse.hasToolCalls()"}
            M["ToolCallingManager 执行本批调用"]
            C["SyncModernMcpToolCallback.call()"]
            SDK["McpSyncClient 发送协议请求"]
            T["ToolExecutionResult 收集工具响应"]
            Z["返回模型回答"]
        end
        subgraph SERVER["日期服务 · MCP Server"]
            L["tools/list 列出工具定义"]
            F["tools/call 路由到 daysBetween"]
        end
        H --> D
        D -->|"需要读取工具目录"| L
        L -->|"名称、说明、参数 Schema"| D
        D -->|"将可见工具定义用于模型请求"| A
        A --> MODEL["ChatModel 调用大模型"]
        MODEL --> Q
        Q -->|"普通回复"| Z
        Q -->|"请求 calendar_daysBetween"| M
        M --> C --> SDK
        SDK -->|"原名 daysBetween 和两个日期"| F
        F -->|"结果经 SDK 和回调传回"| T
        T -->|"默认回传模型"| A
    ```

    图中有两次容易混淆的操作。**`tools/list` 是问“你提供什么”**，拿到的是名字、说明和参数格式，目录可按配置缓存。**`tools/call` 是说“用这组参数执行一次”**，此时日期服务才做运算。即使本轮模型直接给出回答，也可能已经解析过工具目录。[协议工具定义](https://modelcontextprotocol.io/specification/2026-07-28/server/tools) · [Spring AI 客户端的工具发现](https://docs.spring.io/spring-ai/reference/api/mcp/mcp-client-boot-starter-docs.html)



2. 服务端提供什么 · Tools、Resources、Prompts

    | 服务端能力 | 常用协议方法 | 日期服务可以提供什么 | 宿主取得什么 |
    |---|---|---|---|
    | **Tools 工具** | `tools/list`、`tools/call` | `daysBetween(start, end)`，执行日期差计算 | 先取得工具定义，执行后取得结果。例如相差 `2` 天。 |
    | **Resources 资源** | `resources/list`、`resources/read` | `calendar://rules/day-count`，读取“同一天算 0 天”的说明 | 按 URI 取得资源内容。宿主可展示内容，或选入本次模型上下文。 |
    | **Prompts 提示模板** | `prompts/list`、`prompts/get` | `explain-date-range`，根据开始、结束日期生成统一的问法 | 得到填入参数后的消息。由宿主决定是否用它发起模型请求。 |

    上一章的 `ToolCallbackProvider` 接入的是第一行。发布了规则资源或提示模板之后，要在聊天里用到它，还要由宿主去读或选用。云平台、桌面软件和 Java 应用都可以充当宿主；它们可以连接同一个日期服务。[协议的三种服务端能力](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture)

### 发布工具 · 日期方法怎样出现在远程目录里

1. **选开发包并打开 HTTP 端点**

    服务端引入 `org.springframework.ai:spring-ai-starter-mcp-server-webmvc`。这个 Starter 已包含 `spring-ai-mcp-annotations`。示例只做日期运算，服务端可以独立启动，无需给它配置模型。以下是**服务端应用**的 `application.yml`。[WebMVC 服务端配置](https://docs.spring.io/spring-ai/reference/api/mcp/mcp-modern-server-boot-starter-docs.html) · [注解开发包](https://docs.spring.io/spring-ai/reference/api/mcp/mcp-annotations-overview.html)
    
    ```yaml
    server:
      address: 127.0.0.1            # 两个进程在同一台机器上运行。
      port: 8081                    # 示例端口，宿主连接这里。
    spring:
      ai:
        mcp:
          server:
            name: calendar-service  # 对端发现服务时看到的服务名称。
            protocol: MODERN        # 显式选择 2026-07-28 协议。
            type: SYNC              # 默认 SYNC，与下面普通 Java 返回值配套。
            modern:
              mcp-endpoint: /mcp    # 默认 /mcp。工具发现和调用共用此端点。
    ```

2. **新工具可以直接用 `@McpTool` 发布**

    下面的类放在服务端 Spring Boot 主类的组件扫描范围内。编译时保留 Java 参数名（`-parameters`），这样生成的参数 Schema 可以沿用 `start` 和 `end`。[服务端注解](https://docs.spring.io/spring-ai/reference/api/mcp/mcp-annotations-server.html)

    ```java
    import java.time.LocalDate;
    import java.time.temporal.ChronoUnit;
    import org.springframework.ai.mcp.annotation.McpTool;
    import org.springframework.ai.mcp.annotation.McpToolParam;
    import org.springframework.stereotype.Component;

    @Component  // 让 Spring 管理这个对象。MCP 服务端的注解扫描默认开启。
    public class CalendarTools {

        // name 省略时取方法名。description 会进入工具目录，供宿主和模型使用。
        @McpTool(name = "daysBetween", description = "计算从开始日期到结束日期经过的天数，同一天为 0")
        public long daysBetween(
                @McpToolParam(description = "开始日期，格式 yyyy-MM-dd") String start,
                @McpToolParam(description = "结束日期，格式 yyyy-MM-dd") String end) {
            // @McpToolParam.required 默认 true。两项都是模型需要填写的字符串。
            return ChronoUnit.DAYS.between(LocalDate.parse(start), LocalDate.parse(end));
        }
    }
    ```

    服务启动后，`tools/list` 可以列出 `daysBetween` 及两个必填字符串参数。客户端收到这一条目录记录时，`daysBetween(...)` 的方法体还没有运行。等对应的 `tools/call` 到达，服务端才把 JSON 入参传给 Java 方法。[工具名称与默认值](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/mcp/annotation/McpTool.html) · [参数默认值](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/mcp/annotation/McpToolParam.html)

3. **已经写好的 `@Tool` 可以直接沿用**

    如果上一章的 `DateTools` 已经有 `@Tool`，可以选下面这条发布路径。在**服务端**配置类里声明一个 Bean，由 Starter 把它提供的本地回调发布为 MCP 工具。两个示例都叫 `daysBetween`，实际部署选其中一种写法。[服务端发布回调与提供器](https://docs.spring.io/spring-ai/reference/api/mcp/mcp-modern-server-boot-starter-docs.html)

    **默认配置下，MCP Server Starter 会收集当前 Spring IoC 容器中符合条件的 `ToolCallbackProvider` Bean，并将其提供的工具转换为 MCP 工具。自定义的Bean**

    ```java
    import org.springframework.ai.tool.ToolCallbackProvider;
    import org.springframework.ai.tool.method.MethodToolCallbackProvider;
    import org.springframework.context.annotation.Bean;

    @Bean
    ToolCallbackProvider dateToolsForMcp() {
        return MethodToolCallbackProvider.builder() // 准备用带 @Tool 的对象构建工具集合。
                .toolObjects(new DateTools())       // 传入上一章的对象，识别其中的 @Tool 方法。
                .build();                          // 产出提供器，由服务端发布其工具。
    }
    ```

    这里有两个独立的默认开关。`spring.ai.mcp.server.annotation-scanner.enabled=true` 控制 `@McpTool` 等 MCP 注解的扫描。`spring.ai.mcp.server.tool-callback-converter=true` 控制已有 Spring AI 工具回调的转换。若目录里找不到工具，对照自己选的发布方式检查对应开关。[服务端配置与转换规则](https://docs.spring.io/spring-ai/reference/api/mcp/mcp-modern-server-boot-starter-docs.html)

### 接入MCP
    
    
1. 配置
    宿主引入 `org.springframework.ai:spring-ai-starter-mcp-client`，保留已有的模型 Starter。下面是**宿主应用**的 `application.yml`。这份配置告诉宿主去哪里找工具。[MCP 客户端配置](https://docs.spring.io/spring-ai/reference/api/mcp/mcp-client-boot-starter-docs.html)
    
    ```yaml
    spring:
      ai:
        mcp:
          client:
            type: SYNC                       # 默认 SYNC，自动配置同步工具提供器。
            request-timeout: 20s             # 默认 20 秒，针对一次 MCP 请求与响应。
            streamable-http:
              connections:
                calendar:                    # 应用给这条连接取的名字，可自定义。
                  url: http://127.0.0.1:8081 # 基础地址，和服务端端口一致。
                  endpoint: /mcp             # 默认 /mcp，和服务端端点一致。
                  protocol: MODERN           # 每条连接单独配置，省略时默认 LEGACY。
    ```

2. 调用
    **连得上服务**之后，还要决定**哪个 `ChatClient` 可以用这些工具**。默认开启的 `spring.ai.mcp.client.toolcallback.enabled=true` 会自动配置工具提供器。显式将它传给 `.defaultTools(...)` 或 `.tools(...)`，相应工具才会出现在该客户端或该次请求里。[将 MCP 工具注册到 ChatClient](https://docs.spring.io/spring-ai/reference/api/tools.html#_consuming_mcp_server_tools)
    
    ```java
    import org.springframework.ai.chat.client.ChatClient;
    import org.springframework.ai.chat.model.ChatModel;
    import org.springframework.ai.mcp.SyncMcpToolCallbackProvider;
    import org.springframework.context.annotation.Bean;

    // 放在宿主的配置类中。chatModel 由已有的模型 Starter 配置。
    @Bean
    ChatClient calendarChatClient(ChatModel chatModel, SyncMcpToolCallbackProvider mcpTools) {
        return ChatClient.builder(chatModel)
                .defaultTools(mcpTools) // 注册提供器。每次构建请求时再解析本次工具集合。
                .build();               // 得到可复用的客户端。
    }

    static String askDate(ChatClient client) {
        return client.prompt()         // 使用上面这个客户端的默认工具。
                .user("请用日历工具计算：2024-02-28 到 2024-03-01 相差几天？")
                .call()                 // 选择同步调用。
                .content();             // 执行请求并取得最终回答正文。
    }
    ```

    | 调用位置 | 得到什么 | 本例里的作用 |
    |---|---|---|
    | `mcpTools.getToolCallbacks()` | `ToolCallback[]` | 提供器按已配置连接解析可用工具。目录的读取时间受连接类型与缓存配置影响。 |
    | `callback.getToolDefinition()` | `ToolDefinition` | `name()`、`description()`、`inputSchema()` 分别给出模型看到的工具名、用途和入参。 |
    | `.defaultTools(mcpTools)` | 客户端默认工具来源 | 这个 `ChatClient` 发起的请求都可以使用日期工具。 |
    | `client.prompt().tools(mcpTools)` | 当前请求的工具来源 | 如果希望只在某一轮开放 MCP，在未做上述默认注册的客户端上选这个入口。 |

    在本例的 Modern 连接中，**模型看到 `calendar_daysBetween`，服务端收到 `daysBetween`**。`calendar` 来自宿主配置的连接名，`calendar-service` 是服务端声明的服务名。默认 `client-scope=PER_REQUEST`，宿主按请求获取客户端和对应回调，因此长期复用的 `ChatClient` 应注册提供器，让框架在本次请求中取得回调。[Modern 命名与客户端作用域](https://docs.spring.io/spring-ai/reference/api/mcp/mcp-client-boot-starter-docs.html) · [Modern 回调生命周期](https://docs.spring.io/spring-ai/docs/current/api/org/springframework/ai/mcp/modern/client/SyncModernMcpToolCallback.html)

### 执行与返回 · 一次日期请求到底经过哪些方法

1. 解析
    以下假设模型第一轮选择工具，宿主采用默认回传方式，第二轮直接给出回答。此时有 **2 次模型调用、1 次 MCP 工具执行**。工具目录发现可能另外产生协议请求。[Spring AI 工具执行循环](https://docs.spring.io/spring-ai/reference/api/tools/chatmodel-tool-calling.html) · [MCP 工具请求和响应](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)

    | 顺序 | 调用链 | 此时的数据 |
    |---|---|---|
    | ① 显示可选工具 | `SyncMcpToolCallbackProvider` → `ToolCallback.getToolDefinition()` → 模型请求 | 模型看到 `calendar_daysBetween`，以及两个日期参数。 |
    | ② 模型请求工具 | `ChatModel` → `ChatResponse.hasToolCalls()` | 模型返回一项结构化调用，携带工具名和 `{"start":"2024-02-28","end":"2024-03-01"}`。普通文本回复会直接结束工具循环。 |
    | ③ 宿主接受调用 | `ToolCallingAdvisor` → `ToolCallingManager.executeToolCalls(prompt, reply)` | 管理器按模型使用的名称找到回调。若宿主配置了人工确认，此处可以暂停。 |
    | ④ 跨进程执行 | `SyncModernMcpToolCallback.call(...)` → MCP Client → `tools/call` → `CalendarTools.daysBetween(...)` | 发给服务端的名称为 `daysBetween`，开始和结束日期保持原值。服务端算得 `2`。 |
    | ⑤ 接回结果 | MCP `CallToolResult` → Spring AI 回调 → `ToolResponseMessage` | 宿主把工具结果配回模型原来发出的那项调用。MCP 的 JSON-RPC 请求 ID 用于配对协议请求与响应，模型的工具调用 ID 用于配对助手消息和工具消息。 |
    | ⑥ 继续或结束 | `ToolExecutionResult` → `conversationHistory()` → `ChatModel` | 默认把“原问题、工具请求、结果”送回模型，最终可回答“相差 2 天”。如果模型继续请求另一项工具，就再走一轮。 |

    **Java 方法名为什么会对应一个 HTTP 请求？** MCP 在这里使用 JSON-RPC 2.0。HTTP 地址保持为 `/mcp`，请求中的 `method` 选择协议操作，`params.name` 选择具体业务工具。第④步的三个字段如下，协议版本、客户端信息等 Modern 请求元数据由 SDK 填写。[MCP 工具调用消息](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)

    | 请求字段 | 本例的值 |
    |---|---|
    | `method` | `tools/call` |
    | `params.name` | `daysBetween` |
    | `params.arguments` | `{"start":"2024-02-28","end":"2024-03-01"}` |

    **上一章的审批放在哪里？** 假设宿主需要对这项 MCP 工具做人工确认，可以在宿主设置 `spring.ai.tools.confirmation.tools=calendar_daysBetween`。模型即使已经给出参数，宿主也会在发出本批 `tools/call` 之前暂停。用户批准后才进入第④步。审批决定由宿主收集，远程服务仍按自己的身份与权限规则处理请求。[按工具名配置确认](https://docs.spring.io/spring-ai/reference/api/tools/tool-call-confirmation.html) · [MCP 访问控制](https://docs.spring.io/spring-ai/reference/api/mcp/mcp-security.html)

2. 报文
    **`tools/call` 是 MCP 定义的 JSON-RPC 方法名，意思是“执行一个已发布的工具”。** 读报文时先看三处。HTTP 的 `POST /mcp` 把消息送到日期服务，正文的 `method` 选“调用工具”这项协议操作，`params.name` 再选具体的业务工具。这里的斜杠属于方法名这个字符串。新增一个 Java 工具只会给目录增加一项，三个方法继续共用 `/mcp`。[JSON-RPC 请求对象](https://www.jsonrpc.org/specification#request_object) · [MCP 工具调用](https://modelcontextprotocol.io/specification/2026-07-28/server/tools#calling-tools)

    1. **请求。** 下面可以直接向第三节启动的本机服务提问“2024 是闰年吗”。`curl` 会补上 HTTP 主机、正文长度等传输信息。实际应用用第七节的 SDK 发起同样的请求。[Modern HTTP 请求头](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http#standard-request-headers) · [请求元数据](https://modelcontextprotocol.io/specification/2026-07-28/basic/index#_meta)

        ```bash
        curl --request POST 'http://127.0.0.1:8081/mcp' \
        --header 'Content-Type: application/json' \
        --header 'Accept: application/json, text/event-stream' \
        --header 'MCP-Protocol-Version: 2026-07-28' \
        --header 'Mcp-Method: tools/call' \
        --header 'Mcp-Name: isLeapYear' \
        --data-binary @- <<'JSON'
        {
        "jsonrpc": "2.0",
        "id": 17,
        "method": "tools/call",
        "params": {
            "name": "isLeapYear",
            "arguments": { "year": 2024 },
            "_meta": {
            "io.modelcontextprotocol/protocolVersion": "2026-07-28",
            "io.modelcontextprotocol/clientInfo": { "name": "calendar-probe", "version": "1.0" },
            "io.modelcontextprotocol/clientCapabilities": {}
            }
        }
        }
        JSON
        ```

        | 读哪个字段 | 在这次请求中起什么作用 |
        |---|---|
        | `jsonrpc`、`id` | `"2.0"` 指 JSON-RPC 版本。`17` 由 MCP 客户端选取，服务端在响应中原样带回，便于配对。 |
        | `method`、`params.name` | `tools/call` 选协议操作，`isLeapYear` 选服务端工具。HTTP 头 `Mcp-Method`、`Mcp-Name` 分别镜像这两个值，便于网关路由，服务端会校验是否一致。 |
        | `params.arguments` | 只放业务入参，此处的 `year` 绑定到 Java 方法的 `int year`。换工具时按其目录声明填写。 |
        | `params._meta` | 此协议版每次请求都带协议版本、客户端能力。空对象 `{}` 表示本次没有声明额外能力。`clientInfo` 推荐携带，可省略。 |
        | `Accept` | 客户端声明既能接普通 JSON，也能接本次请求的 SSE 流。服务端可以选择其中一种返回。 |

        如果只想**列出工具**，仍向同一端点 POST，改用 `method: "tools/list"` 和 `Mcp-Method: tools/list`，移去 `Mcp-Name`、`params.name`、`params.arguments`，保留 `params._meta` 并使用新的请求 ID。响应中的 `result.tools` 给出工具定义。如果目录分了页，用响应的 `nextCursor` 作为下一次请求的 `params.cursor`。[工具目录与分页](https://modelcontextprotocol.io/specification/2026-07-28/server/tools#listing-tools)

    2. **响应。** 下例用一个文本内容块表示工具返回的布尔值。Java 返回的是 `true`，这份 JSON 中 `content[0].text` 承载的是字符串 `"true"`。宿主收到的是工具结果，接下来才由模型组织最后的回答。[工具结果格式](https://modelcontextprotocol.io/specification/2026-07-28/server/tools#calling-tools)

        ```json
        {
        "jsonrpc": "2.0",
        "id": 17,
        "result": {
            "resultType": "complete",
            "content": [{ "type": "text", "text": "true" }],
            "isError": false
        }
        }
        ```

### MCP网关 - 八个团队接入一个平台 · 工具目录怎么合并，一次调用怎么转发

假设订单团队和物流团队各有一个名为 `queryOrder` 的工具。前者返回订单状态，后者返回配送进度。两个团队独立运行时，各自的名称都有效。开发平台对外提供统一的 `/mcp` 后，调用者要能从目录判断该选哪一个，平台也要能凭名称确定请求交给谁。MCP 要求同一服务内的工具名唯一，聚合时可以用平台分配的标识作前缀。[工具命名与聚合](https://modelcontextprotocol.io/specification/2026-07-28/server/tools#tool-names)

1. **先选部署方式。** 八个团队可以分模块开发，是否需要转发取决于模块在哪里运行。

    | 部署方式 | 平台怎样发布目录 | 选中工具后怎样执行 |
    |---|---|---|
    | 八个 Java 模块装进一个 Spring Boot 应用 | 各模块提供带 `@McpTool` 的 Spring Bean，由同一个 MCP Server 扫描，工具名在整个应用内唯一。 | 框架直接调用对应 Bean 的方法。 |
    | 团队已有独立的 REST / RPC 服务 | 平台定义对外工具名、说明和 Schema，例如用一个 `@McpTool` 方法包装订单查询。 | 平台处理器用现有 HTTP 客户端或 RPC 客户端调订单服务，转换返回值。团队可以沿用原接口。 |
    | 八个团队各自运行 MCP Server | 平台对宿主作为 MCP Server，对团队作为 MCP Client。它分别读取下游目录，再按调用者权限组成对外目录。 | 平台根据工具别名选中一个下游，使用它的服务端原名发出 `tools/call`。 |

2. **给重复的名字一个明确去向。** 下表是一份平台路由表示例。平台别名和下游原名分开保存，工具说明也要沿用实际业务含义。宿主连接平台时，Spring AI 还可能加上自己的连接名前缀，例如模型看到 `platform_order_queryOrder`，平台收到 `order_queryOrder`，订单团队最终收到 `queryOrder`。[Spring AI 客户端工具命名](https://docs.spring.io/spring-ai/reference/api/mcp/mcp-client-boot-starter-docs.html)

    | 平台发布名 | 目标团队 | 下游原名 | 对外说明 |
    |---|---|---|---|
    | `user_getUser` | 用户 | `getUser` | 读取用户资料 |
    | `order_queryOrder` | 订单 | `queryOrder` | 查询订单状态 |
    | `product_getProduct` | 商品 | `getProduct` | 读取商品详情 |
    | `inventory_getStock` | 库存 | `getStock` | 查询可用库存 |
    | `logistics_queryOrder` | 物流 | `queryOrder` | 查询配送进度 |
    | `finance_refund` | 财务 | `refund` | 发起退款 |
    | `support_createTicket` | 客服 | `createTicket` | 创建工单 |
    | `ops_queryMetrics` | 运维 | `queryMetrics` | 查询运行指标 |

3. **把目录访问和单次执行分别走一遍。** 假设订单与物流都接受 `{"orderId":1001}`。宿主先读到两项工具的不同说明，问“这个订单付款了吗”时可以选订单，问“包裹到哪里了”时可以选物流。一轮目录查询可以汇总八个团队，一次具体调用只需到选中的团队。

    ```mermaid
    flowchart TD
        H["宿主访问平台 /mcp"] --> S{"JSON-RPC 方法"}
        S -->|"tools/list"| L["平台合并当前用户可见的工具定义"]
        L --> D["返回工具别名、用途和参数 Schema"]
        S -->|"tools/call"| R{"按平台别名查路由并校验权限"}
        R -->|"order_queryOrder"| O["订单服务执行 queryOrder"]
        R -->|"logistics_queryOrder"| G["物流服务执行 queryOrder"]
        O --> Z["平台将工具结果回给宿主"]
        G --> Z
    ```

    | 一次订单查询的两段通信 | HTTP 端点 | `method` | `params.name` | `params.arguments` |
    |---|---|---|---|---|
    | 宿主 → 平台 | 平台的 `/mcp` | `tools/call` | `order_queryOrder` | `{"orderId":1001}` |
    | 平台 → 订单团队 | 订单服务的 `/mcp` | `tools/call` | `queryOrder` | `{"orderId":1001}` |

    平台用下游客户端的 `tool("queryOrder").arguments(Map.of("orderId", 1001)).call()` 发出第二个请求。SDK 按下游工具名组装新的正文和 `Mcp-Name` 请求头。下游响应先回到平台，平台再用**上游请求的 ID** 回答宿主。普通 HTTP 反向代理可以负责网络转发，**合并目录、分配别名和还原工具名**需要由理解 MCP 工具的组件承担。[Modern HTTP 路由字段](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http#standard-request-headers)

4. **Spring AI 2.1.0 的实现位置。** 要让多个团队独立部署、按人授权，可以在 Modern 同步服务端提供一个 `McpSyncToolRepository` Bean。两个方法分别对应目录和调用入口。下游客户端与路由表由平台配置。[Spring AI 自定义工具仓库](https://docs.spring.io/spring-ai/reference/api/mcp/mcp-modern-server-boot-starter-docs.html#_custom_repositories)

    | 调用位置 | 平台负责什么 |
    |---|---|
    | `list(ctx, cursor)` | 根据当前身份选择可见工具，以对外别名返回定义、说明和 Schema。如果分页，先限定可见范围，再取本页。 |
    | `find(ctx, name)` | 按对外别名查找并再次校验权限，返回绑定了处理器的 `McpSyncTool`。客户端即使直接提交工具名，也经过本次检查。 |
    | 工具处理器 → 下游客户端 | 为当前调用者解析目标服务和所需凭据，按下游原名执行，传回工具内容或错误。接收上游 OAuth 令牌的平台，访问下游时使用对下游有效的凭据。[MCP 授权与令牌受众](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices#token-passthrough) |

    这里有个容易误用的 Spring 开关。`spring.ai.mcp.server.expose-mcp-client-tools=true` 会在**服务端启动时**取得回调。当 Modern 下游按用户身份提供不同工具时，这个时间点还没有当前请求的用户。对这种聚合平台，应在**实际请求中**确定可见目录和下游调用身份。上一节的 `CalendarProbe` 也可以连接平台做两步验证：先列出 `order_queryOrder` 和 `logistics_queryOrder`，再对同一订单分别调用，核对返回的是订单状态还是配送进度。[Spring AI 对 Modern 工具转发的说明](https://docs.spring.io/spring-ai/reference/api/mcp/mcp-client-boot-starter-docs.html#_client_scope_and_identity)


    对，**MCP 聚合平台完全可以采用配置驱动的方式，而不是每接入一个 MCP Server 就重新开发一套 Java 接口。**

你真正需要维护的是一份 **MCP Server 注册列表**，而不是提前写好的工具列表。

平台根据这个列表自动完成连接、工具发现、目录合并和调用转发。以后第九个团队接入，只需要新增一条服务配置，原则上不需要修改网关的业务代码。

这才是 MCP 标准化带来的工程价值。

#### 最简单的聚合：配置文件驱动

1. 配置
    假设八个团队已经分别部署了 MCP Server。
    
    在 Spring AI 中，直接配置多个连接即可：
    
    ```yaml
    spring:
      ai:
        mcp:
          client:
            type: SYNC
            streamable-http:
              connections:
                user:
                  url: http://user-service:8080
                  endpoint: /mcp
                  protocol: MODERN
                order:
                  url: http://order-service:8080
                  endpoint: /mcp
                  protocol: MODERN
                logistics:
                  url: http://logistics-service:8080
                  endpoint: /mcp
                  protocol: MODERN
                # 其他五个团队采用相同配置
    ```


2. 获取工具信息
    通过统一的 Provider 获取所有工具：

    ```java
    @Autowired
    private SyncMcpToolCallbackProvider provider;

    ToolCallback[] tools = provider.getToolCallbacks();
    ```

    Spring AI 已经实现了多 MCP Server 连接管理和工具集合聚合。



    ```mermaid
    flowchart TD
        A["MCP Server 配置列表"] --> B["Spring AI 自动配置"]

        B --> C1["用户 MCP Client"]
        B --> C2["订单 MCP Client"]
        B --> C3["物流 MCP Client"]
        B --> C4["其他 MCP Client"]

        C1 & C2 & C3 & C4 --> P["SyncMcpToolCallbackProvider"]
        P --> T["ToolCallback[]"]

        T --> H["ChatClient"]
        T --> G["MCP Gateway 工具发布层"]
    ```

    如果只是供当前 AI 应用使用，到 `ChatClient` 这一步就结束了。如果要对外提供统一的 MCP 源，再增加服务端发布层。
    
    Spring AI 提供了自动重新发布客户端工具的配置：
    
    ```yaml
    spring:
      ai:
        mcp:
          server:
            expose-mcp-client-tools: true
    ```
    
    但这个开关在启动阶段获取回调，官方明确警告不要直接用于 Modern MCP 的多用户工具转发场景，否则可能造成调用身份和权限混淆。





#### 更简单的方案：直接使用开源聚合网关


1. 介绍
    甚至不需要自己写 Java。    例如 [Supergateway](https://github.com/supercorp-ai/supergateway?utm_source=chatgpt.com) 已经支持通过一份 JSON 配置文件，将多个 MCP Server 聚合到同一个 URL。

2. `servers.json`：

    ```yaml
    {
        "port": 8000,
        "outputTransport": "streamableHttp",
        "mcpServers": {
            "platform": {
                "mcpServers": {
                    "order": {
                        "url": "http://order-service:8080/mcp",
                        "type": "http",
                        "toolPrefix": "order_"
                    },
                    "logistics": {
                        "url": "http://logistics-service:8080/mcp",
                        "type": "http",
                        "toolPrefix": "logistics_"
                    }
                }
            }
        }
    }
    ```

2. 启动：

    ```bash
    npx -y supergateway --config servers.json
    ```

    对外暴露的统一入口就是：`http://localhost:8000/platform/mcp`。

    工具发现、目录合并、工具名前缀处理和请求转发，都由网关完成。



#### 企业级动态聚合：将配置列表迁移到数据库

1. 需求
    配置文件存在一个问题：新增 MCP Server 后，通常需要重新加载配置或重启相关服务。

    如果希望实现动态接入，可以建立一个 `mcp_server` 注册表。

    | id | name      | endpoint                    | enabled |
    | -- | --------- | --------------------------- | ------- |
    | 1  | user      | `http://user:8080/mcp`      | true    |
    | 2  | order     | `http://order:8080/mcp`     | true    |
    | 3  | product   | `http://product:8080/mcp`   | true    |
    | 4  | inventory | `http://inventory:8080/mcp` | true    |
    | 5  | logistics | `http://logistics:8080/mcp` | true    |
    | 6  | finance   | `http://finance:8080/mcp`   | true    |
    | 7  | support   | `http://support:8080/mcp`   | true    |
    | 8  | ops       | `http://ops:8080/mcp`       | true    |

2. 网关维护两个集合：

    ```java
    // MCP Server 客户端注册表
    Map<String, McpSyncClient> clients;

    // 工具路由注册表
    Map<String, ToolRoute> toolRoutes;
    ```

3. 后台新增一个 MCP 地址后，自动触发以下流程：
    ```mermaid
    flowchart TD
        A["后台添加 MCP Server 地址"] --> B["写入注册表"]
        B --> C["动态构建 MCP Client"]
        C --> D["tools/list"]
        D --> E["获取全部工具定义"]
        E --> F["添加服务名前缀"]
        F --> G["更新工具路由表"]
        G --> H["刷新对外工具目录"]
    ```

    这套逻辑只需要开发一次。

    之后无论接入 8 个团队还是 80 个团队，都使用相同的流程。团队新增工具时，只需要重新发现该服务的工具目录，而不需要修改网关代码。

4. 主流 MCP 聚合方案

    | 方案                                                                                  | 实现方式                      | 适用场景           |
    | ----------------------------------------------------------------------------------- | ------------------------- | -------------- |
    | Spring AI Provider                                                                  | 配置多个连接，自动获取工具集合           | AI 应用内部聚合      |
    | Supergateway                                                                        | JSON 配置文件聚合多个 MCP Server  | 轻量级统一入口        |
    | [IBM ContextForge](https://github.com/IBM/mcp-context-forge?utm_source=chatgpt.com) | 管理后台、注册 API、虚拟 MCP Server | 企业级动态聚合        |
    | [Higress](https://higress.cn/?utm_source=chatgpt.com) + Nacos                       | 网关与服务注册中心结合               | 微服务体系下的集中接入与治理 |
    | Spring AI 自研网关                                                                      | 动态客户端注册表、自定义工具仓库          | 需要深度定制的平台      |

    其中 IBM ContextForge 已经支持通过 API 注册新的 MCP Server，再将不同服务提供的工具组成虚拟 MCP Server。Higress 则支持通过 Nacos 等注册中心管理服务来源。

#### 最终的企业级架构

1. 架构概览
    ```mermaid
    flowchart TD
        subgraph CONTROL["控制面"]
            UI["MCP 管理后台"] --> REG["MCP Server 注册中心"]
            REG --> DISC["自动工具发现"]
            DISC --> DB["工具目录与路由表"]
        end

        subgraph DATA["数据面"]
            API["统一 /mcp 入口"]
            API --> ROUTER["MCP 工具路由器"]
            ROUTER --> CLIENT["MCP Client 注册表"]
        end

        DB -.提供路由.-> ROUTER
        REG -.管理客户端.-> CLIENT

        CLIENT --> S1["团队 A"]
        CLIENT --> S2["团队 B"]
        CLIENT --> S3["团队 C"]
        CLIENT --> SN["团队 N"]

        style CONTROL fill:#3b82f610,stroke:#3b82f6
        style DATA fill:#0d948810,stroke:#0d9488
    ```
**持续开发的是各团队的业务工具，持续变化的是平台的服务注册数据，而不是聚合网关的代码。**

这也是为什么我认为 MCP 更适合与服务注册中心、API Gateway 一起理解。我们需要开发的是通用的发现、注册和转发机制，而不是为每个 MCP Server 单独编写适配器。

### 工具数量膨胀（Tool Explosion）

1. 提出问题：那我如果接了几十个MCP，会不会上下文不够用？
    **会，而且这正是大型 MCP 聚合平台必须解决的核心问题之一：工具数量膨胀（Tool Explosion）。**

    不过，真正占用模型上下文的不是 MCP Server 的数量，而是**实际提供给模型的工具定义，以及工具执行后返回的结果**。

    假设你接入了 30 个 MCP Server，每个 Server 提供 20 个工具，总计 600 个工具。

    每个工具都需要向模型提供名称、功能描述、参数 JSON Schema。如果全部注册到 `ChatClient` 并发送给模型，即使用户只是问了一句“你好”，这些工具定义也可能占用大量输入 Token。

2.  工具会消耗多少上下文？

    假设平均每个工具的定义占用 200 Token：

    | MCP Server 数量 | 工具数量  | 工具定义 Token |
    | ------------- | ----- | ---------- |
    | 1             | 20    | 4,000      |
    | 5             | 100   | 20,000     |
    | 10            | 200   | 40,000     |
    | 30            | 600   | 120,000    |
    | 50            | 1,000 | 200,000    |

    这还没有计算 System Prompt、历史消息、RAG 检索内容、工具执行结果以及模型输出。

    200 Token 是用于估算的假设值，实际消耗取决于工具描述、Schema 复杂度和模型的分词方式。

    即使模型的上下文窗口足够大，也会面临输入成本增加、响应延迟增大、工具选择准确率下降等问题。

    Anthropic 曾公开过一个实际案例：连接 5 个 MCP Server、共 58 个工具，工具定义就消耗了约 55,000 Token。因此，这个问题并不只是理论上的担忧。

    [anthropic.com](https://www.google.com/s2/favicons?domain=https://www.anthropic.com\&sz=32)

    **因此，工具膨胀有四类影响：上下文不足、输入费用增加、推理延迟增加，以及功能相近时的工具误选和参数填写错误。模型支持长上下文也不代表应该全量加载。提示缓存能够降低部分重复输入的费用或处理开销，但不会凭空扩大模型的上下文窗口。**

3. Spring AI 已经提供了成熟组件

    Spring AI 2.1.0 提供了：`ToolSearchToolCallingAdvisor`它继承 `ToolCallingAdvisor`，在原有工具调用循环中加入动态工具发现能力。

    ```mermaid
    flowchart TD
        A["多个 MCP Server"] --> B["ToolCallbackProvider"]
        B --> C["完整 ToolCallback 集合"]
        C --> D["ToolIndex 工具索引"]

        U["用户请求"] --> M["大模型"]
        T["toolSearchTool 搜索工具"] --> M

        M -->|"请求搜索相关工具"| D
        D -->|"返回候选工具"| E["动态注入 ToolDefinition"]
        E --> M

        M -->|"调用具体工具"| F["ToolCallingManager"]
        F --> G["MCP Client"]
        G --> H["目标 MCP Server"]
        H -->|"工具结果"| M
        M --> Z["最终回答"]

        style D fill:#0d948810,stroke:#0d9488
        style E fill:#3b82f610,stroke:#3b82f6
    ```

    模型第一次请求时只需要看到一个工具：`toolSearchTool`。

    例如用户问“帮我查询订单物流”，模型先搜索与订单、物流相关的能力，框架再将命中的业务工具加入下一次模型请求。

4. 工具检索组件

    | 组件                             | 类型          | 作用            |
    | ------------------------------ | ----------- | ------------- |
    | `ToolSearchToolCallingAdvisor` | Advisor 实现类 | 编排动态工具发现与调用循环 |
    | `ToolIndex`                    | 接口          | 统一工具索引与检索规范   |
    | `RegexToolIndex`               | 实现类         | 正则匹配          |
    | `LuceneToolIndex`              | 实现类         | 全文关键词检索       |
    | `VectorToolIndex`              | 实现类         | 向量语义检索        |
    | `DecisionToolIndex`            | 实现类         | 利用决策模型判断工具相关性 |

    和之前学过的 RAG 组件非常相似，甚至可以复用 `VectorStore` 完成工具描述的向量化检索。



5. 最简单的接入方式

    引入依赖：

    ```xml
    <dependency>
        <groupId>org.springframework.ai</groupId>
        <artifactId>spring-ai-starter-tool-search-advisor</artifactId>
    </dependency>
    ```

    配置：

    ```yml
    spring:
      ai:
        chat:
          client:
            tool-search-advisor:
              enabled: true
              tool-index-type: lucene
              max-results: 5
              reference-tool-name-accumulation: false
    ```

    | 配置                                 | 默认值     | 作用             |
    | ---------------------------------- | ------- | -------------- |
    | `enabled`                          | `false` | 启用工具检索 Advisor |
    | `tool-index-type`                  | `regex` | 选择工具检索策略       |
    | `max-results`                      | `null`  | 单次工具搜索最多返回多少项  |
    | `reference-tool-name-accumulation` | `true`  | 是否累积之前发现的工具    |

    使用 Spring Boot 自动配置的 `ChatClient.Builder`，框架可以替换默认工具调用 Advisor。每次请求还需要提供会话标识，用于工具索引的会话隔离。

    这里选择 Lucene 和每次返回 5 项只是示例配置，不是框架默认值，也不代表整个任务最多只能调用 5 个工具。

#### MCP检索原理

1. **目录发现与工具检索是两层不同的机制。**

    | 层次 | 谁发起、谁处理 | 是否需要业务 MCP Server 额外实现检索 | 怎样减少遗漏 |
    |---|---|---|---|
    | MCP 目录发现 | Client 通过 `tools/list` 获取 Server 目录 | 不需要；遵循协议即可 | 逐页读取 `nextCursor`，刷新新增/删除的工具，记录不可用连接，按身份获取目录。 |
    | Tool Search | 宿主中的模型发起搜索，`ToolIndex` 检索已授权候选库 | 不需要；索引全部在宿主侧 | 提高召回、允许重复搜索、按业务规则补齐必选工具。 |

2. 图解
    ```mermaid
    flowchart TD
        S[多个 MCP Server] -->|tools/list · 所有分页| P[Provider · 当前身份可见的工具]
        P --> I[ToolIndex · 完整候选索引]
        U[用户需求] --> M[主模型 · 初始仅有 toolSearchTool]
        M -->|生成检索 query| I
        I -->|返回候选工具名| A[Advisor · 取回完整回调定义]
        A --> M
        M -->|业务工具名与参数| T[ToolCallingManager]
        T -->|tools/call| S
        S -->|工具执行结果| M
    ```

    第一层追求目录完整性，第二层追求相关工具召回率。全量目录并不等于全量工具定义要进入主模型。Modern MCP 的 Provider 在解析工具时会读取全部分页；默认 `PER_REQUEST` 客户端作用域，服务端默认 `ttlMs=0`、`cacheScope=private`，所以默认按请求重新列出工具。若服务端允许缓存，可通过 TTL 和 `listen: true` 的变更监听使目录重新获取；监听默认关闭。注意客户端默认不可达冷却时间为 `30s`，不可达服务的工具可能被暂时排除，其他连接仍可使用，因此需要区分目录缺失与确实不存在工具。MCP 目录缓存失效不等同于 ToolIndex 已经刷新：检索索引还要随本次候选集合变更而更新。[Modern 客户端目录、身份及通知](https://docs.spring.io/spring-ai/reference/api/mcp/mcp-client-boot-starter-docs.html)

#### 解决方案


1. 主流解决方案 · 在什么位置缩减工具集合？

    核心思想不是限制 MCP Server 的接入数量，而是限制每次模型请求实际看到的工具。根据筛选发生的位置，可以分为以下方案。

    | 方案 | 怎么实现 | 适用场景 | 局限 |
    |---|---|---|---|
    | 静态分组 / 虚拟 MCP Server | 按订单、财务、客服等领域划分工具；每个 Agent 只接入需要的工具组。 | 职责明确的专用 Agent | 跨领域任务可能缺少工具。 |
    | 请求前检索 / 路由 | 宿主先根据用户问题、身份与任务类型筛选候选，再通过 `.tools(...)` 注册。可用规则、关键词、向量检索或分类模型。 | 对延迟敏感、领域相对清晰的任务 | 只根据初始问题选工具，可能遗漏后续步骤需要的能力。 |
    | 渐进式工具发现（Progressive Tool Disclosure） | 首轮只暴露搜索工具；模型主动搜索能力，宿主再加载命中的真实工具定义。 | 通用 Agent、跨领域任务、大规模 MCP 工具库 | 搜索通常增加一轮模型调用；搜索不准会影响后续执行。 |
    | 混合方案 | 权限及领域先过滤，缩小候选库；在候选库中再按需搜索工具。 | 多租户、跨部门的企业平台 | 需要维护目录、权限、索引和执行状态。 |

    1. **方案 A：请求前筛选（最容易自行实现）。** 假设业务已根据可信的用户身份和当前任务，生成 `allowedNames`。应用从 Provider 取得本次可用回调，筛选后只注册命中的工具。下面的 `ChatClient` 必须没有全量业务工具的默认注册，否则 `.tools(...)` 追加时不能达到缩小集合的目的。

        ```java
        import java.util.Arrays;
        import java.util.List;
        import java.util.Set;
        import org.springframework.ai.chat.client.ChatClient;
        import org.springframework.ai.mcp.SyncMcpToolCallbackProvider;
        import org.springframework.ai.tool.ToolCallback;

        static String askWithSelectedTools(
                ChatClient client, SyncMcpToolCallbackProvider provider,
                String question, Set<String> allowedNames) {

            List<ToolCallback> selected = Arrays.stream(provider.getToolCallbacks())
                    .filter(tool -> allowedNames.contains(tool.getToolDefinition().name()))
                    .toList(); // allowedNames 使用宿主实际注册的名称，可能含 MCP 连接前缀。

            return client.prompt()
                    .user(question)
                    .tools(selected) // 只暴露筛选后的工具，而不是全部 Provider。
                    .call()
                    .content();
        }
        ```

        `allowedNames` 可以来自 Agent 工具白名单，也可以是“用户有权使用的工具集合 ∩ 本次问题检索命中的集合”。应在有效请求身份下解析 Modern MCP 的 Provider，不要把带用户身份的回调长期缓存后交给其他用户。这里没有强制引入 AI 检索：可以先用业务规则完成最简单的版本。

    2. **方案 B：模型主动搜索工具（Spring AI 已有实现）。** 这种模式一般称 Tool Search 或工具检索，也常被类比为 Tool RAG。不同之处在于，普通 RAG 检索出的是参考文档，而 Tool Search 检索出的是工具引用；宿主还需要把引用对应的完整工具定义加入下一次模型请求，并保留可执行的 `ToolCallback`。

3. **整体架构 · `ToolSearchToolCallingAdvisor` 怎样修改原来的工具调用循环？**

    Spring AI 的 `ToolSearchToolCallingAdvisor` 自 **2.0.0** 提供，继承 `ToolCallingAdvisor`。它不是另加一个普通 RAG 拦截器，而是替换默认工具调用 Advisor，复用原有的执行循环，在循环初始化和每次模型请求之前增加工具检索与定义注入。[Advisor API](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/chat/client/advisor/toolsearch/ToolSearchToolCallingAdvisor.html) · [2.1.0 实现源码](https://github.com/spring-projects/spring-ai/blob/v2.1.0/advisors/spring-ai-tool-search-advisor/src/main/java/org/springframework/ai/chat/client/advisor/toolsearch/ToolSearchToolCallingAdvisor.java)

    ```mermaid
    flowchart TD
        subgraph SOURCE["① 工具接入与候选集合"]
            MCP["多个 MCP Server / MCP Gateway"] -->|"tools/list"| P["SyncMcpToolCallbackProvider"]
            LOCAL["本地 @Tool / 自定义 ToolCallback"] --> C["本次可用 ToolCallback 集合"]
            P --> C
            C --> ACL["应用侧权限、领域过滤（可选领域过滤）"]
        end

        subgraph INIT["② 初始化 · ToolSearchToolCallingAdvisor"]
            ACL --> I["doInitializeLoop() / initializeSession()"]
            I --> DEF["ToolCallingManager.resolveToolDefinitions()"]
            DEF --> REF["ToolReference · 名称 + 摘要"]
            REF --> IDX["ToolIndex.indexTools(sessionId, references)"]
            I --> MAP["请求内缓存：工具名 → ToolCallback"]
            I --> SUF["补充 System Message 搜索说明"]
        end

        subgraph LOOP["③ Tool Calling Loop · 按需暴露"]
            BEFORE["doBeforeCall() / prepareIteration()"] --> OPT["重建 ToolCallingChatOptions.toolCallbacks"]
            OPT --> MODEL["ChatModel.call()"]
            MODEL --> CHECK{"模型有工具调用？"}
            CHECK -->|否| END["返回最终回复"]
            CHECK -->|是| MAN["ToolCallingManager.executeToolCalls()"]
            MAN --> CHOOSE{"按工具名称匹配回调"}
            CHOOSE -->|toolSearchTool| SEARCH["ToolSearchTool.toolSearchTool()"]
            SEARCH -->|"ToolSearchRequest"| Q["ToolIndex.search()"]
            Q -->|"ToolSearchResponse"| NAMES["匹配工具名称列表"]
            CHOOSE -->|业务工具| CALL["ToolCallback.call()"]
            CALL --> REM["MCP Client.tools/call 或本地执行"]
            NAMES --> MSG["ToolResponseMessage / conversationHistory"]
            REM --> MSG
            MSG --> BEFORE
        end
        SUF --> BEFORE
        IDX -.-> Q
        MAP -. "按搜索结果取回真实回调" .-> BEFORE

        style SOURCE fill:#3b82f610,stroke:#3b82f6
        style INIT fill:#0d948810,stroke:#0d9488
        style LOOP fill:#f59e0b10,stroke:#d97706
    ```

    上图展示默认回传模型的路径；人工确认、`returnDirect`、调用次数限制等仍属于原工具执行循环的控制逻辑。同步代码对应 `doInitializeLoop()` 与 `doBeforeCall()`；流式路径对应 `doInitializeLoopStream()` 与 `doBeforeStream()`。

    | 阶段 | 模型本次可见的工具 | 应用执行什么 |
    |---|---|---|
    | 第一次模型请求 | `toolSearchTool` | 模型提出搜索请求，例如搜索“查询订单状态、配送进度”。 |
    | 第一次工具执行 | 搜索工具 | `ToolIndex.search(...)` 返回候选工具引用，如 `platform_order_queryOrder`、`platform_logistics_queryOrder`。不执行订单查询，不调用业务 MCP 的 `tools/call`。 |
    | 第二次模型请求 | 搜索工具 + 命中的真实工具定义 | 模型读取两个工具各自的 JSON Schema，生成 `orderId: 1001`。 |
    | 第二次工具执行 | 被选中的业务工具 | 对应 MCP 回调向平台发出真正的 `tools/call`。假设模型同批请求订单和物流，则有两次业务工具执行。 |
    | 第三次模型请求 | 搜索工具 + 已发现工具（依策略及当前消息而定） | 模型结合返回的订单状态和配送进度组织回答。 |

    这里通常是 **3 次模型调用、1 次本地搜索、2 次业务 MCP 工具调用**。对比全量加载工具的理想路径，增加了一次模型调用，换取较小的工具上下文。模型也可能分多次搜索或调用，也可能直接回答，无固定次数保证。

    注意：索引初始化可能需要先取得全部候选工具的定义，仍可能访问多个 MCP Server 的 `tools/list`。Tool Search 优化的是**发送给聊天模型的工具定义集合**，并不自动消除全量工具发现、索引构建和网络连接成本。[动态发现指南](https://docs.spring.io/spring-ai/reference/guides/dynamic-tool-search.html)

4. **核心组件与接口 · 索引的是什么，检索的是什么？**

    | 组件 | Java 类型 | 主要作用 |
    |---|---|---|
    | `ToolSearchToolCallingAdvisor` | `ToolCallingAdvisor` 的子类 | 在工具循环中维护索引并控制每次发送给模型的工具集合。 |
    | `ToolSearchTool` | 内置工具类 | 通过 `toolSearchTool(query, maxResults, categoryFilter, toolContext)` 执行工具检索，返回匹配工具的名称列表。由 Advisor 封装为回调，无需自行写 `@Tool`。 |
    | `ToolIndex` | 接口 | 定义索引构建、搜索与清理的统一规范。 |
    | `ToolReference` | 工具引用数据对象 | 搜索索引的基本单位；默认 Advisor 将工具名和 Description 转成名称及摘要。 |
    | `ToolSearchRequest` | 搜索请求数据对象 | 描述搜索词、会话范围、结果数量及相关过滤条件。 |
    | `ToolSearchResponse` | 搜索响应数据对象 | 封装匹配的工具引用等搜索结果。 |
    | `ToolIndexEvictionStrategy` | 索引淘汰策略接口 | 控制何时清理不再使用的会话索引。 |

    `ToolIndex` 的接口如下（省略注解和默认实现的具体代码）：

    ```java
    public interface ToolIndex {
        void indexTool(String sessionId, ToolReference reference);
        default void indexTools(String sessionId, List<ToolReference> references) {
            references.forEach(ref -> indexTool(sessionId, ref));
        }
        ToolSearchResponse search(ToolSearchRequest request);
        void clearIndex(String sessionId);
    }
    ```

    批量建索引可以由实现类重写 `indexTools(...)`，例如将多条工具说明批量送去做 Embedding。工具的完整 JSON Schema 和执行逻辑依然保留在原有回调中。**向量库用于找工具，不存储可执行的 Java 方法或 MCP Client 实例。** [ToolIndex API](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/tool/toolsearch/ToolIndex.html)

    ```mermaid
    classDiagram
        class ToolCallingAdvisor
        class ToolSearchToolCallingAdvisor {
            +builder()
            +evictSession(sessionId)
        }
        class ToolSearchTool {
            +toolSearchTool(query, maxResults, categoryFilter, toolContext)
        }
        class ToolIndex {
            <<interface>>
            +indexTool(sessionId, reference)
            +indexTools(sessionId, references)
            +search(request) ToolSearchResponse
            +clearIndex(sessionId)
        }
        class RegexToolIndex
        class LuceneToolIndex
        class VectorToolIndex
        class DecisionToolIndex
        class ToolIndexEvictionStrategy {
            <<interface>>
        }
        ToolCallingAdvisor <|-- ToolSearchToolCallingAdvisor
        ToolSearchToolCallingAdvisor --> ToolSearchTool
        ToolSearchToolCallingAdvisor --> ToolIndex
        ToolSearchToolCallingAdvisor --> ToolIndexEvictionStrategy
        ToolSearchTool --> ToolIndex
        ToolIndex <|.. RegexToolIndex
        ToolIndex <|.. LuceneToolIndex
        ToolIndex <|.. VectorToolIndex
        ToolIndex <|.. DecisionToolIndex
    ```

4. 如何选择索引 · 与 RAG 的检索策略有什么联系？

    Spring AI 2.1.0 提供以下四种 `ToolIndex` 实现。[检索策略官方说明](https://docs.spring.io/spring-ai/reference/api/tools/tool-search-tool.html#_search_strategies)

    | 实现类 | 配置值 | 原理与额外依赖 | 适用情况 |
    |---|---|---|---|
    | `RegexToolIndex` | `regex`（默认） | 依据正则表达式匹配工具名称；无需 Embedding。 | 工具命名规范，适合按前缀或关键词筛选。 |
    | `LuceneToolIndex` | `lucene` | Apache Lucene 全文检索；Starter 已包含 Lucene。 | 关键词明确、工具名称和描述具有区分度；无需模型参与搜索。 |
    | `VectorToolIndex` | `vector` | 通过 `VectorStore` 对工具名称及摘要进行语义索引，再进行相似度召回。 | 用户描述与工具名称差异较大，例如“这个包裹还要多久到”。 |
    | `DecisionToolIndex` | `decision` | 由 `DecisionModel` 判断候选工具是否适用，并给出相关性结果。 | 候选较少或经过粗筛，希望识别无适用工具的场景。 |

    `DecisionToolIndex` 在搜索时需要让决策模型看到本会话的候选信息；若直接输入数百个工具的说明，可能把上下文压力转移到决策模型。因此，更合理的工程方案通常是先用关键词或向量检索得到小候选集，再做决策筛选。混合检索、重排和业务权限过滤可以自行实现 `ToolIndex`，不要误认为配置 `decision` 或 `vector` 就会自动开启混合检索。

    对于中文工具描述，应当实际验证 Lucene 分析器的分词效果，以及查询语言与工具描述的匹配情况。索引策略选择以召回效果、延迟和成本为准，而不是单纯追求复杂度。

    - 2.1.0 的方案究竟是不是“先压缩需求，再让模型读全量目录”？

        不是固定这样执行。`ToolSearchToolCallingAdvisor` 负责渐进式暴露；`ToolIndex` 是可替换的检索策略，两者属于不同层次。首次模型请求提供用户问题和搜索工具；主模型自己产生搜索 query（不是必须先做一轮独立需求摘要），框架执行索引搜索，下一次请求再注入命中的完整工具定义。只有选用 `DecisionToolIndex` 时，检索阶段才需要把候选工具信息交给另一个决策模型（逻辑角色不同，也可以使用同一底层模型服务）。

        ```mermaid
        flowchart TD
            Q[主模型生成工具检索 query] --> K{ToolIndex 实现}
            K -->|regex · 默认| R[正则匹配工具名]
            K -->|lucene| L[关键词检索]
            K -->|vector| V[查询 Embedding 与向量相似度]
            K -->|decision| D[DecisionModel 分析候选工具]
            R & L & V & D --> T[候选 ToolReference]
            T --> A[Advisor 查回 ToolCallback]
            A --> M[下一轮模型请求 · 完整 Schema]
        ```

        例如有 600 项能力，用户问“订单未发货的话，算一下能退多少钱”。主模型可以先搜索订单状态；查到未发货后，再搜索退款计算，不需要知道所有工具名。`DecisionToolIndex` 每次搜索仍需将会话候选工具提交给决策模型，因此数百工具时宜先用 Lucene/向量等缩小范围，再用决策模型精筛。`600 → 30 → 5` 是自定义两阶段检索示例，不是 Spring AI 默认 pipeline。默认索引为 Regex，整个 Tool Search 功能默认关闭。[Spring AI Tool Search 参考](https://docs.spring.io/spring-ai/reference/api/tools/tool-search-tool.html)

#### 部署

1.  Spring Boot 最简实现 · 在原来的 MCP 宿主上开启 Tool Search

    ```xml
    <dependency>
        <groupId>org.springframework.ai</groupId>
        <artifactId>spring-ai-starter-tool-search-advisor</artifactId>
    </dependency>
    ```

    `application.yml` 追加配置：
    
    ```yaml
    spring:
      ai:
        chat:
          client:
            tool-search-advisor:
              enabled: true
              tool-index-type: lucene
              max-results: 5
              reference-tool-name-accumulation: false
              session-id-key-name: toolSearchSessionId
              lucene:
                min-score-threshold: 0.25
              eviction:
                lru-max-sessions: 1000
                ttl: 30m
    ```

    使用 Spring Boot 自动配置的 `ChatClient.Builder`（不是直接调用 `ChatClient.builder(chatModel)` 绕过自动配置）：

    ```java
    import org.springframework.ai.chat.client.ChatClient;
    import org.springframework.ai.mcp.SyncMcpToolCallbackProvider;
    import org.springframework.context.annotation.Bean;
    import org.springframework.context.annotation.Configuration;

    @Configuration(proxyBeanMethods = false)
    class ToolSearchConfiguration {
        @Bean
        ChatClient toolSearchChatClient(
                ChatClient.Builder builder,
                SyncMcpToolCallbackProvider mcpTools) {

            return builder
                    .defaultTools(mcpTools) // 保留 Provider，按请求取得可用回调。
                    .build();             // 自动配置使用 ToolSearchToolCallingAdvisor。
        }
    }
    ```

    调用时，必须提供索引会话标识：

    ```java
    static String ask(ChatClient client, String sessionId, String question) {
        return client.prompt()
                .user(question)
                .advisors(a -> a.param("toolSearchSessionId", sessionId))
                .call()
                .content();
    }
    ```

    这里自定义了 `toolSearchSessionId`，只是为了单独展示工具索引会话的传递。如果已经使用 `SessionAdvisors`，也可以保持默认键并复用框架传入的会话标识。真实项目应由后端验证会话归属，不应使用未经校验的前端 ID 作为权限依据。以上是可信、共用工具目录的装配示例；不同身份拥有不同工具时，应按本次身份选择工具来源或先过滤候选，不能把所有私有工具无条件注册为默认工具。[自动配置与会话隔离](https://docs.spring.io/spring-ai/reference/api/tools/tool-search-tool.html)

    如果需要自行构建 Advisor，也可以不启用上述自动配置，改为引入 `spring-ai-tool-search-advisor`（Lucene 等检索依赖按需引入）并显式装配：

    ```java
    import org.springframework.ai.chat.client.ChatClient;
    import org.springframework.ai.chat.client.advisor.toolsearch.ToolSearchToolCallingAdvisor;
    import org.springframework.ai.chat.model.ChatModel;
    import org.springframework.ai.mcp.SyncMcpToolCallbackProvider;
    import org.springframework.ai.tool.toolsearch.LuceneToolIndex;
    import org.springframework.ai.tool.toolsearch.ToolIndex;

    static ChatClient build(ChatModel model, SyncMcpToolCallbackProvider mcpTools) {
        ToolIndex index = new LuceneToolIndex();

        var advisor = ToolSearchToolCallingAdvisor.builder()
                .toolIndex(index)
                .maxResults(5)
                .referenceToolNameAccumulation(false)
                .sessionIdKeyName("toolSearchSessionId")
                .build();

        return ChatClient.builder(model)
                .defaultTools(mcpTools)
                .defaultAdvisors(advisor) // 这是 ToolCallingAdvisor 的替代实现。
                .build();
    }
    ```

    自动配置与手动构建是两条可替换的方案，不需要同时添加普通的 `ToolCallingAdvisor`。使用 Spring AI 2.1.0 文档提供的 Builder 参数即可。这里的代码给出装配逻辑，模型凭据、实际 MCP 连接、身份认证等沿用宿主原有配置。[手动构建示例](https://docs.spring.io/spring-ai/reference/guides/dynamic-tool-search.html)

2. 配置与索引生命周期 · 防止工具集合越用越大

    以下键均位于 `spring.ai.chat.client.tool-search-advisor` 下。

    | 配置项 | 框架默认值 | 作用 |
    |---|---|---|
    | `enabled` | `false` | 启用工具检索 Advisor。 |
    | `tool-index-type` | `regex` | 选择索引实现；应用自行提供的 `ToolIndex` Bean 优先。 |
    | `max-results` | `null` | 设置每次工具搜索的候选数量；未指定时允许模型选择，内置说明提示 5。这里不是整个任务的调用次数限制。 |
    | `reference-tool-name-accumulation` | `true` | 是否把消息中历次工具搜索命中的名称累积起来。设为 `false` 时，以最近一次搜索批次的命中结果为准。 |
    | `session-id-key-name` | `chat_memory_conversation_id` | 从 Advisor context 读取会话标识使用的键。 |
    | `system-message-suffix` | `null`（使用内置模板） | 指导模型如何使用搜索工具。 |
    | `advisor-order` | `HIGHEST_PRECEDENCE + 300` | 工具检索 Advisor 在调用链中的默认顺序。 |
    | `lucene.min-score-threshold` | `0.25` | Lucene 检索最低分；该分数不是概率。 |
    | `decision.applicability-threshold` | `0.5` | 决策索引判断是否存在适用工具的阈值。 |
    | `decision.minimum-relevance` | `0.0` | 决策索引保留候选的最低相关性概率。 |
    | `eviction.lru-max-sessions` | `1000` | LRU 保留的活跃会话索引数量上限。 |
    | `eviction.ttl` | `null` | 可选空闲淘汰时间，例如 `30m`；设定后结合 LRU 和 TTL 策略。 |

    这里配置的 5 个候选并不是整个任务中最多存在 5 个工具。模型可以发起多次搜索，一批并行搜索也可能各自返回候选。默认累积模式还会保留较早搜索命中的工具，使模型可见集合再次增长。设为 `false` 有利于控制窗口，但也可能让较早发现、后续仍需要的工具退出可用集合，需要再次搜索。还要单独限制总工具调用次数和整轮 Token 预算。

    Spring AI 2.1.0 的实现对每个会话缓存工具索引。每次初始化根据候选工具的名称及摘要计算指纹，发生变化才清理旧索引并重新建立。索引复用并不意味着 MCP 工具目录永不刷新，也不意味着把某一用户的 `ToolCallback` 缓存到其他会话。回调映射在请求中维护，索引与调用身份是不同概念。[2.1.0 Advisor 源码](https://github.com/spring-projects/spring-ai/blob/v2.1.0/advisors/spring-ai-tool-search-advisor/src/main/java/org/springframework/ai/chat/client/advisor/toolsearch/ToolSearchToolCallingAdvisor.java)

    默认的 `LruEvictionStrategy` 最多保留 1,000 个会话索引；还可以使用 `TtlEvictionStrategy`、`CompositeEvictionStrategy`、`AlwaysEvictStrategy` 或 `NeverEvictStrategy`。框架按请求访问触发淘汰判断，应用可通过 `advisor.evictSession(sessionId)` 主动释放索引。例如用户退出、会话被删除时，调用方可以同步清理相应索引。大规模部署时还要考虑每个会话重复索引的 CPU、内存和向量化成本，可自行构建共享工具描述索引并实施请求级权限隔离。[索引淘汰配置](https://docs.spring.io/spring-ai/reference/api/tools/tool-search-tool.html#_index_eviction)

    