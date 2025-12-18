api USER


```bash
# 启动开发环境（合并基础+开发配置）
docker-compose -f docker-compose.yml -f docker-compose.dev.yml up -d

# 查看开发日志
docker-compose -f docker-compose.yml -f docker-compose.dev.yml logs -f

# 停止开发环境
docker-compose -f docker-compose.yml -f docker-compose.dev.yml down

# 启动生产环境（合并基础+生产配置）
docker-compose -f docker-compose.yml -f docker-compose.prod.yml up -d --build

# 查看生产日志
docker-compose -f docker-compose.yml -f docker-compose.prod.yml logs -f

# 停止生产环境
docker-compose -f docker-compose.yml -f docker-compose.prod.yml down

# 可选：生产环境用.env文件注入敏感信息
docker-compose -f docker-compose.yml -f docker-compose.prod.yml --env-file .env.production up -d
```