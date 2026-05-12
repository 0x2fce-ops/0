# AI Companion - AI 陪伴

> 一个 AI 虚拟陪伴产品，让用户创建自定义性格的 AI 角色，获得有温度的倾诉体验。

## 📋 产品概述

### 核心价值
- 通过自定义 AI 角色性格，让用户获得真实、有温度的倾诉体验
- 解决大学生压力大、焦虑、缺乏倾诉对象的问题

### 目标用户
- 大学生
- 孤独人群
- 需要情感支持的用户

---

## ✨ 核心功能

### 1. 角色创建
用户可以自定义创建 AI 陪伴角色，设置：
- **基础信息**：名字、头像、性别、年龄
- **性格特征**：MBTI 16型人格、性格特点、情感特征
- **背景经历**：教育背景、职业、兴趣爱好、人生经历
- **说话风格**：语气、词汇偏好、口头禅
- **关系设定**：朋友、心理咨询师、知心姐姐等

### 2. 社交媒体分析
- 输入社交媒体内容（帖子、评论等）
- AI 自动分析并生成角色性格
- 可基于分析结果快速创建角色

### 3. 历史人物对话
- 预设历史人物角色库（哲学家、文学家等）
- 与苏格拉底、李白等历史人物对话
- 提供沉浸式体验

### 4. 实时聊天
- WebSocket 实时通信
- 流式输出（打字机效果）
- 对话历史记录

---

## 🛠️ 技术架构

### 技术栈

| 层级 | 技术 |
|------|------|
| **前端框架** | React 18 + TypeScript + Vite |
| **UI 组件** | Ant Design 5.x |
| **状态管理** | Zustand |
| **路由** | React Router v6 |
| **后端框架** | Express.js + TypeScript |
| **数据库** | MongoDB / PostgreSQL / SQLite（可切换） |
| **ORM** | Prisma |
| **AI 服务** | DeepSeek / OpenAI / Gemini（可切换） |
| **实时通信** | Socket.io |
| **缓存** | Redis |
| **容器化** | Docker Compose |

### 项目结构

```
AItogether/
├── frontend/                    # 前端项目
│   ├── public/                 # 静态资源
│   ├── src/
│   │   ├── assets/             # 图片、字体、全局样式
│   │   ├── components/         # 公共组件
│   │   │   └── Layout.tsx     # 页面布局组件
│   │   ├── pages/             # 页面组件
│   │   │   ├── Home.tsx       # 首页
│   │   │   ├── Auth/          # 登录/注册
│   │   │   ├── CharacterCreate.tsx  # 角色创建
│   │   │   ├── CharacterDetail.tsx  # 角色详情
│   │   │   ├── CharacterEdit.tsx    # 角色编辑
│   │   │   ├── HistoryFigures.tsx   # 历史人物库
│   │   │   ├── SocialAnalyzer.tsx   # 社交分析
│   │   │   ├── Chat.tsx            # 聊天页面
│   │   │   └── UserProfile.tsx     # 用户中心
│   │   ├── services/          # API 服务层
│   │   │   └── api/          # REST API 调用
│   │   │       ├── client.ts     # Axios 配置
│   │   │       ├── auth.ts       # 认证 API
│   │   │       ├── character.ts  # 角色 API
│   │   │       ├── chat.ts       # 聊天 API
│   │   │       └── analyzer.ts   # 分析 API
│   │   ├── stores/           # Zustand 状态管理
│   │   │   ├── authStore.ts      # 认证状态
│   │   │   ├── chatStore.ts      # 聊天状态
│   │   │   └── characterStore.ts # 角色状态
│   │   ├── types/            # TypeScript 类型定义
│   │   ├── constants/        # 常量定义
│   │   │   ├── mbti.ts          # MBTI 类型
│   │   │   └── personality.ts    # 人格常量
│   │   ├── utils/           # 工具函数
│   │   │   ├── storage.ts   # 本地存储
│   │   │   └── format.ts   # 格式化函数
│   │   ├── App.tsx          # 根组件
│   │   └── main.tsx         # 入口文件
│   ├── package.json
│   └── vite.config.ts
│
├── backend/                    # 后端项目
│   ├── prisma/
│   │   └── schema.prisma    # 数据库模型
│   ├── src/
│   │   ├── config/          # 配置文件
│   │   │   ├── index.ts     # 主配置
│   │   │   └── database.ts  # 数据库连接
│   │   ├── controllers/     # 控制器
│   │   │   ├── authController.ts
│   │   │   ├── characterController.ts
│   │   │   ├── chatController.ts
│   │   │   └── analyzerController.ts
│   │   ├── services/        # 业务逻辑
│   │   │   ├── aiService.ts       # AI 服务（多服务商）
│   │   │   ├── authService.ts     # 认证服务
│   │   │   ├── characterService.ts # 角色服务
│   │   │   ├── chatService.ts     # 聊天服务
│   │   │   ├── cacheService.ts    # Redis 缓存
│   │   │   └── analyzerService.ts # 分析服务
│   │   ├── routes/         # 路由定义
│   │   ├── middleware/     # 中间件
│   │   │   ├── auth.ts         # JWT 认证
│   │   │   └── errorHandler.ts  # 错误处理
│   │   ├── prompts/        # AI Prompt 模板
│   │   │   └── systemPrompts.ts
│   │   ├── socket/         # WebSocket 处理
│   │   │   └── index.ts
│   │   ├── utils/         # 工具函数
│   │   │   └── jwt.ts
│   │   └── app.ts         # Express 应用入口
│   ├── Dockerfile
│   └── package.json
│
├── docker-compose.yml        # Docker 编排配置
└── README.md
```

