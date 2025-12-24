# Phase 1 API接口文档（LangServe）

**版本**：v1.0  
**日期**：2025-12-24  
**适用阶段**：Phase 1（快速验证）  
**后续**：Phase 2将切换到自定义API

---

## 1. 基础信息

### 1.1 服务地址

| 环境 | 地址 |
|------|------|
| 本地开发 | `http://localhost:8000` |
| 测试环境 | `http://test.papergo.com`（待部署） |

### 1.2 API文档地址

```
Swagger UI: http://localhost:8000/docs
ReDoc:      http://localhost:8000/redoc
OpenAPI:    http://localhost:8000/openapi.json
```

### 1.3 技术说明

- **框架**：LangServe（基于FastAPI）
- **接口规范**：LangServe标准格式
- **响应格式**：JSON / SSE（流式）
- **认证方式**：暂无（Phase 2添加）

---

## 2. LangServe 标准端点

### 2.1 端点总览

LangServe自动生成的标准端点：

```
POST   /chat/invoke       单次对话
POST   /chat/stream       流式对话（推荐）
POST   /chat/batch        批量对话
GET    /chat/input_schema 输入schema
GET    /chat/output_schema 输出schema
GET    /chat/config_schema 配置schema
```

**推荐使用**：`/chat/stream`（流式输出，用户体验好）

---

## 3. 核心接口详解

### 3.1 流式对话（推荐）

#### 基本信息

```
POST /chat/stream
Content-Type: application/json
```

#### 请求格式

```json
{
  "input": "用户消息内容",
  "config": {
    "configurable": {}
  }
}
```

**字段说明**：

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| input | string | ✅ | 用户输入的消息 |
| config | object | ❌ | 配置对象（可选） |

#### 响应格式（SSE流）

```
data: {"content": "你", "type": "AIMessageChunk"}

data: {"content": "好", "type": "AIMessageChunk"}

data: {"content": "！", "type": "AIMessageChunk"}

data: [DONE]
```

**响应说明**：
- Content-Type: `text/event-stream`
- 每行以 `data: ` 开头
- 最后一行是 `data: [DONE]`
- 每个chunk包含一小段文本

#### 示例代码

**JavaScript/TypeScript（原生fetch）**：

```typescript
async function streamChat(message: string) {
  const response = await fetch('http://localhost:8000/chat/stream', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      input: message,
      config: {}
    })
  });

  const reader = response.body!.getReader();
  const decoder = new TextDecoder();

  while (true) {
    const { value, done } = await reader.read();
    if (done) break;
    
    const chunk = decoder.decode(value);
    const lines = chunk.split('\n');
    
    for (const line of lines) {
      if (line.startsWith('data: ')) {
        const data = line.slice(6);
        if (data === '[DONE]') break;
        
        try {
          const parsed = JSON.parse(data);
          console.log(parsed.content); // 显示AI回复
        } catch (e) {
          // 忽略解析错误
        }
      }
    }
  }
}

// 使用
streamChat("你好，请介绍一下自己");
```

**React示例**：

```tsx
import { useState } from 'react';

function Chat() {
  const [messages, setMessages] = useState<string[]>([]);
  const [currentMessage, setCurrentMessage] = useState('');

  const sendMessage = async (userMessage: string) => {
    const response = await fetch('http://localhost:8000/chat/stream', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ input: userMessage, config: {} })
    });

    const reader = response.body!.getReader();
    const decoder = new TextDecoder();
    let aiMessage = '';

    while (true) {
      const { value, done } = await reader.read();
      if (done) break;

      const chunk = decoder.decode(value);
      const lines = chunk.split('\n');

      for (const line of lines) {
        if (line.startsWith('data: ')) {
          const data = line.slice(6);
          if (data === '[DONE]') break;

          try {
            const parsed = JSON.parse(data);
            aiMessage += parsed.content;
            setCurrentMessage(aiMessage); // 实时更新UI
          } catch (e) {}
        }
      }
    }

    setMessages([...messages, aiMessage]);
    setCurrentMessage('');
  };

  return (
    <div>
      <div>{currentMessage}</div>
      <input onKeyPress={(e) => {
        if (e.key === 'Enter') sendMessage(e.currentTarget.value);
      }} />
    </div>
  );
}
```

**LangChain RemoteRunnable（推荐）**：

```typescript
import { RemoteRunnable } from "@langchain/core/runnables/remote";

const chain = new RemoteRunnable({
  url: "http://localhost:8000/chat"
});

// 流式调用
const stream = await chain.stream("你好");
for await (const chunk of stream) {
  console.log(chunk.content);
  // 实时显示在UI
}
```

---

### 3.2 单次对话

#### 基本信息

```
POST /chat/invoke
Content-Type: application/json
```

#### 请求格式

