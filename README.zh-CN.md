[English](README.md) | 简体中文

# Northridge University Zero Trust Portal

一个基于 React、Express 和 MongoDB 的全栈大学门户演示项目，按学生、教师、管理员三种角色做访问控制。

## 功能概览

### 登录与访问控制
- 密码登录：先选角色（student / faculty / admin），再填账号、密码和验证码。
  - 学生和教师用学校邮箱登录，管理员用用户名登录。
  - 仅为演示：验证码只要求非空，并不做真正校验。
- 模拟 SSO 登录：输入学校邮箱即可登录，并校验该身份是否与所选角色一致。
- 基于 JWT 的会话，前端把 token 存在 `sessionStorage` 中。
- 前后端双重角色校验：React 侧有路由守卫，Express 侧每组路由都挂了角色中间件。
- 跨角色访问会返回 `403`，并记入审计日志。
- `/api/auth` 做了限流（每个客户端每 15 分钟最多 100 次请求）。

### 学生端
- 仪表盘概览
- 课程与每周课表
- 文档列表，可申请安全访问链接（启用 AWS 时返回 S3 预签名 URL）
- 安全通知（列表与详情）
- 个人资料
- 邮件收件箱与写信

### 教师端
- 仪表盘概览
- 授课课程与学生学习情况汇总
- 课程文件，可申请安全访问链接（启用 AWS 时返回 S3 预签名 URL）
- 通知（列表与详情）
- 个人资料
- 邮件收件箱与写信

### 管理员端
- 安全仪表盘
- 用户列表
- 安全告警（列表与详情）
- 审计日志（登录、放行请求、拒绝请求、发送邮件）
- 合规状态
- 个人资料
- 邮件收件箱与写信

### 开发辅助
- Mock 模式：前端可以不连后端，直接使用内置的模拟数据运行。
- Seed 脚本：一键把数据库重置为固定的演示数据。
- API 冒烟测试脚本：检查各角色登录、各角色接口以及越权拒绝是否正常。

## 技术栈

| 层 | 技术 |
|----|------|
| 前端 | React 19、Vite、React Router、lucide-react |
| 后端 | Node.js、Express 5、helmet、cors、morgan、express-rate-limit |
| 数据库 | MongoDB + Mongoose |
| 鉴权 | JWT（`jsonwebtoken`），密码用 bcrypt 哈希（`bcryptjs`） |
| 云服务（可选） | 通过 AWS SDK v3 接入 AWS S3（预签名下载链接）和 AWS SES（发送邮件） |

## 架构说明

```mermaid
flowchart LR
    Browser["浏览器"] --> SPA["React SPA<br/>(Vite, 端口 5173)"]
    SPA -- "REST + JWT<br/>VITE_API_BASE_URL" --> API["Express API<br/>(端口 3000, /api)"]
    SPA -. "VITE_USE_MOCKS=true" .-> Mock["本地 Mock 数据"]
    API -- "Mongoose" --> DB[("MongoDB")]
    API -. "可选：预签名 URL" .-> S3["AWS S3"]
    API -. "可选：发送邮件" .-> SES["AWS SES"]
```

- 只有当 `AWS_ENABLE_REAL_SERVICES=true` 时才会真正调用 S3 和 SES，否则后端返回模拟结果。
- 所有受保护的请求都会依次经过 `authenticate` → `requireRole` → `auditAllowedAccess` 三个中间件。

## 目录结构

```
.
├── README.md
├── README.zh-CN.md
└── Northridge University Demo/
    ├── Northridge University Frontend/      # React + Vite 前端
    │   ├── index.html                       # Vite 的 HTML 入口
    │   ├── .env.example                     # 前端环境变量模板
    │   └── src/
    │       ├── main.jsx                     # 应用入口（挂载 Router 和 AuthProvider）
    │       ├── routes/AppRoutes.jsx         # 所有页面路由及角色守卫
    │       ├── auth/                        # AuthContext 和 ProtectedRoute
    │       ├── services/authService.js      # 密码登录 / SSO 登录（走 API 或 Mock）
    │       ├── api/                         # HTTP 客户端和各角色的 API 模块
    │       ├── data/                        # Mock 模式使用的模拟数据
    │       ├── pages/                       # 首页、登录页、学生/教师/管理员页面、邮件页面
    │       ├── components/ layouts/         # 通用组件与门户布局
    │       └── aws/                         # 预留的 AWS 适配器（Cognito、S3、监控）
    └── Northridge University Backend/       # Express + MongoDB 后端
        ├── .env.example                     # 后端环境变量模板
        └── src/
            ├── server.js                    # 入口：连接数据库并启动服务
            ├── app.js                       # Express 应用、中间件、路由挂载
            ├── config/                      # 读取环境变量、连接 MongoDB
            ├── routes/                      # auth / student / faculty / admin 路由
            ├── controllers/                 # 请求处理逻辑
            ├── middleware/                  # JWT 鉴权、角色校验、审计、错误处理
            ├── models/                      # Mongoose 数据模型
            ├── services/                    # 登录、审计日志、AWS S3 / SES 封装
            ├── seed/seedData.js             # 演示数据
            └── scripts/                     # seedDatabase.js、verifyApi.js
```

