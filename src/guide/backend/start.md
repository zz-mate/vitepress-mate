## 环境准备

> 基础依赖安装（Node.js + npm）

1. 安装 Node.js（推荐 16.x/18.x LTS 版本）：https://nodejs.org/zh-cn/download/
2. 验证安装：

```bash
node -v  # 输出 v18.18.0 等版本号
npm -v   # 输出 9.x+ 版本号
```

> 初始化项目

```bash
# 创建项目目录
mkdir nodejs-mate && cd nodejs-mate

# 初始化 package.json
pnpm init
```

## 安装核心依赖

> 生产依赖（运行时必需）

```bash
pnpm add express cors dotenv  # express核心 + 跨域 + 环境变量
```

> 开发依赖（编译 / 类型 / 调试）

```bash
pnpm add -D typescript ts-node  @types/node  @types/express @types/cors nodemon   rimraf  tsc-watch 

npm install -D \
  typescript \          # TS核心编译器
  ts-node \             # 开发时直接运行TS
  @types/node \         # Node.js类型声明
  @types/express \      # Express类型声明
  @types/cors \         # CORS类型声明
  nodemon \             # 热重载（代码修改自动重启）
  rimraf \              # 跨平台删除目录（清理编译产物）
  tsc-watch \           # 编译TS并监听变化（可选）
```

## 配置 TypeScript（tsconfig.json）

> 生成默认配置

```bash
npx tsc --init
```

> 修改 tsconfig.json 关键配置（核心）

```json
{
  "compilerOptions": {
    /* 基础配置 */
    "target": "ES2020",
    // 适配Node.js 16+（兼容CommonJS）
    "module": "CommonJS",
    // 模块系统（Express是CommonJS，优先选这个）
    "moduleResolution": "Node",
    // 按Node规则解析模块
    "rootDir": "./src",
    // TS源码目录
    "outDir": "./dist",
    // 编译后JS输出目录
    "removeComments": true,
    // 编译时移除注释
    "strict": true,
    // 开启严格类型检查（必开！）
    "esModuleInterop": true,
    // 兼容CommonJS/ESM互操作（解决import express报错）
    "skipLibCheck": true,
    // 跳过库类型检查（加速编译）
    "forceConsistentCasingInFileNames": true,
    // 强制文件名大小写一致
    /* 可选配置 */
    "resolveJsonModule": true,
    // 允许导入JSON文件
    "sourceMap": true,
    // 生成sourceMap（调试时关联TS源码）
    "baseUrl": "./",
    // 基础路径（方便路径别名）
    "paths": {
      // 路径别名（可选，简化导入）
      "@/*": [
        "src/*"
      ]
    }
  },
  "include": [
    "src/**/*"
  ],
  // 要编译的TS文件（src下所有）
  "exclude": [
    "node_modules",
    "dist"
  ]
  // 排除目录
}
```

## 配置项目脚本

> 修改 `package.json` 的 `scripts` 字段，添加开发 / 编译 / 启动脚本：

```json
{
  "name": "nodejs-express-ts-demo",
  "version": "1.0.0",
  "main": "dist/main.js",
  // 入口文件（编译后）
  "scripts": {
    /* 开发环境：热重载运行TS */
    "dev": "nodemon --exec ts-node src/main.ts",
    /* 编译TS为JS */
    "build": "rimraf dist && tsc",
    // 先清空dist，再编译
    /* 生产环境：运行编译后的JS */
    "start": "node dist/main.js",
    /* 可选：编译并监听TS变化 */
    "build:watch": "tsc-watch --onSuccess \"node dist/main.js\""
  },
  "dependencies": {
    "cors": "^2.8.5",
    "dotenv": "^16.3.1",
    "express": "^4.18.2"
  },
  "devDependencies": {
    "@types/cors": "^2.8.17",
    "@types/express": "^4.17.21",
    "@types/node": "^20.11.0",
    "nodemon": "^3.0.2",
    "rimraf": "^5.0.5",
    "ts-node": "^10.9.2",
    "tsc-watch": "^6.0.4",
    "typescript": "^5.3.3"
  }
}
```

## 配置 nodemon（可选，热重载优化）

> 在项目根目录创建 `nodemon.json`，自定义热重载规则：

```json
{
  "watch": [
    "src"
  ],
  // 监听src目录
  "ext": "ts,json",
  // 监听ts/json文件
  "ignore": [
    "src/**/*.spec.ts"
  ],
  // 忽略测试文件
  "exec": "ts-node src/main.ts"
  // 触发重启时执行的命令
}

```

## 编写核心代码（src 目录）

> 目录结构（规范推荐）