```json
{
  "input": "用户消息内容",
  "config": {}
}
```

#### 响应格式（JSON）

```json
{
  "output": {
    "content": "AI的完整回复内容",
    "type": "ai",
    "additional_kwargs": {}
  }
}
```

#### 示例代码

```typescript
async function invokeChat(message: string) {
  const response = await fetch('http://localhost:8000/chat/invoke', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ input: message, config: {} })
  });

  const data = await response.json();
  return data.output.content; // AI的完整回复
}

// 使用
const reply = await invokeChat("你好");
console.log(reply);
```

**注意**：`/invoke`会等待完整回复才返回，用户体验不如`/stream`。

---

### 3.3 批量对话

#### 基本信息

```
POST /chat/batch
Content-Type: application/json
```

#### 请求格式

```json
{
  "inputs": [
    {"input": "消息1", "config": {}},
    {"input": "消息2", "config": {}},
    {"input": "消息3", "config": {}}
  ]
}
```

#### 响应格式

```json
{
  "outputs": [
    {"output": {"content": "回复1", "type": "ai"}},
    {"output": {"content": "回复2", "type": "ai"}},
    {"output": {"content": "回复3", "type": "ai"}}
  ]
}
```

**使用场景**：测试、批量翻译等（Phase 1暂不使用）

---

## 4. 错误处理

### 4.1 常见错误

| 状态码 | 错误 | 原因 | 解决 |
|--------|------|------|------|
| 400 | Bad Request | 请求格式错误 | 检查JSON格式 |
| 422 | Validation Error | 参数验证失败 | 检查必填字段 |
| 500 | Internal Server Error | 服务器错误 | 检查后端日志 |
| 503 | Service Unavailable | OpenAI API不可用 | 检查API Key |

### 4.2 错误响应格式

```json
{
  "detail": [
    {
      "loc": ["body", "input"],
      "msg": "field required",
      "type": "value_error.missing"
    }
  ]
}
```

### 4.3 错误处理示例

```typescript
try {
  const response = await fetch('http://localhost:8000/chat/stream', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ input: message, config: {} })
  });

  if (!response.ok) {
    const error = await response.json();
    console.error('API错误:', error.detail);
    alert('请求失败，请重试');
    return;
  }

  // 处理流式响应...
} catch (error) {
  console.error('网络错误:', error);
  alert('网络连接失败');
}
```

---

## 5. CORS配置

### 5.1 本地开发

后端已配置CORS，允许前端跨域：

```python
# 后端配置
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],  # 前端地址
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

### 5.2 Chrome扩展特殊处理

在`manifest.json`中添加：

```json
{
  "host_permissions": [
    "http://localhost:8000/*"
  ]
}
```

---

## 6. 测试工具

### 6.1 使用Swagger UI测试

1. 访问 `http://localhost:8000/docs`
2. 找到 `/chat/stream` 接口
3. 点击 "Try it out"
4. 输入请求体：
   ```json
   {
     "input": "你好",
     "config": {}
   }
   ```
5. 点击 "Execute"
6. 查看响应

### 6.2 使用curl测试

**单次对话**：
```bash
curl -X POST http://localhost:8000/chat/invoke \
  -H "Content-Type: application/json" \
  -d '{"input": "你好", "config": {}}'
```

**流式对话**：
```bash
curl -X POST http://localhost:8000/chat/stream \
  -H "Content-Type: application/json" \
  -d '{"input": "你好", "config": {}}' \
  --no-buffer
```

### 6.3 使用Postman测试

1. 新建POST请求：`http://localhost:8000/chat/stream`
2. Headers添加：`Content-Type: application/json`
3. Body选择raw，输入：
   ```json
   {
     "input": "你好",
     "config": {}
   }
   ```
4. 发送请求
5. 查看Stream响应

---

## 7. 前端集成最佳实践

### 7.1 封装API客户端

```typescript
// src/api/chat.ts
export class ChatAPI {
  private baseURL = 'http://localhost:8000';

  async streamChat(
    message: string,
    onChunk: (content: string) => void,
    onDone: () => void,
    onError: (error: Error) => void
  ) {
    try {
      const response = await fetch(`${this.baseURL}/chat/stream`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ input: message, config: {} })
      });

      if (!response.ok) {
        throw new Error(`HTTP ${response.status}`);
      }

      const reader = response.body!.getReader();
      const decoder = new TextDecoder();

      while (true) {
        const { value, done } = await reader.read();
        if (done) {
          onDone();
          break;
        }

        const chunk = decoder.decode(value);
        const lines = chunk.split('\n');

        for (const line of lines) {
          if (line.startsWith('data: ')) {
            const data = line.slice(6);
            if (data === '[DONE]') {
              onDone();
              break;
            }

            try {
              const parsed = JSON.parse(data);
              if (parsed.content) {
                onChunk(parsed.content);
              }
            } catch (e) {
              // 忽略解析错误
            }
          }
        }
      }
    } catch (error) {
      onError(error as Error);
    }
  }
}

// 使用
const chatAPI = new ChatAPI();
chatAPI.streamChat(
  "你好",
  (content) => console.log(content),      // 每个chunk
  () => console.log("完成"),               // 完成
  (error) => console.error(error)          // 错误
);
```

