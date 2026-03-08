# 基于 LLM 的 RAG 智能体项目

## 项目简介
本项目是一个基于大语言模型（LLM）的检索增强生成（RAG）智能体系统，提供 Web 界面进行文档管理、智能问答及公式识别计算。

## 系统架构
```mermaid
graph TD
    subgraph UI_Layer [用户界面层]
        Gradio[Gradio Web UI]
    end

    subgraph Service_Layer [服务与接口层]
        FastAPI[FastAPI Backend]
        Auth[用户认证 JWT/Token]
    end

    subgraph Core_Logic [核心逻辑层]
        LC[LangChain 编排]
        DP[文档处理器 RAG]
        FP[公式处理器 OCR/计算]
        MCP[MCP 管理器 工具注册]
    end

    subgraph Storage_Layer [数据存储层]
        Chroma[ChromaDB 向量库]
        UserData[JSON 用户数据]
        FormulaDB[公式代码库 Py/JSON]
    end

    subgraph External_APIs [外部 API 服务]
        LLM[LLM 服务 OpenAI/Qwen]
        LlamaParse[LlamaParse 文档解析]
    end

    Gradio <--> FastAPI
    FastAPI --> Auth
    FastAPI --> DP
    FastAPI --> FP
    FastAPI --> MCP

    DP --> LC
    FP --> LC
    LC <--> LLM
    
    DP <--> Chroma
    DP -.-> LlamaParse
    FP <--> FormulaDB
    Auth <--> UserData
    
    MCP -.-> DP
    MCP -.-> FP
```

## 核心功能
- **文档 RAG 系统**：支持多格式文档上传、向量化存储（ChromaDB）及智能检索问答。
- **公式识别与计算**：支持图片/手绘公式 OCR 识别，并自动转换为 Python 代码工具进行精确计算。
- **MCP 集成**：内置 Model Context Protocol (MCP) 支持，可将项目功能快速注册为标准工具接口。
- **用户管理**：支持多用户认证、角色管理及会话安全。

## 技术栈
- **前端界面**：Gradio (提供交互式 Web 界面)
- **后端框架**：FastAPI (处理 API 请求与路由)
- **大模型编排**：LangChain (连接 LLM 与各种工具/数据库)
- **向量数据库**：ChromaDB (存储文档向量，支持语义检索)
- **外部模型**：OpenAI GPT-4o, Qwen-Max, Qwen-VL (多模态支持)
- **文档解析**：LlamaParse (复杂 PDF 结构化解析)

## 连接与交互方式
- **Web 交互**：Gradio 通过内部接口与 FastAPI 通信，支持流式输出。
- **API 接口**：FastAPI 提供标准 RESTful API，支持外部系统集成。
- **工具调用**：通过 MCP (Model Context Protocol) 协议，将内部函数动态注册为 LLM 可调用的工具。
- **数据流**：用户上传文档 -> LlamaParse 解析 -> LangChain 切分 -> OpenAI Embedding 向量化 -> ChromaDB 存储。
- **计算流**：公式图片 -> Qwen-VL 识别 -> LLM 生成 Python 代码 -> 本地沙箱执行 -> 返回精确结果。

## 快速开始
1. **安装依赖**：
   ```bash
   pip install -r requirements.txt
   # 或使用 uv
   uv sync
   ```
2. **配置环境**：
   复制 `.env.example` 为 `.env` 并填入 API Key。
   *注：如需文件分析功能，需配置 `LLAMA_CLOUD_API_KEY`。*
3. **启动服务**：
   ```bash
   python webui.py
   ```
   访问 `http://localhost:18000`

## 项目结构
- `src/`：核心源代码（API、认证、文档处理、公式处理、MCP 等）
- `tests/`：单元测试、集成测试及示例代码
- `database/`：持久化存储（向量库、用户数据、公式代码）

## 测试说明
测试文件已统一移动至 `tests/` 目录：
- `tests/test_mcp.py`：MCP 模块单元测试
- `tests/test_mcp_fix.py`：代码自动修复功能测试
- `tests/examples_mcp.py`：MCP 使用示例
- `tests/samples/`：测试用例样本数据
