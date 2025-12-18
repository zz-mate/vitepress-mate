
## 1- 登录注册

:::info 提示
因为当前的业务需求，用户表需要默认选中账本。在创建用户的时候同时创建一个账本，并把创建的账本作为默认账本。
数据库中 `mate_user` 表下 一同将 `mate_book` 表创建
:::
## 控制器
>  `/src/controllers/miniProgram/authController.ts`

```typescript
// @ts-ignore
import {loginByPhoneService} from "../../services/miniProgram/authService.ts";

/**
 * 手机号注册登陆
 * @param req
 * @param res
 */
export const loginByPhone = async (req: Request, res: Response) => {
    try {
        // @ts-ignore
        let {phone} = req.body;
        let result =  await loginByPhoneService(phone)
        // @ts-ignore
        res.status(200).json( {
            code: 200,
            message:"ok",
            data: result
        })
    } catch (error) {

    }
}
```
## 服务层
> `/src/services/miniProgram/authService.ts`
```typescript
// @ts-ignore
import authModel from "../../models/miniProgram/AuthModel.ts"

/**
 * 手机号注册登陆
 * @param req
 * @param res
 */
export const loginByPhoneService = async (phone: string) => {
    /**
     * 手机号登录核心逻辑
     * - 存在用户：校验激活状态 → 更新登录时间 → 返回用户信息+token
     * - 不存在用户：自动注册 → 返回新用户信息+token
     */

    // 1. 手机号格式化（防呆：即使入参是字符串，也做trim和格式校验）
    const phoneStr = phone.trim();
    if (!/^1[3-9]\d{9}$/.test(phoneStr)) {
        throw new Error("手机号格式不正确，请输入11位有效手机号");
    }

    // 2. 查询用户是否存在
    const existingUser = await authModel.findByPhone(phoneStr);

    // 3. 存在用户：校验状态 + 更新登录时间
    if (existingUser) {
        // 用枚举替代数字，简化条件判断（核心优化点）
        switch (existingUser.is_active) {
            case 0: // 0-禁用
                throw new Error("账户未激活，无法登录");
            case 2: // 2-注销
                throw new Error("账户已注销，无法登录");
            case 1: // 1-正常（核心分支）
                // 3-1.更新最后登录时间
                await authModel.updateLastLogin(existingUser.id!);
                // 3-2.格式化用户信息（隐藏敏感字段）
                const safeUser = authModel.formatSafeUser(existingUser);
                // 3-3.生成Token
                const token = authModel.generateToken(safeUser);
                return {token};
            default:
                throw new Error("账户状态异常，请联系管理员");
        }
    }
    // 4. 用户不存在： 创建新用户
    const token = await authModel.createUser(phone);
    return {token}
}
```
## 模块
 > `/src/modules/miniProgram/AuthModule.ts`

 ```typescript
 import pool from '../../db/index.ts';
import bcrypt from 'bcrypt';
import {v4 as uuidv4} from "uuid"; // 核心导入语句
// @ts-ignore
import {type UserDbSchema} from "../../types/user.ts";
import {type BookDbSchema} from "../../types/book.ts";

// @ts-ignore
import {generateToken} from '../../utils/tokenUtils.ts';

class AuthModule {
    userTableName = 'mate_user';
    bookTableName = 'mate_book';

    /**
     * 根据手机号查询用户
     */
    async findByPhone(phone: string): Promise<UserDbSchema | null> {
        const [rows] = await pool.execute(
            `SELECT *
             FROM ${this.userTableName}
             WHERE phone = ? LIMIT 1`,
            [phone]
        );
        const user = (rows as UserDbSchema[])[0];
        return user || null;
    }

    /**
     * 创建新用户（自动注册）并返回用户信息+Token
     */
    async createUser(phone: string, book_id?: number) {
        // 1. 构造完全匹配表结构的默认数据
        const defaultData = {
            username: `user_${phone.slice(-4)}`, // 唯一用户名（表中 uk_username 约束）
            uuid: uuidv4(), // 36位唯一UUID（表中 uk_uuid 约束）
            phone: phone || null, // 手机号（可选，表中 uk_phone 约束）
            email: null, // email 改为可空，直接传 null 即可
            password: await bcrypt.hash("123456", 10), // 加密密码（表中 NOT NULL）
            nickname: "会记账",
            avatar: "",
            is_active: 1, // 状态：1正常（匹配表注释）
            role: "user", // 默认角色
            last_login_at: new Date().toISOString().slice(0, 19).replace("T", " "), // 转MySQL日期格式
            created_at: new Date().toISOString().slice(0, 19).replace("T", " "), // 可选：数据库自动生成，也可手动传
            updated_at: new Date().toISOString().slice(0, 19).replace("T", " "), // 可选：数据库自动更新
            deleted_at: null, // 软删除初始为null
            gender: 0, // 性别默认未知
            birthday: null, // 生日默认null
        };

        try {
            // 2. 执行插入SQL（字段名/数量100%匹配最新表结构）
            const [result] = await pool.execute(
                `INSERT INTO ${this.userTableName}
         (username, uuid, phone, email, password, nickname, avatar, gender, birthday, is_active, role, last_login_at, created_at, updated_at, deleted_at)
         VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)`,
                [
                    defaultData.username,
                    defaultData.uuid,
                    defaultData.phone,
                    defaultData.email,
                    defaultData.password,
                    defaultData.nickname,
                    defaultData.avatar,
                    defaultData.gender,
                    defaultData.birthday,
                    defaultData.is_active,
                    defaultData.role,
                    defaultData.last_login_at,
                    defaultData.created_at,
                    defaultData.updated_at,
                    defaultData.deleted_at,
                ]
            );

            console.log("✅ 用户插入成功！自增ID：", (result as any).insertId);
            const newUser: UserDbSchema = {
                ...defaultData,
                id: (result as any).insertId, // 注意是 user_id（下划线）
            };
            const safeUser = this.formatSafeUser(newUser);
            /**
             * 新增账本：新用户默认账本
             */
                // 3. 构造完全匹配表结构的默认数据
            const defaultBookData = {
                    uuid: uuidv4(), // 36位唯一UUID（表中 uk_uuid 约束）
                    user_id:(result as any).insertId , // 手机号（可选，表中 uk_phone 约束）
                    name: "日常账本", // email 改为可空，直接传 null 即可
                    type: 1, // 加密密码（表中 NOT NULL）
                    currency: "CNY",
                    description: "",
                    is_default: 1, // 状态：1正常（匹配表注释）
                    is_active: 1, // 状态 1 正常
                    created_at: new Date().toISOString().slice(0, 19).replace("T", " "), // 可选：数据库自动生成，也可手动传
                    updated_at: new Date().toISOString().slice(0, 19).replace("T", " "), // 可选：数据库自动更新
                    deleted_at: null, // 软删除初始为null
                };
            await pool.execute(
                `INSERT INTO ${this.bookTableName}
         ( uuid, user_id, name, type, currency, description, is_default, is_active,  created_at, updated_at, deleted_at)
         VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)`,
                [
                    defaultBookData.uuid,
                    defaultBookData.user_id,
                    defaultBookData.name,
                    defaultBookData.type,
                    defaultBookData.currency,
                    defaultBookData.description,
                    defaultBookData.is_default,
                    defaultBookData.is_active,
                    defaultBookData.created_at,
                    defaultBookData.updated_at,
                    defaultBookData.deleted_at,
                ]
            );
            return generateToken(safeUser)
        } catch (error) {
            // 针对性捕获常见错误
            const err = error as Error & { code: string };
            if (err.code === "ER_NO_REFERENCED_ROW_2") {
                console.error("❌ 外键错误：default_book_id不存在（mate_book表中无此ID）");
            } else if (err.code === "ER_DUP_ENTRY") {
                console.error("❌ 唯一键冲突：username/phone/uuid/email已存在");
            } else {
                console.error("❌ 插入失败：", err.message);
            }
            throw err;
        }
    }


    /**
     * 格式化用户信息（隐藏敏感字段）
     */
    formatSafeUser(user: UserDbSchema): UserDbSchema {
        // 排除密码相关字段和其他敏感信息
        const {password, ...safeData} = user;
        return safeData as UserDbSchema;
    }

    /**
     * 生成TOKEN
     * @param user
     */
    generateToken(user: UserDbSchema): string {
        // 调用工具类生成 token（复用之前的 tokenUtils）
        return generateToken(user);
    }

    /**
     * 更新最后登录时间
     */
    async updateLastLogin(id: number): Promise<void> {
        await pool.execute(
            `UPDATE ${this.userTableName} SET last_login_at = ?, updated_at = ? WHERE id = ?`,
            [new Date(), new Date(), id]
        );
    }

}

export default new AuthModule();
 ```
