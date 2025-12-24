# PaperGo - 智能论文阅读侧边栏助手

<div align="center">

**不离开当前页面，读懂任何英文论文**

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.109+-green.svg)](https://fastapi.tiangolo.com/)
[![LangChain](https://img.shields.io/badge/LangChain-1.0+-orange.svg)](https://python.langchain.com/)

</div>

---

## 📖 项目简介

PaperGo 是一款基于 Chrome/Edge 浏览器扩展的智能论文阅读助手，通过侧边栏 + RAG + 网页内容感知，让用户在阅读论文时随时提问、即时理解。

### 核心功能

- 🤖 **智能对话**：支持普通对话、网页问答、论文RAG三种模式
- 📄 **PDF管理**：上传论文，自动解析为Markdown，支持标签分类
- 🔍 **多策略检索**：向量检索、关键词检索、混合检索
- 🎨 **划线工具**：选中文本快速总结/翻译，支持自定义工具
- 🖼️ **多模态支持**：支持图片上传与理解
- 💾 **数据管理**：90天自动清理机制，保护隐私

---

## 🚀 快速开始

### 环境要求

- Python 3.11+
- Node.js 18+
- Docker & Docker Compose

### 本地开发

```bash
# 1. 克隆仓库
git clone https://github.com/your-org/papergo.git
cd papergo

# 2. 启动后端（Phase 1）
cd backend/langchain-service
docker-compose up -d

# 访问 API 文档
open http://localhost:8000/docs

# 3. 启动前端
cd frontend/chrome-extension
npm install
npm run dev

# 加载扩展到 Chrome
# 打开 chrome://extensions/
# 开启开发者模式，加载未打包的扩展
```

---

## 📚 技术栈

### 后端
- **框架**：FastAPI + LangChain
- **AI**：OpenAI GPT-4o-mini
- **PDF解析**：minerU
- **向量数据库**：Chroma (MVP) → Qdrant (生产)
- **数据库**：PostgreSQL 15
- **任务队列**：Celery + Redis

### 前端
- **框架**：React + TypeScript
- **扩展API**：Chrome Extension API (Manifest V3)
- **UI库**：Ant Design / shadcn/ui

---

## 📁 项目结构

```
papergo/
├── docs/                   # 📚 项目文档
│   ├── 01-PRD.md
│   ├── 02-技术选型.md
│   ├── 03-架构设计.md
│   └── ...
│
├── backend/                # 🔧 后端服务
│   └── langchain-service/
│       ├── app/
│       ├── tests/
│       └── docker-compose.yml
│
├── frontend/               # 🎨 前端扩展（预留）
│   └── chrome-extension/
│
└── README.md              # 📖 本文件
```

---

## 🗺️ 开发路线

### Phase 1: 快速验证（Week 1-2） ✅ 进行中
- 使用 LangServe 快速搭建
- 实现基础对话功能
- 熟悉 LangChain 技术栈

### Phase 2: 完整开发（Week 3-8）
- 自定义 API 接口
- 实现 6 大核心模块
- 完整功能上线

### Phase 3: 优化迭代（后续）
- 性能优化
- 用户反馈迭代
- 高级功能扩展

---

## 📖 文档

详细文档请查看 [`docs/`](./docs/) 目录：

- [产品需求文档 (PRD)](./docs/01-PRD.md)
- [技术选型](./docs/02-技术选型.md)
- [架构设计](./docs/03-架构设计.md)
- [MVP实施计划](./docs/04-MVP实施计划.md)
- [Phase 1 API文档](./docs/05-Phase1-API.md)
- [开发规范](./docs/06-开发规范.md)

---

## 🤝 贡献指南

1. Fork 本仓库
2. 创建功能分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'feat: Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 创建 Pull Request

详细规范请参考 [开发规范文档](./docs/06-开发规范.md)

---

## 📄 License

MIT License - 详见 [LICENSE](LICENSE) 文件

---

## 👥 团队

- **后端开发**：[@你的名字](https://github.com/your-username)
- **前端开发**：待补充

---

## 📮 联系我们

- **Issues**：[GitHub Issues](https://github.com/your-org/papergo/issues)
- **讨论**：[GitHub Discussions](https://github.com/your-org/papergo/discussions)

---

<div align="center">

**⭐ 如果觉得有帮助，请给个 Star！**

Made with ❤️ by PaperGo Team

</div>

