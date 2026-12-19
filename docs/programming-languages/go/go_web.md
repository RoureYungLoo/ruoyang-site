---
title: Go Web
order: 3
---

# 资源推荐

《Go Web 编程》

[《Go Web 编程》 | Go 技术论坛](https://learnku.com/docs/build-web-application-with-golang)

[Go Web 示例 - 通过示例学习 Go 中的 Web 编程](https://gowebexamples.golang.ac.cn/)

# 项目推荐

| 排名 | 项目                                                         | GitHub Stars | 定位与主要特点                                           |
| ---- | ------------------------------------------------------------ | ------------ | -------------------------------------------------------- |
| 1    | [Gin](https://github.com/gin-gonic/gin?utm_source=chatgpt.com) | **89,676**   | 轻量 HTTP 框架；路由、中间件、参数绑定，适合通用 API     |
| 2    | [Fiber](https://github.com/gofiber/fiber?utm_source=chatgpt.com) | **40,386**   | 基于 fasthttp；Express 风格，提供丰富的路由和中间件      |
| 3    | [Echo](https://github.com/labstack/echo?utm_source=chatgpt.com) | **32,886**   | 基于 `net/http`；轻量 API 框架，支持统一错误处理         |
| 4    | [Beego](https://github.com/beego/beego?utm_source=chatgpt.com) | **32,460**   | 全栈 MVC 框架；内置 ORM、Session、缓存等组件             |
| 5    | **[fasthttp](https://github.com/valyala/fasthttp?utm_source=chatgpt.com)** | **23,530**   | **HTTP 客户端和服务端底层库；侧重高吞吐、低内存分配**    |
| 6    | [GoFr](https://github.com/gofr-dev/gofr?utm_source=chatgpt.com) | **20,770**   | 微服务应用框架；集成数据源、日志、指标和链路追踪         |
| 7    | [GoFrame](https://github.com/gogf/gf?utm_source=chatgpt.com) | **13,322**   | 模块化应用框架；HTTP、ORM、配置、校验、工具链较完整      |
| 8    | [Revel](https://github.com/revel/revel?utm_source=chatgpt.com) | **13,207**   | 全栈 MVC 框架；模板、表单、会话和热重载                  |
| 9    | [Hertz](https://github.com/cloudwego/hertz?utm_source=chatgpt.com) | **7,414**    | 强调性能和扩展性的 HTTP 框架；支持 Netpoll / Go Net      |
| 10   | [Goa](https://github.com/goadesign/goa?utm_source=chatgpt.com) | **6,122**    | API 设计与代码生成框架；通过 DSL 生成 HTTP/gRPC 服务     |
| 11   | [Goravel](https://github.com/goravel/goravel?utm_source=chatgpt.com) | **4,964**    | Laravel 风格全栈框架的项目骨架；配套 ORM、认证、队列等   |
| 12   | [Huma](https://github.com/danielgtaylor/huma?utm_source=chatgpt.com) | **4,579**    | 类型驱动 API 框架层；自动校验、OpenAPI，可组合多种路由器 |
| 13   | [shadcn-templ](https://github.com/axadrn/shadcn-templ?utm_source=chatgpt.com) | **1,815**    | Go + templ 的 UI 组件库                                  |
| 14   | [Goyave](https://github.com/go-goyave/goyave?utm_source=chatgpt.com) | **1,786**    | 企业 REST API 框架；强调校验、架构规范和可维护性         |
| 15   | [Fuego](https://github.com/go-fuego/fuego?utm_source=chatgpt.com) | **1,780**    | 基于 `net/http`，从 Go 类型和处理函数生成 OpenAPI        |
| 16   | [Atreugo](https://github.com/savsgio/atreugo?utm_source=chatgpt.com) | **1,301**    | 基于 fasthttp 的轻量 Web 框架，提供路由和中间件          |

**Iris、Gear、Gearbox 是 Web 框架；Chi、HttpRouter、BunRouter、fasthttp/router 是路由器；go-zero、Kratos 更偏微服务框架。**

延续前面的方式，按 GitHub Stars 降序排列。**统计时间：2026 年 12 月 4 日 00:37，北京时间。**

## 一、其他项目

| 项目                                                         | GitHub Stars | 类型 / 底层                            | 主要特点                                                     |
| ------------------------------------------------------------ | ------------ | -------------------------------------- | ------------------------------------------------------------ |
| [**go-zero**](https://github.com/zeromicro/go-zero?utm_source=chatgpt.com) | **33,455**   | HTTP/RPC 微服务框架；`net/http` + gRPC | 提供代码生成、超时控制、限流、熔断和过载保护，适合建设完整的微服务系统。[GitHub](https://github.com/zeromicro/go-zero/blob/master/readme.md?utm_source=chatgpt.com) |
| [**Kratos**](https://github.com/go-kratos/kratos?utm_source=chatgpt.com) | **26,052**   | HTTP/gRPC 微服务框架                   | 以 Protobuf 定义接口，生成 HTTP/gRPC 代码；配置、注册发现、中间件等组件可组合。[GitHub](https://github.com/go-kratos/kratos?utm_source=chatgpt.com) |
| [**Iris**](https://github.com/kataras/iris?utm_source=chatgpt.com) | **25,553**   | 功能较完整的 Web 框架；`net/http`      | 提供路由、依赖注入、MVC、校验、错误处理和中间件，适合希望框架承担更多应用开发工作的团队。[GitHub](https://github.com/kataras/iris?utm_source=chatgpt.com) |
| [**Chi**](https://github.com/go-chi/chi?utm_source=chatgpt.com) | **23,254**   | 轻量路由器；`net/http`                 | 直接兼容标准 Handler 和中间件，支持路由分组、子路由挂载、Context；没有外部依赖。[GitHub](https://github.com/go-chi/chi?utm_source=chatgpt.com) |
| [**HttpRouter**](https://github.com/julienschmidt/httprouter?utm_source=chatgpt.com) | **17,143**   | 专用 HTTP 路由器；`net/http`           | 使用压缩 Radix 树匹配路由，接口精简，关注路由效率和内存开销。[GitHub](https://github.com/julienschmidt/httprouter?utm_source=chatgpt.com) |
| [**Gearbox**](https://github.com/gogearbox/gearbox?utm_source=chatgpt.com) | **804**      | 轻量 Web 框架；`fasthttp`              | 提供路由、参数、中间件链、路由组和静态文件功能，可以作为 fasthttp 路线的补充候选。[GitHub](https://github.com/gogearbox/gearbox?utm_source=chatgpt.com) |
| [**BunRouter**](https://github.com/uptrace/bunrouter?utm_source=chatgpt.com) | **782**      | 轻量路由器；兼容 `net/http`            | 支持中间件、错误返回，以及静态路径、参数路径、通配路径的明确匹配优先级。[uptrace/bunrouter: Golang HTTP router · GitHub](https://github.com/uptrace/bunrouter?utm_source=chatgpt.com) |
| [**Gear**](https://github.com/teambition/gear?utm_source=chatgpt.com) | **542**      | 轻量 Web 框架；`net/http`              | 可组合的中间件、路由、Context 和错误处理，适合希望保留标准库生态的服务。[GitHub](https://github.com/teambition/gear?utm_source=chatgpt.com) |
| [**fasthttp/router**](https://github.com/fasthttp/router?utm_source=chatgpt.com) | **503**      | 专用路由器；`fasthttp`                 | 为 fasthttp 提供 Radix 树路由和路径参数处理，适合自行组合 HTTP 服务组件。[GitHub](https://github.com/fasthttp/router?utm_source=chatgpt.com) |

## 二、项目选择

### 1. 想兼顾性能、简洁和标准库生态：Chi

**Chi 是我最建议你补充了解的一个。**

它的使用方式接近标准 `net/http`，路由分组、子路由、中间件组合都比较方便。你可以保留对 HTTP 服务结构的控制，按需要选择参数校验、数据库、日志等组件。官方明确强调与 `net/http` 的兼容性。[GitHub](https://github.com/go-chi/chi?utm_source=chatgpt.com)

需要接受的成本是：**它主要解决路由与中间件组织，业务开发配套需要自己组合。**

### 2. 想要轻量路由，同时保留错误处理便利：BunRouter

BunRouter 值得放进 Gin、Echo、Chi 的对照测试里。它把中间件、错误返回和路由优先级结合起来，适合希望 HTTP 层保持精简、又不想重复组织错误处理的项目。其默认 Handler 使用自身的 Request 类型并返回 `error`，也提供标准 Handler 的兼容方式。[uptrace/bunrouter: Golang HTTP router · GitHub](https://github.com/uptrace/bunrouter?utm_source=chatgpt.com)

### 3. 想要功能较完整的 Web 框架：Iris

Iris 提供的能力比纯路由器更多，包括 MVC、依赖注入和较完整的 HTTP 开发配套。**如果你希望框架帮助组织应用结构，可以把它加入候选。** 相应地，需要学习和接受更多框架约定。[GitHub](https://github.com/kataras/iris?utm_source=chatgpt.com)

### 4. 想建设完整微服务系统：go-zero / Kratos

这两个项目的优势主要体现在工程和治理层面：

- **go-zero**：代码生成与限流、熔断、过载保护等能力集成较多。
- **Kratos**：强调 Protobuf 接口契约、统一 HTTP/gRPC 传输层和组件组合。[GitHub](https://github.com/zeromicro/go-zero/blob/master/readme.md?utm_source=chatgpt.com)

因此，选择它们通常是为了改善服务开发、治理和维护，**不能据此推断它们的单机 HTTP 吞吐一定高于 Gin、Fiber 或 Hertz。**

## 三、高并发

我建议这样安排下一轮比较：

| 你的侧重点                                | 优先纳入的新增候选   |
| ----------------------------------------- | -------------------- |
| 标准库兼容、结构简单、方便长期维护        | **Chi**              |
| 轻量路由、错误处理、明确的路由优先级      | **BunRouter**        |
| 研究路由实现，或自行组合 HTTP 服务组件    | **HttpRouter**       |
| 已决定使用 fasthttp，希望自行搭建上层能力 | **fasthttp/router**  |
| 希望 Web 框架提供更多应用开发功能         | **Iris**             |
| 多个 HTTP/RPC 服务的统一开发与治理        | **go-zero / Kratos** |

**如果当前重点仍是广告请求这类高频 HTTP 接口，我会优先把 Chi、BunRouter 加入你原来 Gin、Echo、Hertz 的候选范围。** 最终用相同业务逻辑、请求体和下游调用，对比 P99 延迟、CPU 开销、内存分配与 GC；Stars 和项目自己的微基准都不足以决定生产选型。