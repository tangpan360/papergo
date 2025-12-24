# PaperGo MVP实施计划

**版本**：v1.0  
**日期**：2025-12-24  
**状态**：执行中

---

## 1. 总体策略

### 为什么分两阶段？

```
问题：团队对LangChain不熟悉，直接开发完整系统风险高

解决方案：渐进式开发
├── Phase 1: 用LangServe快速验证（1-2周）
│   └── 跑通基本对话，熟悉技术栈
└── Phase 2: 自定义完整系统（6周）
    └── 实现全部6大模块功能
```

### 核心原则

- ✅ **先跑通，再完善**
- ✅ **降低学习曲线**
- ✅ **快速获得反馈**
- ✅ **避免过度设计**

---

## 2. Phase 1: LangServe快速验证

### 2.1 目标

**技术目标**：
- 熟悉 LangChain 基础概念
- 掌握 LangServe 使用方法
- 理解流式输出机制
- 验证前后端通信

**业务目标**：
- 实现基础对话功能
- 前端侧边栏能发消息
- 看到流式回复效果
- 验证用户体验

### 2.2 技术方案

**后端**：
```python
# 使用 LangServe 标准方案
from langserve import add_routes
from langchain_openai import ChatOpenAI

app = FastAPI(title="PaperGo Phase 1")
model = ChatOpenAI(model="gpt-4o-mini")

# 自动获得标准端点
add_routes(app, model, path="/chat")

# 端点：
# POST /chat/invoke   - 单次对话
# POST /chat/stream   - 流式对话
# GET  /docs          - API文档
```

**前端**：
```typescript
// 调用 LangServe 标准接口
import { RemoteRunnable } from "@langchain/core/runnables/remote";

const chain = new RemoteRunnable({
  url: "http://localhost:8000/chat"
});

const stream = await chain.stream("用户消息");
for await (const chunk of stream) {
  displayMessage(chunk);
}
```

### 2.3 功能范围

**✅ Phase 1 包含**：
- 基础文字对话
- 流式输出
- 简单的系统提示词
- 基础错误处理

**❌ Phase 1 不包含**：
- PDF 上传和解析（LangServe不支持文件上传）
- 论文 RAG 检索（需要自定义检索逻辑）
- 工具系统（需要 CRUD 接口）
- 标签管理（需要数据库）
- 多模态支持（需要自定义处理）
- 用户认证（简化处理）
- 会话持久化（暂不保存历史）

### 2.4 时间安排（2周）

#### Week 1: 后端搭建

| 时间 | 任务 | 负责人 | 输出 |
|------|------|--------|------|
| Day 1-2 | 学习LangServe | 后端 | 跑通官方示例 |
| Day 3 | 搭建项目结构 | 后端 | 基础框架 |
| Day 4 | 集成OpenAI API | 后端 | 能调用LLM |
| Day 5 | Docker化部署 | 后端 | 本地环境就绪 |

#### Week 2: 前后端联调

| 时间 | 任务 | 负责人 | 输出 |
|------|------|--------|------|
| Day 1-2 | 前端侧边栏UI | 前端 | 基础界面 |
| Day 3 | API对接 | 前后端 | 能发消息 |
| Day 4 | 流式输出调试 | 前后端 | 实时显示 |
| Day 5 | 测试与优化 | 全员 | Phase 1 完成 |

### 2.5 验收标准

**技术验收**：
- [ ] 后端服务能启动
- [ ] /docs 能访问，看到API文档
- [ ] /chat/stream 返回流式响应
- [ ] 前端能调用接口
- [ ] 流式消息实时显示

**业务验收**：
- [ ] 用户能在侧边栏输入消息
- [ ] 能看到AI逐字回复
- [ ] 响应速度 < 3秒（首字）
- [ ] 无明显bug

### 2.6 风险与应对