---

## 🚀 快速开始

### 环境要求
- Node.js 18+
- MongoDB / PostgreSQL / SQLite
- Docker（可选）

### 安装依赖

```bash
# 克隆项目
git clone <repository-url>
cd AItogether

# 安装前端依赖
cd frontend
npm install

# 安装后端依赖
cd ../backend
npm install
```

### 配置环境变量

创建 `backend/.env` 文件：

```env
# 服务配置
PORT=3000
JWT_SECRET=your-super-secret-key
JWT_EXPIRES_IN=7d

# 数据库配置（可选：mongodb, postgresql, sqlite）
DATABASE_PROVIDER=sqlite
DATABASE_URL=file:./dev.db

# AI 服务配置（可选：deepseek, openai, gemini）
AI_PROVIDER=deepseek
DEEPSEEK_API_KEY=your-deepseek-api-key
OPENAI_API_KEY=your-openai-api-key
GEMINI_API_KEY=your-gemini-api-key

# Redis 配置
REDIS_HOST=localhost
REDIS_PORT=6379
```

### 运行数据库迁移

```bash
cd backend
npx prisma generate
npx prisma migrate dev
```

### 启动开发服务器

```bash
# 终端1 - 启动后端
cd backend
npm run dev

# 终端2 - 启动前端
cd frontend
npm run dev
```

访问 http://localhost:5173 开始使用。

### Docker 部署

```bash
# 启动所有服务
docker-compose up -d
```

---

## 📡 API 文档

### 认证接口

| 端点 | 方法 | 描述 |
|------|------|------|
| `/api/auth/register` | POST | 用户注册 |
| `/api/auth/login` | POST | 用户登录 |
| `/api/auth/profile` | GET | 获取用户信息 |

### 角色管理

| 端点 | 方法 | 描述 |
|------|------|------|
| `/api/characters` | GET | 获取角色列表 |
| `/api/characters` | POST | 创建角色 |
| `/api/characters/:id` | GET | 获取角色详情 |
| `/api/characters/:id` | PUT | 更新角色 |
| `/api/characters/:id` | DELETE | 删除角色 |
| `/api/characters/historical` | GET | 获取历史人物 |

### 对话

| 端点 | 方法 | 描述 |
|------|------|------|
| `/api/chat` | GET | 获取对话列表 |
| `/api/chat` | POST | 创建对话 |
| `/api/chat/:id` | GET | 获取对话详情 |
| `/api/chat/:id/messages` | POST | 发送消息 |
| `/api/chat/:id` | DELETE | 删除对话 |

### 社交分析

| 端点 | 方法 | 描述 |
|------|------|------|
| `/api/analyzer/analyze` | POST | 分析社交媒体内容 |

---

## 🎨 命名规范

### 前端

| 类型 | 规范 | 示例 |
|------|------|------|
| 组件 | PascalCase | `CharacterCard.tsx` |
| Hooks | camelCase，use 前缀 | `useAuth.ts` |
| 状态管理 | PascalCase，Store 后缀 | `authStore.ts` |
| 工具函数 | 小写 | `storage.ts` |
| 类型定义 | 小写，.d.ts 后缀 | `character.d.ts` |

### 后端

| 类型 | 规范 | 示例 |
|------|------|------|
| 服务 | PascalCase，Service 后缀 | `CharacterService.ts` |
| 控制器 | PascalCase，Controller 后缀 | `AuthController.ts` |
| 路由 | 小写 | `character.ts` |
| 中间件 | 小写 | `auth.ts` |
| 配置文件 | 小写 | `database.ts` |

---

## 🔧 功能切换配置

### 数据库切换

```env
DATABASE_PROVIDER=mongodb    # mongodb / postgresql / sqlite
DATABASE_URL=mongodb://localhost:27017/aitogether
```

### AI 服务商切换

```env
AI_PROVIDER=deepseek    # deepseek / openai / gemini
```

只需修改 `.env` 文件，无需改动代码即可切换。

---

## 📦 项目亮点

1. **多 AI 服务商支持** - DeepSeek / OpenAI / Gemini 一键切换
2. **多数据库支持** - MongoDB / PostgreSQL / SQLite 灵活选择
3. **Redis 缓存** - 提升性能，减少 API 调用
4. **Docker 部署** - 一键部署到生产环境
5. **WebSocket 实时通信** - 流式输出，打字机效果
6. **完整的认证系统** - JWT 认证，安全可靠

---

## 📄 许可证

MIT License
