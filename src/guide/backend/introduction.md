::: info 为什么选择使用Node.js + Express + MySQL开发
选择 Node.js + Express + MySQL 作为掌账 Mate 后台核心技术，核心是适配小程序 “轻量、高效、易扩展” 的特性：
Node.js：基于 Chrome V8 引擎的 JavaScript 运行时，异步非阻塞 I/O 模型适配小程序高频的账单查询、同步等轻量级请求，高并发下响应更快，且前后端均使用 JS/TS，降低开发与维护成本。
Express：轻量级 Node.js Web 框架，无冗余封装，可灵活定制中间件（如鉴权、日志、参数校验），适配小程序后台 “按需扩展功能” 的需求，开发效率高。
MySQL：成熟的关系型数据库，支持事务、索引优化，能稳定存储结构化的账单数据（收支记录、用户信息、账本配置等），且社区生态完善，运维成本低。
:::

## 各技术模块核心落地应用
### Node.js 核心应用
   异步处理高频请求：账单同步、数据统计（如收支报表生成）等场景，通过 async/await 处理异步 I/O，避免阻塞主线程，比如批量同步用户近 6 个月支付账单时，并行处理但控制并发数，既保证效率又不压垮数据库。
   进程管理与性能优化：使用 pm2 管理 Node.js 进程，实现后台服务的自动重启、负载均衡，避免单点故障；通过内存缓存（如 node-cache）缓存高频查询数据（如用户基础配置、常用账本分类），减少数据库查询次数。
   对接第三方接口：基于 Node.js 的 axios 库对接微信支付、支付宝等第三方账单同步接口，处理接口签名、数据解密、异步回调等逻辑，实现账单自动入账。
### Express 核心应用
   路由与接口设计：按功能模块拆分路由，清晰划分用户模块等，示例如下： 
   ```javascript
   运行
   const express = require('express');
   const app = express();
   // 中间件：解析JSON请求体、跨域、鉴权
   app.use(express.json());
   app.use(require('./middleware/cors'));
   app.use(require('./middleware/auth'));

// 账单模块路由
const billRouter = require('./routes/bill');
app.use('/configure/bill', billRouter);

// 账本模块路由
const bookRouter = require('./routes/book');
app.use('/configure/book', bookRouter);

// 统计模块路由
const statRouter = require('./routes/stat');
app.use('/configure/stat', statRouter);

app.listen(3000, () => {
console.log('掌账Mate后台服务启动：http://localhost:3000');
});
```
- 自定义中间件：
    - 鉴权中间件：验证小程序前端传递的 wx.login 换取的 session_key，确保接口访问合法性；
    - 日志中间件：记录接口请求 / 响应日志（请求参数、响应状态、耗时），便于问题排查；
    - 参数校验中间件：使用 joi 库校验账单录入、预算设置等接口的参数，避免非法数据入库。
- 错误处理：统一的异常捕获中间件，对数据库操作失败、接口调用异常等情况返回标准化错误码，示例：
```javascript
运行
// 全局错误处理中间件
app.use((err, req, res, next) => {
console.error('接口异常：', err.stack);
res.status(err.statusCode || 500).json({
code: err.code || 'SERVER_ERROR',
message: err.message || '服务器内部错误',
data: null
});
});
```
### MySQL 核心应用
   - 数据库表结构设计（用户表）：
   ```shell
  `user_id` bigint NOT NULL AUTO_INCREMENT COMMENT '用户唯一标识',
  `username` varchar(50) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL COMMENT '用户名（登录/显示用）',
  `phone` varchar(20) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci DEFAULT NULL COMMENT '手机号（可用于登录）',
  `email` varchar(100) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci DEFAULT NULL COMMENT '邮箱（可用于登录）',
  `password_hash` varchar(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL COMMENT '密码哈希（加盐存储）',
  `avatar_url` varchar(500) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci DEFAULT NULL COMMENT '头像图片URL',
  `nickname` varchar(50) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci DEFAULT NULL COMMENT '昵称（显示优先于username）',
  `currency` varchar(3) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT 'CNY' COMMENT '默认货币单位（如CNY、USD）',
  `language` varchar(10) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci DEFAULT 'zh-CN' COMMENT '语言偏好（如zh-CN、en-US）',
  `time_zone` varchar(50) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci DEFAULT 'Asia/Shanghai' COMMENT '时区（用于时间显示）',
  `is_active` tinyint(1) NOT NULL DEFAULT '1' COMMENT '账户状态（1-正常，0-禁用）',
  `default_book_id` bigint DEFAULT NULL COMMENT '默认账本ID',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '注册时间',
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '信息更新时间',
  `last_login_at` datetime DEFAULT NULL COMMENT '最后登录时间',
```
   - 数据操作优化：
   使用 sequelize（Node.js ORM 框架）封装 MySQL 操作，简化 CRUD，同时支持事务处理（如账单新增 + 预算扣减需原子性执行）：
   ```javascript
   运行
   const { sequelize, Bill, Budget } = require('./models');
   // 新增账单并更新预算（事务示例）
   async function addBillWithBudget(billData) {
   const transaction = await sequelize.transaction();
   try {
   // 1. 新增账单
   const bill = await Bill.create(billData, { transaction });
   // 2. 扣减对应分类预算
   await Budget.decrement({
   remaining: billData.amount
   }, {
   where: {
   user_id: billData.user_id,
   book_id: billData.book_id,
   category: billData.category,
   month: new Date().getMonth() + 1
   },
   transaction
   });
   await transaction.commit();
   return bill;
   } catch (err) {
   await transaction.rollback();
   throw new Error('新增账单失败：' + err.message);
   }
   }
   ```
   索引优化：为 bill 表的 user_id、book_id、create_time 字段建立联合索引，提升账单列表查询、月度统计的效率；
   数据备份：定时执行 MySQL 备份脚本，结合 Node.js 的 node-schedule 实现每日凌晨自动备份，避免数据丢失。
   三、关键功能的技术实现示例
   以 “智能账单同步” 为例，完整技术流程：
   前端小程序获取用户授权后，传递微信 / 支付宝的账单授权凭证到后台；
   Express 接口接收凭证，通过 Node.js 的 axios 调用第三方账单接口，获取加密的账单数据；
   用 Node.js 解密数据，解析出金额、时间、分类等核心字段；
   通过 Sequelize 将数据批量写入 MySQL 的 bill 表（开启事务保证数据完整）；
   同步完成后，返回同步结果给前端，同时记录操作日志。
   总结
   掌账 Mate 后台基于 Node.js+Express+MySQL，核心适配小程序 “轻量、高效” 的特性，异步 I/O 处理高频请求，轻量级框架降低开发成本；
   Express 负责接口路由、中间件定制（鉴权、校验、日志），保证接口安全性与可维护性；
   MySQL 通过 ORM 封装 + 事务 + 索引优化，稳定存储结构化账单数据，支撑多账本、协同记账等核心功能。