| 风险 | 概率 | 影响 | 应对措施 |
|------|------|------|---------|
| LangServe学习困难 | 中 | 高 | 提前看文档，准备备选方案 |
| OpenAI API不稳定 | 低 | 中 | 准备多个API Key |
| 流式输出前端处理复杂 | 中 | 中 | 参考官方示例，寻求帮助 |
| 跨域问题 | 高 | 低 | 配置CORS |

---

## 3. Phase 2: 完整功能开发

### 3.1 启动时机

**Phase 1 完成后评估**（预计Week 3初）：
- 回顾Phase 1经验教训
- 评估技术可行性
- 设计完整API接口
- 制定详细开发计划

### 3.2 技术转型

**从 LangServe 到自定义 API**：

```
Phase 1:
POST /chat/stream  (LangServe标准)
请求: {"input": "消息", "config": {}}

↓ 转变为

Phase 2:
POST /api/v1/chat/stream  (自定义)
请求: {
  "message": "消息",
  "mode": "normal|webpage|paper",
  "selected_paper_ids": [],
  "references": [],
  "images": []
}
```

**为什么要转**：
- LangServe只能满足30%需求
- 需要实现PDF上传、标签管理等复杂功能
- 需要更灵活的接口设计
- Phase 1已熟悉LangChain，可以自定义

### 3.3 模块开发顺序

```
Week 3: 准备阶段
  - 设计完整API接口文档
  - 设计数据库表结构
  - 前后端接口评审会议
  - 搭建新的项目结构

Week 4: 核心对话（迁移Phase 1）
  - 自定义对话API
  - 前端迁移到新接口
  - 添加会话管理
  - 用户认证（简单JWT）

Week 5: PDF与RAG
  - PDF上传接口
  - minerU解析集成
  - 向量化pipeline
  - RAG检索实现
  - 论文问答模式

Week 6: 网页与工具
  - 网页内容提取
  - 网页问答模式
  - 工具系统（总结/翻译）
  - 自定义工具管理

Week 7: 多模态与优化
  - 图片上传支持
  - GPT-4 Vision集成
  - 标签系统
  - 性能优化

Week 8: 测试与发布
  - 完整功能测试
  - Bug修复
  - 文档完善
  - 准备发布
```

### 3.4 前端迁移策略

**渐进式迁移**（避免全部推倒重来）：

```
Week 4: 对话模块迁移
  - 修改API调用地址
  - 适配新的请求格式
  - 保留UI不变

Week 5-7: 新功能开发
  - 添加论文管理界面
  - 添加工具管理界面
  - 添加设置页面

Week 8: 整体优化
  - 交互优化
  - 样式统一
  - 性能优化
```

---

## 4. 里程碑（Milestone）

### M1: Phase 1 完成（Week 2结束）
**标志**：
- ✅ 基础对话跑通
- ✅ 前端能看到流式回复
- ✅ 团队熟悉LangChain基础

**庆祝方式**：团队聚餐 🎉

---

### M2: Phase 2 启动（Week 3）
**标志**：
- ✅ 完整API接口文档定稿
- ✅ 数据库设计完成
- ✅ 新项目结构搭建完成

**交付物**：
- 06-完整API接口.md
- 07-数据库设计.md

---

### M3: 核心功能就绪（Week 5结束）
**标志**：
- ✅ 对话、PDF、RAG全部实现
- ✅ 能上传论文并问答
- ✅ 引用来源显示

---

### M4: MVP完整版发布（Week 8结束）
**标志**：
- ✅ 全部6大模块实现
- ✅ 前后端测试通过
- ✅ 可对外发布

**交付物**：
- Chrome扩展安装包
- 部署到测试环境
- 用户使用手册

---

## 5. 团队协作

### 5.1 Phase 1 分工

**后端（你）**：
- LangServe环境搭建
- OpenAI API集成
- Docker部署
- 提供/docs文档

**前端**：
- 侧边栏基础UI
- 调用LangServe接口
- 流式消息显示
- 基础交互