## 本地运行

### 环境要求

| 工具 | 版本 |
|------|------|
| Node.js | 20.19+ 或 22.12+（Vite 8 和 Mongoose 9 的要求） |
| npm | 随 Node.js 一起安装 |
| MongoDB | 6.0+，本地安装或使用 MongoDB Atlas 均可 |

### 1. 克隆仓库

```bash
git clone https://github.com/optimus889/Northridge-University-Information-Systems.git
```

```bash
cd Northridge-University-Information-Systems
```

### 2. 启动 MongoDB

默认连接串是 `mongodb://127.0.0.1:27017/northridge_zero_trust`。本地启动方式举例：

```bash
# macOS (Homebrew)
brew services start mongodb-community
```

```bash
# Linux (systemd)
sudo systemctl start mongod
```

如果用 MongoDB Atlas，在后端的 `.env` 里改 `MONGODB_URI` 即可。

### 3. 后端

```bash
cd "Northridge University Demo/Northridge University Backend"
```

```bash
npm install
```

```bash
cp .env.example .env
```

导入演示数据（首次运行时执行，之后想重置数据也可以再跑）。注意：这一步会**清空**当前数据库里的已有数据。

```bash
npm run seed
```

以热重载模式启动 API：

```bash
npm run dev
```

看到下面的输出就说明启动成功：

```
MongoDB connected: mongodb://127.0.0.1:27017/northridge_zero_trust
Northridge backend running on http://localhost:3000
```

可选：后端运行期间，另开一个终端跑 API 冒烟测试：

```bash
npm run verify
```

### 4. 前端

新开一个终端，从仓库根目录开始：

```bash
cd "Northridge University Demo/Northridge University Frontend"
```

```bash
npm install
```

```bash
cp .env.example .env
```

```bash
npm run dev
```

浏览器打开 http://localhost:5173。

> **注意：** 只有当 `VITE_USE_MOCKS` 的值恰好是 `false` 时，前端才会请求后端。如果没有创建 `.env`，前端默认进入 Mock 模式，不会调用后端。

### 演示账号

由 `npm run seed` 写入数据库（前端 Mock 数据里也有同样的账号）。仅用于演示。

| 角色 | 密码登录账号 | SSO 邮箱 | 密码 |
|------|--------------|----------|------|
| 学生 | `e.carter@northridge.edu` | `e.carter@northridge.edu` | `123456` |
| 教师 | `m.chen@northridge.edu` | `m.chen@northridge.edu` | `123456` |
| 管理员 | `admin` | `j.miller@northridge.edu` | `123456` |

验证码随便填一个非空值即可。

### npm 脚本

| 位置 | 命令 | 说明 |
|------|------|------|
| 后端 | `npm run dev` | 用 nodemon 启动（自动重启） |
| 后端 | `npm start` | 用 Node 直接启动 |
| 后端 | `npm run seed` | 清空并导入演示数据 |
| 后端 | `npm run verify` | 对运行中的 API 做冒烟测试（读取 `TEST_API_BASE_URL`，默认 `http://localhost:3000/api`） |
| 前端 | `npm run dev` | 启动 Vite 开发服务器 |
| 前端 | `npm run build` | 构建到 `dist/` |
| 前端 | `npm run preview` | 本地预览构建产物 |

### 常见问题

