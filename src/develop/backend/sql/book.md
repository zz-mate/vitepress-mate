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