## 调试 
> 数据返回
```json
{
	"code": 200,
	"message": "ok",
	"data": {
		"token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6NiwidXVpZCI6ImRmZWNjN2QzLWY5MjItNGE2Ni05MzBjLTk2OTBjZGZjMTk3YiIsInVzZXJuYW1lIjoidXNlcl8wMDAxIiwiZW1haWwiOm51bGwsInBob25lIjoiMTk5MDAwMDAwMDEiLCJuaWNrbmFtZSI6IuS8muiusOi0piIsImF2YXRhciI6IiIsImdlbmRlciI6MCwiYmlydGhkYXkiOm51bGwsImRlZmF1bHRfYm9va19pZCI6bnVsbCwiaXNfYWN0aXZlIjoxLCJyb2xlIjoidXNlciIsImxhc3RfbG9naW5fYXQiOiIyMDI1LTEyLTA5VDEwOjM5OjEwLjAwMFoiLCJjcmVhdGVkX2F0IjoiMjAyNS0xMi0wOVQwMjozMjoyNS4wMDBaIiwidXBkYXRlZF9hdCI6IjIwMjUtMTItMDlUMTA6Mzk6MTAuMDAwWiIsImRlbGV0ZWRfYXQiOm51bGwsImlhdCI6MTc2NTI3ODQxMSwiZXhwIjoxNzY1MzY0ODExfQ.uyFy-_0s11aY52SOxHyNfzZjfE1I0RB6kzahShAfc6U"
	}
}
```
## 2- 用户信息