### 5.2 沟通机制

**Phase 1（频繁沟通）**：
```
每日同步（5分钟）
- 进度更新
- 问题讨论

遇到问题立即沟通
- 不要自己卡太久
- 及时寻求帮助
```

**Phase 2（规范化）**：
```
每日站会（15分钟）
- 昨天/今天/阻碍

每周Review（1小时）
- 演示功能
- 联调测试
- 计划下周
```

---

## 6. 技术学习计划

### 6.1 Phase 1 学习目标

**后端需要掌握**：
- [ ] LangChain基础概念（Chain、Runnable）
- [ ] LangServe使用方法
- [ ] 流式输出原理
- [ ] FastAPI基础
- [ ] Docker基础

**前端需要掌握**：
- [ ] RemoteRunnable客户端
- [ ] SSE流式处理
- [ ] Chrome Extension侧边栏开发

### 6.2 学习资源

**官方文档**：
- LangChain: https://python.langchain.com/
- LangServe: https://python.langchain.com/docs/langserve
- FastAPI: https://fastapi.tiangolo.com/

**示例代码**：
- LangServe Templates: https://github.com/langchain-ai/langserve

**视频教程**：
- LangChain官方YouTube频道

---

## 7. 成功指标

### Phase 1 成功标准

**定量指标**：
- [ ] 对话响应时间 < 3秒
- [ ] 流式首字延迟 < 1秒
- [ ] 服务稳定运行 > 24小时无崩溃

**定性指标**：
- [ ] 团队对LangChain有基本理解
- [ ] 前后端协作流畅
- [ ] 对Phase 2有信心

### Phase 2 成功标准

**参考 PRD 第5节成功指标**：
- 注册用户数 ≥ 300
- 日活跃用户 ≥ 50
- 平均每人上传PDF ≥ 3
- 7日留存率 ≥ 40%

---

## 8. 风险管理

### 高风险项

| 风险 | 应对 |
|------|------|
| **技术不熟悉导致延期** | Phase 1预留1周buffer |
| **API接口设计不合理** | Phase 2前充分评审 |
| **前后端进度不一致** | 每日同步，及时调整 |

### 应急预案

**如果Phase 1严重超期**（> 3周）：
- 重新评估是否继续用LangServe
- 考虑简化Phase 2范围
- 寻求外部技术支持

---

## 9. 后续演进

### MVP发布后（3-6个月）

**优化方向**：
- 性能优化（Chroma → Qdrant）
- 认证系统（独立Auth Service）
- 监控完善（LangSmith集成）
- 用户反馈收集与迭代

**扩展功能**：
- 多论文知识图谱
- 批量导出问答记录
- 沉浸式翻译联动
- 原生PDF高亮笔记

---

## 10. 文档维护

**当前文档**：
- ✅ 01-PRD.md
- ✅ 02-技术选型.md
- ✅ 03-架构设计.md
- ✅ 04-MVP实施计划.md（本文档）
- ✅ 05-Phase1-API.md

**Phase 2 需补充**：
- ⏸️ 06-完整API接口.md
- ⏸️ 07-数据库设计.md
- ⏸️ 08-部署运维.md

---

## 附录：快速参考

### Phase 1 技术栈
```
后端：Python 3.11 + FastAPI + LangServe + LangChain
前端：React + TypeScript + Chrome Extension API
部署：Docker Compose
```

### Phase 2 技术栈
```
后端：+ PostgreSQL + Chroma + Celery + Redis
前端：+ Ant Design / shadcn/ui
部署：+ Nginx + 云服务器
```

### 关键命令
```bash
# 后端启动
cd backend/langchain-service
docker-compose up -d
# 访问 http://localhost:8000/docs

# 前端启动
cd frontend/chrome-extension
npm run dev
# 加载扩展到Chrome
```

---

**下一步**：阅读《05-Phase1-API.md》，了解具体接口调用方式。

---