### 7.2 React Hook封装

```typescript
// src/hooks/useStreamChat.ts
import { useState, useCallback } from 'react';
import { ChatAPI } from '../api/chat';

export function useStreamChat() {
  const [message, setMessage] = useState('');
  const [isLoading, setIsLoading] = useState(false);
  const chatAPI = new ChatAPI();

  const sendMessage = useCallback(async (userMessage: string) => {
    setIsLoading(true);
    setMessage('');

    await chatAPI.streamChat(
      userMessage,
      (chunk) => setMessage(prev => prev + chunk),
      () => setIsLoading(false),
      (error) => {
        console.error(error);
        setIsLoading(false);
        alert('发送失败，请重试');
      }
    );
  }, []);

  return { message, isLoading, sendMessage };
}

// 在组件中使用
function Chat() {
  const { message, isLoading, sendMessage } = useStreamChat();
  
  return (
    <div>
      <div>{message}</div>
      {isLoading && <div>思考中...</div>}
      <input 
        onKeyPress={(e) => {
          if (e.key === 'Enter') {
            sendMessage(e.currentTarget.value);
            e.currentTarget.value = '';
          }
        }}
      />
    </div>
  );
}
```

---

## 8. Phase 1 限制说明

### 8.1 功能限制

❌ **暂不支持**：
- 文件上传（PDF、图片）
- 历史对话查询
- 用户认证
- 会话管理
- 论文RAG检索
- 工具调用
- 多模态

✅ **支持**：
- 基础文字对话
- 流式输出
- 简单Prompt

### 8.2 性能限制

- **并发**：建议 < 10个同时请求
- **超时**：30秒无响应自动断开
- **限流**：暂无（Phase 2添加）

### 8.3 Phase 2迁移提示

**Phase 2将改为自定义API**：

```
Phase 1:
POST /chat/stream
Body: {"input": "消息", "config": {}}

↓ 变更为

Phase 2:
POST /api/v1/chat/stream
Body: {
  "message": "消息",
  "mode": "normal",
  "conversation_id": "xxx"
}
```

届时需要修改前端调用代码，但接口功能更强大。

---

## 9. 常见问题（FAQ）

### Q1: 流式输出显示乱码？
**A**: 确保使用UTF-8解码：
```typescript
const decoder = new TextDecoder('utf-8');
```

### Q2: 跨域错误？
**A**: 检查后端CORS配置，确保允许前端域名。

### Q3: 连接超时？
**A**: 检查后端服务是否启动，OpenAI API Key是否有效。

### Q4: 如何调试？
**A**: 
1. 打开浏览器开发者工具
2. 查看Network标签
3. 找到/chat/stream请求
4. 查看Headers和Response

### Q5: 前端如何知道后端就绪？
**A**: 可以添加健康检查：
```typescript
async function checkBackend() {
  try {
    const response = await fetch('http://localhost:8000/docs');
    return response.ok;
  } catch {
    return false;
  }
}
```

---

## 10. 联系与支持

### 遇到问题？

1. **查看后端日志**：
   ```bash
   docker logs langchain-backend
   ```

2. **查看API文档**：
   `http://localhost:8000/docs`

3. **联系后端开发**：
   - 钉钉群
   - 微信群
   - 直接沟通

### 报告Bug

**格式**：
```
问题描述：流式输出中断
复现步骤：1. 发送长消息  2. ...
期望结果：完整显示
实际结果：显示一半就停止
截图：[附上]
环境：Chrome 110, Windows 11
```

---

## 附录：快速参考卡片

```
┌─────────────────────────────────────────┐
│ Phase 1 快速参考                         │
├─────────────────────────────────────────┤
│ 基础地址: http://localhost:8000         │
│ 文档地址: /docs                          │
│                                          │
│ 核心接口:                                │
│ POST /chat/stream   流式对话 ⭐          │
│ POST /chat/invoke   单次对话             │
│                                          │
│ 请求格式:                                │
│ {"input": "消息", "config": {}}          │
│                                          │
│ 响应格式: SSE流                          │
│ data: {"content": "文本"}                │
│ data: [DONE]                             │
└─────────────────────────────────────────┘
```

---

**下一步**：开始前端开发，集成此API接口。

**Phase 2准备**：等待《06-完整API接口.md》发布。

---