- **后端卡住不动，或报 `MongooseServerSelectionError`：** 连不上 MongoDB。确认 MongoDB 已启动，并检查 `MONGODB_URI` 是否正确。
- **能登录，但数据一直不变，后端日志里也没有请求：** 前端处于 Mock 模式。在前端 `.env` 里设置 `VITE_USE_MOCKS=false`，然后重启 `npm run dev`。
- **浏览器报 CORS 错误：** 后端 `.env` 里的 `FRONTEND_ORIGIN` 要和前端地址一致（默认 `http://localhost:5173`）。
- **改了 `.env` 却没生效：** 重启开发服务器。Vite 只在启动时读取 `.env`。

## 环境变量

前后端各自读取自己目录下的 `.env` 文件。把 `.env.example` 复制成 `.env` 即可开始。`.env` 已被 git 忽略。

### 后端（`Northridge University Backend/.env`）

| 变量 | 用途 | 是否必填 | 示例 |
|------|------|----------|------|
| `PORT` | API 端口 | 否（默认 `3000`） | `3000` |
| `NODE_ENV` | 设为 `production` 时，请求日志改用 `combined` 格式 | 否（默认 `development`） | `development` |
| `MONGODB_URI` | MongoDB 连接串 | 否（默认 `mongodb://127.0.0.1:27017/northridge_zero_trust`） | `mongodb://127.0.0.1:27017/northridge_zero_trust` |
| `JWT_SECRET` | 签发 JWT 用的密钥 | 本地开发以外必填（未设置时会用一个仅供开发的默认值） | `replace-with-a-long-random-string` |
| `JWT_EXPIRES_IN` | token 有效期 | 否（默认 `2h`） | `1d` |
| `FRONTEND_ORIGIN` | 允许的 CORS 来源 | 否（默认 `http://localhost:5173`） | `http://localhost:5173` |
| `AWS_ENABLE_REAL_SERVICES` | 设为 `true` 时真正调用 S3 和 SES，其他值都走模拟结果 | 否（默认关闭） | `false` |
| `AWS_REGION` | S3 和 SES 所在区域 | 否（默认 `us-east-1`） | `us-east-1` |
| `AWS_S3_BUCKET` | 生成文档预签名链接用的 bucket | 仅启用 AWS 时需要（默认 `northridge-secure-documents`） | `your-bucket-name` |
| `AWS_SES_FROM_EMAIL` | SES 的默认发件地址 | 仅启用 AWS 时需要（默认 `no-reply@northridge.edu`） | `noreply@yourdomain.com` |
| `TEST_API_BASE_URL` | `npm run verify` 使用的 API 地址（从 shell 环境读取，不读 `.env`） | 否（默认 `http://localhost:3000/api`） | `http://localhost:3000/api` |

AWS 凭证不写在 `.env` 里，AWS SDK 会按默认凭证链查找（环境变量、共享凭证文件或 IAM 角色）。对应身份需要有该 bucket 的 `s3:GetObject` 权限和 `ses:SendEmail` 权限。

### 前端（`Northridge University Frontend/.env`）

| 变量 | 用途 | 是否必填 | 示例 |
|------|------|----------|------|
| `VITE_USE_MOCKS` | 设为 `false` 时请求后端；其他值或不设置都使用 Mock 数据 | 否（默认 Mock 模式） | `false` |
| `VITE_API_BASE_URL` | 后端 API 地址 | 否（默认 `http://localhost:3000/api`） | `http://localhost:3000/api` |
| `VITE_AWS_REGION` | 为 Cognito 集成预留，目前未使用 | 否 | `us-east-1` |
| `VITE_COGNITO_USER_POOL_ID` | 为 Cognito 集成预留，目前未使用 | 否 | `us-east-1_XXXXXXXXX` |
| `VITE_COGNITO_CLIENT_ID` | 为 Cognito 集成预留，目前未使用 | 否 | `your-app-client-id` |

## 主要 API 接口

Base URL：`http://localhost:3000/api`。受保护的接口需要带上 `Authorization: Bearer <token>`，并且角色要匹配，角色不对会返回 `403`。

### 公开接口

| 方法 | 路径 | 说明 | 鉴权 |
|------|------|------|------|
| GET | `/health` | 健康检查 | 否 |
| POST | `/auth/login` | 密码登录。请求体：`username`、`password`、`mfaCode`、`selectedRole` | 否 |
| POST | `/auth/sso-login` | 模拟 SSO 登录。请求体：`email`，可选 `requestedRole` | 否 |