```plantuml
nodejs-mate/
├── src/
│   ├── config/          # 配置文件（如环境变量、数据库配置）
│   │   └── index.ts     # 配置导出
│   ├── controllers/     # 控制器（处理请求逻辑）
│   │   └── user.controller.ts
│   ├── routes/          # 路由（定义接口路径）
│   │   └── user.routes.ts
│   ├── middlewares/     # 中间件（如日志、错误处理）
│   │   └── error.middleware.ts
│   ├── types/           # 自定义类型（TS接口）
│   │   └── index.ts
│   └── main.ts          # 入口文件
├── .env                 # 环境变量（不要提交到Git）
├── .env.example         # 环境变量示例（提交到Git）
├── tsconfig.json        # TS配置
├── nodemon.json         # nodemon配置
└── package.json
```

> 环境变量配置（.env + config/index.ts）

1. 创建 `.env` 文件
```dotenv
    PORT=3000
    NODE_ENV=development
```
2. 创建 `src/config/index.ts`
```typescript
import dotenv from 'dotenv';
dotenv.config(); // 加载.env文件

// 环境变量类型校验
const config = {
    port: process.env.PORT ? Number(process.env.PORT) : 3000,
    nodeEnv: process.env.NODE_ENV || 'development'
};

// 校验必要配置
if (isNaN(config.port)) {
    throw new Error('PORT must be a number');
}

export default config;  
```
3. 自定义类型`（src/types/index.ts）`
```typescript
// 扩展Express请求类型（可选，比如添加用户信息）
declare global {
  namespace Express {
    interface Request {
      userId?: string; // 示例：请求中附加用户ID
    }
  }
}

// 响应数据格式（统一接口返回格式）
export interface ApiResponse<T = any> {
  code: number;
  msg: string;
  data: T;
}
```
4. 错误处理中间件`（src/middlewares/error.middleware.ts）`
```typescript

import { Request, Response, NextFunction } from 'express';
import { ApiResponse } from '../types';

// 全局错误处理中间件
export const errorHandler = (
  err: Error,
  req: Request,
  res: Response,
  next: NextFunction
) => {
  console.error('Error:', err.stack);
  const response: ApiResponse = {
    code: 500,
    msg: err.message || 'Internal Server Error',
    data: null
  };
  res.status(500).json(response);
};

// 404中间件
export const notFoundHandler = (req: Request, res: Response, next: NextFunction) => {
  const response: ApiResponse = {
    code: 404,
    msg: `Route ${req.method} ${req.originalUrl} not found`,
    data: null
  };
  res.status(404).json(response);
};
```
5. 控制器`（src/controllers/user.controller.ts）`
```typescript
import { Request, Response } from 'express';
import { ApiResponse } from '../types';

// 获取用户列表
export const getUsers = (req: Request, res: Response) => {
  const response: ApiResponse<{ id: number; name: string }[]> = {
    code: 200,
    msg: 'Success',
    data: [
      { id: 1, name: 'Alice' },
      { id: 2, name: 'Bob' }
    ]
  };
  res.json(response);
};

// 获取单个用户
export const getUserById = (req: Request, res: Response) => {
  const id = Number(req.params.id);
  if (isNaN(id)) {
    res.status(400).json({ code: 400, msg: 'Invalid user ID', data: null });
    return;
  }
  res.json({ code: 200, msg: 'Success', data: { id, name: 'Alice' } });
};

```
6. 路由（src/routes/user.routes.ts）
```typescript
import { Router } from 'express';
import { getUsers, getUserById } from '../controllers/user.controller';

const router = Router();

// 定义路由
router.get('/users', getUsers);
router.get('/users/:id', getUserById);

export default router;
```
7. 入口文件（src/main.ts）
```typescript
import express from 'express';
import cors from 'cors';
import config from './config';
import userRoutes from './routes/user.routes';
import { errorHandler, notFoundHandler } from './middlewares/error.middleware';

// 创建Express实例
const app = express();

// 全局中间件
app.use(cors()); // 允许跨域
app.use(express.json()); // 解析JSON请求体
app.use(express.urlencoded({ extended: true })); // 解析URL编码请求体

// 挂载路由
app.use('/api', userRoutes);

// 全局中间件：404 + 错误处理
app.use(notFoundHandler);
app.use(errorHandler);

// 启动服务器
const PORT = config.port;
app.listen(PORT, () => {
  console.log(`Server running in ${config.nodeEnv} mode on http://localhost:${PORT}`);
});
```
## 开发调试
> 启动开发环境（热重载）
```bash
pnpm  dev
```
- 修改 src 下的 TS 文件，nodemon 会自动重启服务；
- 访问接口测试：http://localhost:3000/api/users，应返回 JSON 数据。

> 接口调试工具
- Postman/Insomnia：测试 POST/PUT/DELETE 等接口；
- curl 命令：curl http://localhost:3000/api/users。

## 生产环境部署

> 编译 TS 为 JS
```bash
npm run build
```
- 编译产物会输出到 dist 目录，包含所有 JS 文件。
> 启动生产服务
```bash
npm run start
```
- 生产环境建议使用 PM2 守护进程（可选）
```bash
# 安装PM2
npm install -g pm2
# 启动服务
pm2 start dist/main.js --name express-ts-demo
# 查看状态
pm2 status
# 日志查看
pm2 logs express-ts-demo 
```