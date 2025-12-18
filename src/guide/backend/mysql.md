## 安装核心依赖
> 安装 mysql2 及类型声明
```shell
# 生产依赖：mysql2（支持Promise + TypeScript）
npm install mysql2

# 开发依赖：mysql2的类型声明（TS必需）
npm install -D @types/mysql
```
> 可选：安装数据库连接池工具（推荐）
mysql2 自带连接池，但可配合 dotenv 管理数据库配置（已在之前步骤安装），无需额外依赖。

## 配置数据库连接（环境变量 + 配置文件）
1. 在项目根目录的 .env 文件中添加数据库配置：
```env
#.env 文件内容
# 服务器端口
PORT=3000
NODE_ENV=development

# 数据库配置
DB_HOST=localhost       # 数据库地址（本地/服务器IP）
DB_PORT=3306            # 数据库端口
DB_USER=root            # 数据库用户名
DB_PASSWORD=your_pwd    # 数据库密码（替换为你的密码）
DB_NAME=express_ts_demo # 数据库名（需提前创建）
DB_CHARSET=utf8mb4      # 字符集（支持emoji）
DB_CONNECTION_LIMIT=10  # 连接池最大连接数
```
2. 扩展配置文件（src/config/index.ts）
新增数据库配置解析：

```typescript
import dotenv from 'dotenv';
dotenv.config();

// 环境变量类型校验
const config = {
    // 服务器配置
    port: process.env.PORT ? Number(process.env.PORT) : 3000,
    nodeEnv: process.env.NODE_ENV || 'development',

    // 数据库配置（核心）
    db: {
        host: process.env.DB_HOST || 'localhost',
        port: process.env.DB_PORT ? Number(process.env.DB_PORT) : 3306,
        user: process.env.DB_USER || 'root',
        password: process.env.DB_PASSWORD || '',
        database: process.env.DB_NAME || 'express_ts_demo',
        charset: process.env.DB_CHARSET || 'utf8mb4',
        connectionLimit: process.env.DB_CONNECTION_LIMIT ? Number(process.env.DB_CONNECTION_LIMIT) : 10,
    },
};

// 校验数据库配置（避免启动时报错）
if (!config.db.database) throw new Error('DB_NAME is required in .env');
if (isNaN(config.db.port)) throw new Error('DB_PORT must be a number');

export default config;
```
## 封装数据库连接（单例连接池）
创建 src/db/index.ts，封装 mysql2 连接池（避免重复创建连接，提升性能）：
```typescript
import mysql from 'mysql2/promise'; // 导入Promise版本
import config from '../config';

// 单例连接池（全局唯一）
let pool: mysql.Pool | null = null;

/**
 * 获取数据库连接池
 * @returns 连接池实例
 */
export const getDBPool = () => {
    if (!pool) {
        pool = mysql.createPool({
            host: config.db.host,
            port: config.db.port,
            user: config.db.user,
            password: config.db.password,
            database: config.db.database,
            charset: config.db.charset,
            connectionLimit: config.db.connectionLimit,
            // 可选：时区配置（避免时间差）
            timezone: '+08:00',
            // 可选：启用类型转换（TS更友好）
            typeCast: true,
        });
        console.log('MySQL connection pool created successfully');
    }
    return pool;
};

/**
 * 测试数据库连接
 */
export const testDBConnection = async () => {
    try {
        const pool = getDBPool();
        const [rows] = await pool.execute('SELECT 1 + 1 AS result');
        console.log('MySQL connection test success:', rows);
    } catch (err) {
        console.error('MySQL connection test failed:', err);
        throw err; // 连接失败终止服务
    }
};

// 导出常用类型（TS类型提示）
export type DBResult = mysql.RowDataPacket[] | mysql.RowDataPacket[][] | mysql.OkPacket | mysql.OkPacket[] | mysql.ResultSetHeader;
export type DBConnection = mysql.PoolConnection;
```
