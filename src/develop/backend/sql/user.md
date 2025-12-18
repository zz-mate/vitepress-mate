
:::info 用户表
```sql
CREATE TABLE `mate_user`
(
    `id`              BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '用户自增ID（内部使用）',
    `uuid`            CHAR(36)     NOT NULL COMMENT '用户唯一UUID（对外暴露）',
    `username`        VARCHAR(50)  NOT NULL COMMENT '用户名',
    `email`           VARCHAR(100) NOT NULL COMMENT '邮箱',
    `phone`           VARCHAR(20)  DEFAULT NULL COMMENT '手机号',
    `password`        VARCHAR(255) NOT NULL COMMENT '加密密码',
    `nickname`        VARCHAR(50)  DEFAULT '' COMMENT '昵称',
    `avatar`          VARCHAR(255) DEFAULT '' COMMENT '头像URL',
    `gender`          TINYINT      DEFAULT 0 COMMENT '性别：0未知 1男 2女',
    `birthday`        DATE         DEFAULT NULL COMMENT '生日',
    `default_book_id` BIGINT UNSIGNED DEFAULT NULL COMMENT '用户默认账本ID（暂不关联数据库）',
    `is_active`       TINYINT      DEFAULT 1 COMMENT '状态：1正常 0禁用 2注销',
    `role`            VARCHAR(20)  DEFAULT 'user' COMMENT '角色：admin/user/vip',
    `last_login_at`   DATETIME     DEFAULT NULL COMMENT '最后登录时间',
    `created_at`      DATETIME     DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    `updated_at`      DATETIME     DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    `deleted_at`      DATETIME     DEFAULT NULL COMMENT '软删除时间',
    PRIMARY KEY (`id`),
    UNIQUE KEY `uk_uuid` (`uuid`),
    UNIQUE KEY `uk_username` (`username`),
    UNIQUE KEY `uk_email` (`email`),
    UNIQUE KEY `uk_phone` (`phone`),
    KEY               `idx_default_book_id` (`default_book_id`) -- 保留索引，提升查询效率（仅索引，无外键）
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='用户表';
```
:::
:::info 账本表
```sql
CREATE TABLE `mate_book`
(
    `id`          BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '账本自增ID',
    `uuid`        CHAR(36)    NOT NULL COMMENT '账本UUID（对外暴露）',
    `user_id`     BIGINT UNSIGNED NOT NULL COMMENT '所属用户ID（暂不关联数据库）',
    `name`        VARCHAR(50) NOT NULL COMMENT '账本名称',
    `type`        TINYINT      DEFAULT 1 COMMENT '账本类型：1个人 2家庭 3企业',
    `currency`    VARCHAR(10)  DEFAULT 'CNY' COMMENT '记账币种（CNY/USD/EUR等）',
    `description` VARCHAR(255) DEFAULT '' COMMENT '账本描述',
    `is_default`  TINYINT      DEFAULT 0 COMMENT '是否用户默认账本：1是 0否',
    `is_active`   TINYINT      DEFAULT 1 COMMENT '状态：1正常 0禁用',
    `created_at`  DATETIME     DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    `updated_at`  DATETIME     DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    `deleted_at`  DATETIME     DEFAULT NULL COMMENT '软删除时间',
    PRIMARY KEY (`id`),
    UNIQUE KEY `uk_book_uuid` (`uuid`),
    KEY           `idx_book_user_id` (`user_id`),      -- 保留索引提升查询效率，无关联约束
    KEY           `idx_book_is_default` (`is_default`) -- 按默认账本筛选的索引
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='账本表';
```
:::
:::info 关联表
```sql
-- 给账本表加外键
ALTER TABLE `mate_book` 
ADD CONSTRAINT `fk_book_user` 
FOREIGN KEY (`user_id`) REFERENCES `mate_user` (`id`) ON DELETE CASCADE;

-- 给用户表加外键
ALTER TABLE `mate_user` 
ADD CONSTRAINT `fk_user_default_book` 
FOREIGN KEY (`default_book_id`) REFERENCES `mate_book` (`id`) ON DELETE SET NULL;
```
:::