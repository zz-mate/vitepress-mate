:::info 账单表
```sql
CREATE TABLE `mate_bill`
(
    `id`          BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '账单主键ID',
    `uuid`        VARCHAR(64)    NOT NULL COMMENT '账单唯一标识（UUID）',
    `user_id`     BIGINT UNSIGNED NOT NULL COMMENT '关联用户ID',
    `book_id`     BIGINT UNSIGNED NULL DEFAULT NULL COMMENT '关联账本ID（多账本场景）',
    `account_id`  BIGINT UNSIGNED NULL DEFAULT NULL COMMENT '关联账户ID（关联账户表）',
    `amount`      DECIMAL(12, 2) NOT NULL COMMENT '账单金额（正数收入，负数支出）',
    `type`        TINYINT        NOT NULL COMMENT '收支类型：1-收入，2-支出',
    `category_id` BIGINT UNSIGNED NOT NULL COMMENT '账单分类ID（关联分类表）',
    `tags`        VARCHAR(255) NULL DEFAULT NULL COMMENT '标签，多个用逗号分隔',
    `currency`    VARCHAR(10)    NOT NULL DEFAULT 'CNY' COMMENT '币种（默认人民币）',
    `bill_time`   DATETIME       NOT NULL COMMENT '账单发生时间',
    `remark`      VARCHAR(500) NULL DEFAULT NULL COMMENT '账单备注',
    `is_deleted`  TINYINT        NOT NULL DEFAULT 0 COMMENT '是否删除：0-未删，1-已删',
    `created_at`  DATETIME       NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    `updated_at`  DATETIME       NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    PRIMARY KEY (`id`),
    UNIQUE KEY `uk_uuid` (`uuid`),
    KEY           `idx_user_id` (`user_id`),
    KEY           `idx_book_id` (`book_id`),
    KEY           `idx_bill_time` (`bill_time`),
    KEY           `idx_category_id` (`category_id`),
    KEY           `idx_account_id` (`account_id`) -- 新增账户ID索引
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='账单表';
```
:::