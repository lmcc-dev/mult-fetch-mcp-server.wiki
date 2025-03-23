# Fetchers 模块调用关系图

## 概述

该文档描述了 `fetch-mcp` 项目中 `fetchers` 模块各组件之间的调用关系图，以便更好地理解数据流和代码组织结构。

## 模块调用关系图

```mermaid
graph TD
    subgraph "API 接口层"
        A[fetch.ts API 接口] --> B[Fetcher 统一类]
    end

    subgraph "核心抽象层"
        B --> C[FetcherFactory 工厂类]
        C -->|创建| D[IFetcher 抽象接口]
    end

    subgraph "基础实现"
        E[BaseFetcher 基础抓取器]
        E -->|提供基础方法| F[createSuccessResponse]
        E -->|提供基础方法| G[createErrorResponse]
        E -->|提供基础方法| H[handleContentChunking]
        E -->|提供基础方法| I[getChunkContent]
        E -->|提供基础方法| J[processWithContentExtraction]
    end

    subgraph "具体实现"
        K[BrowserFetcher 浏览器抓取器] -.->|继承| E
        L[NodeFetcher Node抓取器] -.->|继承| E
        K -->|实现| D
        L -->|实现| D
        C -->|创建| K
        C -->|创建| L
    end

    subgraph "BrowserFetcher 内部组件"
        K -->|使用| M[BrowserInstance]
        K -->|使用| N[PageOperations]
        K -->|使用| O[CookieManager]
    end

    subgraph "NodeFetcher 内部组件"
        L -->|使用| P[HttpClient]
    end

    subgraph "公共工具"
        Q[ContentProcessor]
        R[ContentExtractor]
        S[ChunkManager]
        T[ContentSizeManager]
        U[ErrorHandler]
        V[Logger]
    end

    K -->|调用| Q
    K -->|调用| R
    K -->|调用| S
    K -->|调用| T

    L -->|调用| Q
    L -->|调用| R
    L -->|调用| S
    L -->|调用| T
    L -->|调用| U

    E -->|调用| S
    E -->|调用| T
    E -->|调用| R

    B -->|调用| V
    C -->|调用| V
    K -->|调用| V
    L -->|调用| V
    E -->|调用| V
```

## 数据流描述

1. **外部API调用流程**：
   - 外部应用调用 `fetch.ts` 中的 API 函数（如 `fetchHtml`、`fetchJson`、`fetchTxt`、`fetchMarkdown`）
   - API 函数调用 `Fetcher` 类的相应静态方法
   - `Fetcher` 类使用 `FetcherFactory` 创建合适的抓取器实例
   - 抓取器实例执行具体的获取逻辑并返回结果

2. **工厂模式实现**：
   - `FetcherFactory` 根据请求参数（如 `useBrowser`、`useNodeFetch`、`autoDetectMode`）决定创建哪种类型的抓取器
   - 默认情况下优先使用 `NodeFetcher`，因为它更轻量级

3. **抓取器内部处理流程**：
   - 所有抓取器继承自 `BaseFetcher`，获得通用功能如结果创建、内容分块处理、内容提取等
   - `BrowserFetcher` 使用 Puppeteer 实现浏览器模式下的网页获取
   - `NodeFetcher` 使用 node-fetch 实现标准模式下的网页获取
   - 两种抓取器都实现了 `IFetcher` 接口定义的方法

4. **内容处理流程**：
   - 根据用户需求提供不同格式的内容（HTML、JSON、纯文本、Markdown）
   - 支持内容提取，可以智能提取网页主要内容
   - 支持内容分块，处理大型内容的分段获取

## 主要组件职责

### API 层

- **fetch.ts**：提供简洁的外部 API 接口
- **Fetcher**：统一抓取器类，提供静态方法获取不同格式的内容

### 抽象层

- **FetcherFactory**：工厂类，创建合适的抓取器实例
- **IFetcher**：抓取器接口，定义所有抓取器必须实现的方法

### 实现层

- **BaseFetcher**：基础抓取器类，提供通用功能
- **BrowserFetcher**：浏览器模式抓取器，使用 Puppeteer 实现
- **NodeFetcher**：Node 模式抓取器，使用 node-fetch 实现

### 工具组件

- **BrowserInstance**：管理浏览器实例
- **PageOperations**：浏览器页面操作
- **CookieManager**：Cookie 管理
- **HttpClient**：HTTP 客户端
- **ContentProcessor**：内容处理器
- **ContentExtractor**：内容提取器
- **ChunkManager**：分块管理器
- **ContentSizeManager**：内容大小管理器
- **ErrorHandler**：错误处理器
- **Logger**：日志记录器

## 关键设计模式

1. **工厂模式**：使用 `FetcherFactory` 创建抓取器实例
2. **策略模式**：不同的抓取器实现相同的接口，提供不同的实现策略
3. **模板方法模式**：`BaseFetcher` 定义基本算法框架，子类实现具体步骤
4. **单例模式**：`BrowserInstance` 管理单一的浏览器实例

## 总结

`fetchers` 模块采用了清晰的分层设计和多种设计模式，提供了灵活且可扩展的网页内容获取功能。通过工厂模式和策略模式，系统可以根据不同的需求选择合适的抓取方式，同时通过基类提供通用功能减少重复代码。模块的每个组件都有明确的职责，遵循单一职责原则，便于维护和扩展。