### 学生（`/student`，角色 `student`）

| 方法 | 路径 | 说明 | 鉴权 |
|------|------|------|------|
| GET | `/student/dashboard` | 仪表盘概览 | 学生 |
| GET | `/student/courses` | 已选课程 | 学生 |
| GET | `/student/schedule` | 每周课表 | 学生 |
| GET | `/student/documents` | 文档列表 | 学生 |
| POST | `/student/documents/access-url` | 获取文档安全链接。请求体：`documentId` | 学生 |
| GET | `/student/security` | 账号安全状态 | 学生 |
| GET | `/student/security-notices` | 安全通知列表 | 学生 |
| GET | `/student/security-notices/:noticeId` | 单条安全通知 | 学生 |
| GET | `/student/profile` | 个人资料 | 学生 |
| GET | `/student/email` | 收件箱 | 学生 |
| POST | `/student/email/send` | 发送邮件。请求体：`from`、`to`、`subject`、`body` | 学生 |

### 教师（`/faculty`，角色 `faculty`）

| 方法 | 路径 | 说明 | 鉴权 |
|------|------|------|------|
| GET | `/faculty/dashboard` | 仪表盘概览 | 教师 |
| GET | `/faculty/courses` | 授课课程 | 教师 |
| GET | `/faculty/student-summaries` | 学生学习情况汇总 | 教师 |
| GET | `/faculty/files` | 课程文件列表 | 教师 |
| POST | `/faculty/files/access-url` | 获取文件安全链接。请求体：`fileId` | 教师 |
| GET | `/faculty/notices` | 通知列表 | 教师 |
| GET | `/faculty/notices/:noticeId` | 单条通知 | 教师 |
| GET | `/faculty/security` | 账号安全状态 | 教师 |
| GET | `/faculty/profile` | 个人资料 | 教师 |
| GET | `/faculty/email` | 收件箱 | 教师 |
| POST | `/faculty/email/send` | 发送邮件。请求体：`from`、`to`、`subject`、`body` | 教师 |

### 管理员（`/admin`，角色 `admin`）

| 方法 | 路径 | 说明 | 鉴权 |
|------|------|------|------|
| GET | `/admin/dashboard` | 安全仪表盘概览 | 管理员 |
| GET | `/admin/users` | 用户列表 | 管理员 |
| GET | `/admin/security-alerts` | 安全告警列表 | 管理员 |
| GET | `/admin/security-alerts/:alertId` | 单条安全告警 | 管理员 |
| GET | `/admin/audit-logs` | 审计日志 | 管理员 |
| GET | `/admin/compliance` | 合规状态 | 管理员 |
| GET | `/admin/profile` | 个人资料 | 管理员 |
| GET | `/admin/email` | 收件箱 | 管理员 |
| POST | `/admin/email/send` | 发送邮件。请求体：`from`、`to`、`subject`、`body` | 管理员 |

错误响应格式统一为 `{ "message": "...", "statusCode": 401 }`。

## 截图

![首页](docs/screenshot-home.png)
![登录页](docs/screenshot-login.png)
![学生仪表盘](docs/screenshot-student.png)
![教师仪表盘](docs/screenshot-faculty.png)
![管理员仪表盘](docs/screenshot-admin.png)

## 后续可改进的地方

以下几点都能从现有代码中的预留位置或缺口看出来：

- **Amazon Cognito：** 已预留 `src/aws/cognitoAuthAdapter.js` 和 `VITE_COGNITO_*` 变量，但登录目前仍走 Express API。
- **真正的 MFA：** 后端只检查验证码是否填写，没有实际校验。
- **真正的 SSO：** 目前的 SSO 只是拿邮箱去用户表里匹配，没有接入任何身份提供商。
- **前端直传 S3 和云端监控：** `storageAdapter.js` 和 `monitoringAdapter.js` 还是占位实现，调用时会抛出 “not connected yet”。
- **API Gateway / Lambda：** `awsConfig.js` 和 `authService.js` 里提到可以改用 API Gateway 作为后端，但尚未实现。
- **锁定依赖版本：** 两个 `package.json` 都写的是 `"latest"`，锁定具体版本能让安装结果可复现。
- **自动化测试：** 目前只有 `verifyApi.js` 这个冒烟脚本，还没有单元测试或集成测试。