:::info 提示
- 登录成功后，获取到的用户信息进行JWT加密。
- 获取用户信息，需要我们在请求头`Header`中，配置参数，
  - 参数名：`Authorization`
  - 参数值：登陆成功后获取到的字符串-> `'Bearer '+ token`
:::
## 控制器
```typescript

/**
 * 通过Token 获取用户信息
 */
export const userInfo = async (req: CustomRequest, res: Response) => {
        try {
            // 1. 从请求头获取 Authorization 字段
            // @ts-ignore
            const authHeader = req.headers['authorization'];
            let user =  userInfoService(authHeader)
            // @ts-ignore
            res.status(200).json({
                code: 200,
                message: '获取用户信息成功',
                data: user,
            });
        } catch (error) {
            // @ts-ignore
            res.status(401).json({code: 401, message: (error as Error).message});
        }
    }
```
## 服务层

```typescript
/**
 * 通过用户 ID 查询用户信息（用于 Token 解析后的信息获取）
 * @param userId 用户 ID（从 Token 解析）
 * @returns 安全的用户信息（不含敏感字段）
 */
export const userInfoService = (authHeader: string) => {
        if (!authHeader) {
            console.warn('未在请求头中找到 Authorization 字段');
            throw new Error('请在请求头中提供 Token（格式：Authorization: Bearer <token>）');
        }
        // 3. 验证格式是否为 Bearer <token>
        const [bearer, token] = authHeader.split(' ');
        if (bearer !== 'Bearer' || !token) {
            console.warn('Authorization 格式错误，应为 "Bearer <token>"');
            throw new Error('Token 格式错误，请使用：Bearer <token>');
        }

        // 4. 验证 Token 有效性并解析用户信息
        const decoded = jwt.verify(token, JWT_SECRET)
        // @ts-ignore
        const formattedUser = {...decoded};
        formattedUser.last_login_at = formatDate(formattedUser.last_login_at);
        formattedUser.created_at = formatDate(formattedUser.created_at);
        formattedUser.updated_at = formatDate(formattedUser.updated_at);

        // 额外：如果需要格式化时间戳（iat/exp），可以转换为Date对象再格式化
        // formattedUser.iat = formatDate(new Date(formattedUser.iat * 1000)); // 秒转毫秒
        // formattedUser.exp = formatDate(new Date(formattedUser.exp * 1000));
        return formattedUser
    };

```
## 调试

```json
{
	"code": 200,
	"message": "获取用户信息成功",
	"data": {
		"id": 6,
		"uuid": "dfecc7d3-f922-4a66-930c-9690cdfc197b",
		"username": "user_0001",
		"email": null,
		"phone": "19900000001",
		"nickname": "会记账",
		"avatar": "",
		"gender": 0,
		"birthday": null,
		"default_book_id": null,
		"is_active": 1,
		"role": "user",
		"last_login_at": "2025-12-09 19:25:39",
		"created_at": "2025-12-09 10:32:25",
		"updated_at": "2025-12-09 19:25:39",
		"deleted_at": null,
		"iat": 1765279840,
		"exp": 1765366240
	}
}
```

