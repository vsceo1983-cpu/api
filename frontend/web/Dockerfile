# ==================== 构建阶段 ====================
FROM node:20-alpine AS builder

WORKDIR /app

# 安装 pnpm
RUN corepack enable && corepack prepare pnpm@9 --activate

# 复制依赖文件
COPY package.json pnpm-lock.yaml ./

# 安装依赖
RUN pnpm install --frozen-lockfile --prod=false

# 复制源码
COPY . .

# 构建
RUN pnpm build:pro

# ==================== 运行阶段 ====================
FROM nginx:1.25-alpine

# 设置时区
ENV TZ Asia/Shanghai

# 复制 nginx 配置（如果项目有自定义 nginx 配置）
# COPY nginx.conf /etc/nginx/conf.d/default.conf

# 从构建阶段复制静态文件
COPY --from=builder /app/dist /usr/share/nginx/html

# 暴露端口
EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
