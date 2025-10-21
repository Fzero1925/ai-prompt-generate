AI 提示词生成工具站 - 项目说明文档
📋 项目概述
AI Prompt Generator 是一个专业的 AI 绘画提示词生成工具，帮助用户将简单的想法转化为详细、生动、富有创意的 AI 绘画提示词。

项目状态: ✅ 已完成 MVP 版本


项目类型: SaaS 工具型应用

🚀 功能特性
核心功能
🤖 智能提示词生成: 基于用户输入生成专业的 AI 绘画提示词

👤 用户认证系统: 完整的注册、登录、用户管理功能

📝 历史记录: 登录用户可查看所有生成历史

📋 一键复制: 快速复制生成的提示词到剪贴板

🎨 响应式设计: 完美适配桌面和移动设备

技术特性
⚡ 快速部署: 基于 Vercel 的自动 CI/CD 流水线

🔒 安全认证: 完整的路由保护和权限控制

💾 数据持久化: 用户数据安全存储和检索

🎭 模拟数据: 无 API 密钥时的降级处理

🏗️ 技术架构
前端技术栈
```
// 核心框架
- Next.js 15.5.6 (App Router)
- TypeScript
- React 18
- Tailwind CSS

// UI 组件
- 原生 HTML 组件
- Tailwind CSS 样式系统
- 响应式设计模式
```

后端技术栈
```
// 服务端架构
- Next.js API Routes
- Server Components & Client Components
- 环境变量管理

// 第三方服务集成
- Clerk (用户认证)
- Supabase (数据库)
- OpenAI API (AI 功能)
```
数据库设计
sql
```
-- 提示词历史表
CREATE TABLE prompt_history (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id TEXT NOT NULL,
  user_input TEXT NOT NULL,
  generated_prompt TEXT NOT NULL,
  is_mock BOOLEAN DEFAULT false,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT TIMEZONE('utc'::text, NOW()) NOT NULL
);
```

部署架构
yaml
```
# 部署平台
平台: Vercel
构建: 自动 CI/CD
环境: 生产环境 + 预览环境

# 环境变量
必需变量:
- NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY
- CLERK_SECRET_KEY  
- NEXT_PUBLIC_SUPABASE_URL
- NEXT_PUBLIC_SUPABASE_ANON_KEY
- SUPABASE_SERVICE_ROLE_KEY
- OPENAI_API_KEY (可选)
```


📁 项目结构
```
src/
├── app/
│   ├── api/
│   │   ├── generate/
│   │   │   └── route.ts          # 提示词生成 API
│   │   └── history/
│   │       └── route.ts          # 历史记录 API
│   ├── history/
│   │   └── page.tsx              # 历史记录页面
│   ├── sign-in/
│   │   └── [[...sign-in]]/
│   │       └── page.tsx          # 登录页面
│   ├── user-profile/
│   │   └── [[...user-profile]]/
│   │       └── page.tsx          # 用户资料页面
│   ├── layout.tsx                # 根布局
│   ├── page.tsx                  # 首页
│   └── globals.css               # 全局样式
├── lib/
│   └── supabaseClient.ts         # Supabase 客户端配置
└── middleware.ts                 # 路由中间件 (已移除)
```


🔧 核心代码架构
1. 页面架构模式
```
// 混合渲染模式
- 首页: 客户端组件 (使用状态和交互)
- API 路由: 服务端组件 (安全处理敏感操作)
- 认证页面: 预构建组件 (Clerk 提供)
```

2. 数据流架构
typescript
// 前端 → API 路由 → 外部服务
用户输入 → 前端验证 → API 路由 → 
  ↓ (条件分支)
OpenAI API (真实) 或 模拟数据 → 
  ↓
数据库保存 → 返回结果 → 前端展示
3. 错误处理策略
typescript
// 多层错误处理
1. 前端验证: 输入检查、加载状态
2. API 错误: HTTP 状态码、友好错误信息
3. 降级策略: API 失败时使用模拟数据
4. 用户反馈: 加载状态、错误提示、成功确认
🎯 使用说明
快速开始
访问网站: 打开 https://my-10-websites.vercel.app/

立即使用: 无需登录即可生成提示词

注册账号: 点击登录按钮创建账户，保存生成历史

查看历史: 登录后访问 /history 查看所有记录

功能操作指南
生成提示词
markdown
1. 在输入框中描述你的想法
   示例: "一只在太空站喝咖啡的猫"
   
2. 点击"生成专业提示词"按钮
   
3. 等待 AI 处理（约 1-2 秒）
   
4. 查看生成的详细提示词
   
5. 点击"复制"按钮使用提示词
用户管理
markdown
登录功能:
- 点击右上角"登录/注册"按钮
- 选择邮箱或第三方账号注册
- 完成验证流程
- 登录后显示用户名和用户按钮

历史记录:
- 登录后点击"历史记录"链接
- 查看所有过往生成记录
- 支持一键复制历史提示词
- 按时间倒序排列
技术使用说明
环境配置
bash
# 1. 克隆项目
git clone <repository-url>
cd my-10-websites/project-01-ai-prompt

# 2. 安装依赖
npm install

# 3. 配置环境变量
cp .env.example .env.local
# 编辑 .env.local 文件，添加必要的 API 密钥

# 4. 运行开发服务器
npm run dev

# 5. 构建生产版本
npm run build
API 使用
typescript
// 生成提示词 API
POST /api/generate
Body: { "prompt": "输入内容", "userId": "用户ID" }
Response: { "result": "生成的提示词", "mock": boolean, "saved": boolean }

// 获取历史记录 API  
GET /api/history
Headers: { Authorization: "Bearer <token>" }
Response: { "history": Array<PromptHistory> }
🔄 开发工作流
开发流程
graph LR
A[功能规划] --> B[本地开发]
B --> C[测试验证]
C --> D[提交代码]
D --> E[自动部署]
E --> F[生产测试]

版本控制策略
bash
# 功能开发
git checkout -b feat/new-feature
git add .
git commit -m "feat: 描述新功能"
git push origin feat/new-feature

# 问题修复  
git checkout -b fix/issue-description
git add .
git commit -m "fix: 描述修复内容"
git push origin fix/issue-description
📈 项目状态与规划
当前完成度
✅ MVP 核心功能 (100%)

✅ 用户认证系统 (100%)

✅ 数据持久化 (100%)

✅ 生产部署 (100%)

🔄 支付集成 (0%)

🔄 高级功能 (0%)

技术债务
markdown
- [ ] 添加完整的单元测试
- [ ] 实现 PWA 离线功能
- [ ] 添加性能监控
- [ ] 实现多语言支持
🎉 项目成果
技术成就
全栈开发能力: 从前端到后端完整流程实践

现代技术栈: Next.js 15, TypeScript, Tailwind CSS

第三方服务集成: Clerk, Supabase, OpenAI API

生产级部署: Vercel 自动化部署流程

产品思维
用户中心设计: 从用户角度规划功能和体验

渐进式开发: MVP 先行，逐步迭代

技术决策能力: 基于实际需求选择技术方案
