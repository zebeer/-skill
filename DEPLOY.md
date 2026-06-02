# 我的小站 — 腾讯云服务器部署指南

> 在已运行 OpenClaw 微信机器人的同一台服务器上部署个人博客
> 更新：2026-06-02（已成功部署）

## 🌐 线上地址

**http://124.221.10.157**

---

## 架构概览

```
                    腾讯云轻量服务器 (4核4G)
                    ┌──────────────────────────────────┐
  用户浏览器          │                                  │
  ────────→ port 80  │  Nginx                           │
                     │  ├── /            → 静态文件     │
                     │  ├── /api/*       → Express:3001 │
                     │  └── /assets/*    → 30天缓存     │
                     │                                  │
  用户微信            │  OpenClaw Gateway (loopback)     │
  ────────→ 微信SDK  │  └── 127.0.0.1:18789            │
                     │                                  │
                     │  PM2 管理:                       │
                     │  ├── myblog-api  (Express)       │
                     │  └── (OpenClaw 保持 crontab)     │
                     └──────────────────────────────────┘
```

**资源估算**：博客 Express ~50MB + Nginx ~20MB + OpenClaw ~200MB ≈ 总共不到 1GB，4GB 内存绰绰有余。

---

## 一、本地准备（你的 Windows 电脑）

### 1.1 确认构建工具

```bash
cd ~/Desktop/myblog
node -v          # 应该显示 v22+ 或 v24+
npm -v           # 应该显示 10+
```

### 1.2 创建 .env（AI 聊天密钥）

```bash
# 复制模板并填入你的 DeepSeek API Key
cp .env.example .env
```

编辑 `.env`：

```env
# DeepSeek API 配置
VITE_OPENAI_API_KEY=sk-你的DeepSeek密钥
VITE_OPENAI_BASE_URL=https://api.deepseek.com
VITE_OPENAI_MODEL=deepseek-v4-pro

# Session 密钥（生产环境务必更换）
SESSION_SECRET=替换为随机字符串

# 管理员默认密码
ADMIN_PASSWORD=你的管理员密码
```

> ⚠️ **重要**：`VITE_*` 变量在构建时硬编码进前端 JS，浏览器可直接看到。`SESSION_SECRET` 和 `ADMIN_PASSWORD` 仅在服务端使用，不会暴露。部署后务必修改默认的 `SESSION_SECRET`。

### 1.3 构建前检查 TypeScript 错误

`npm run build` 包含 `tsc -b` 类型检查。如遇以下 TS6133 未使用变量错误，逐一清理即可：

```bash
npm run build 2>&1 | grep TS6133
# 常见：未使用的 import、解构变量（如 setExpanded、displayUser）
```

清理后重新构建：

```bash
npm run build
```

构建完成后 `dist/` 目录应包含 `index.html` 和 `assets/` 文件夹。

---

## 二、服务器部署

### 方式 A：一键脚本（推荐）

确保你有 SSH 密钥连接（或准备输入密码），然后执行：

```bash
# 在 Git Bash / WSL 中执行
bash deploy/deploy.sh <你的服务器IP>
```

脚本自动完成：构建 → 打包 → 上传 → 安装依赖 → 配置 Nginx → 启动 PM2。

### 方式 B：手动部署

如果你想逐步操作，按以下步骤：

#### 2.1 上传文件

```bash
# 打包（排除 node_modules 和源码）
tar -czf /tmp/myblog-deploy.tar.gz \
  --exclude='node_modules' \
  --exclude='.git' \
  --exclude='deploy' \
  --exclude='src' \
  --exclude='public' \
  dist/ server/ package.json package-lock.json data/ .env.example

# 上传
scp /tmp/myblog-deploy.tar.gz root@<服务器IP>:/tmp/
```

#### 2.2 SSH 到服务器安装

```bash
ssh root@<服务器IP>
```

```bash
# 加载 nvm
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"

# 解压
mkdir -p /opt/myblog /var/log/myblog
tar -xzf /tmp/myblog-deploy.tar.gz -C /opt/myblog/
rm /tmp/myblog-deploy.tar.gz

# 安装生产依赖
cd /opt/myblog
npm install --omit=dev

# 创建 .env（AI 聊天用）
cp .env.example .env
vim .env   # 填入 DeepSeek API Key
```

#### 2.3 安装配置 Nginx

```bash
dnf install -y nginx

# 写入配置（deploy/nginx-blog.conf 的内容）
vim /etc/nginx/conf.d/blog.conf
```

粘贴 `deploy/nginx-blog.conf` 的内容，然后：

```bash
nginx -t                          # 测试配置
systemctl enable nginx
systemctl start nginx
```

#### 2.4 安装 PM2 并启动博客

```bash
npm install -g pm2

# 创建配置文件
cat > /opt/myblog/ecosystem.config.cjs << 'EOF'
module.exports = {
  apps: [{
    name: 'myblog-api',
    script: 'server/index.js',
    cwd: '/opt/myblog',
    env: {
      NODE_ENV: 'production',
      API_PORT: '3001',
    },
    out_file: '/var/log/myblog/out.log',
    error_file: '/var/log/myblog/err.log',
    log_date_format: 'YYYY-MM-DD HH:mm:ss Z',
    max_memory_restart: '300M',
    autorestart: true,
  }],
};
EOF

# 启动
cd /opt/myblog
pm2 start ecosystem.config.cjs
pm2 save
pm2 startup systemd -u root --hp /root
```

---

## 三、开放防火墙端口

**这是最容易忘的一步！**

1. 登录 [腾讯云控制台](https://console.cloud.tencent.com/)
2. 进入 **轻量应用服务器** → 你的服务器
3. 点击 **防火墙** 标签
4. 点击 **添加规则** → 添加：

   | 应用类型 | 协议 | 端口 | 来源 |
   |---------|------|------|------|
   | HTTP    | TCP  | 80   | 0.0.0.0/0 |

> OpenClaw 的 18789 端口是 `bind: loopback`（仅本地可访问），**不需要**开放公网。

---

## 四、验证

```bash
# 在服务器上
pm2 status                              # 应该显示 myblog-api online
ss -tlnp | grep -E "80|3001|18789"      # 端口状态
curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1/   # 前端 HTTP 200
curl -s http://127.0.0.1:3001/api/posts | head -c 200      # API JSON 测试
```

预期输出：

```
80    → nginx (0.0.0.0:80)
3001  → node (Express, *:3001)
18789 → openclaw (127.0.0.1:18789, loopback)

pm2: myblog-api online | Nginx: active | curl: HTTP 200
```

> ⚠️ `nginx -t` 可能提示 `conflicting server name "_"` — 忽略即可，Nginx 默认配置中已有 `server_name _` 占位块，不影响 blog.conf 正常生效。

浏览器访问 **http://你的服务器IP** 确认页面加载。

---

## 五、运维命令速查

```bash
# === 博客 ===
pm2 status                  # 查看博客进程状态
pm2 logs myblog-api         # 实时日志
pm2 restart myblog-api      # 重启博客
pm2 stop myblog-api         # 停止博客

# === Nginx ===
systemctl status nginx      # Nginx 状态
systemctl reload nginx      # 重载配置（不中断服务）
systemctl restart nginx     # 重启 Nginx
tail -f /var/log/nginx/blog-access.log   # 访问日志

# === OpenClaw（保持现有方式）===
tail -f /tmp/openclaw/gateway.log        # Gateway 日志
kill -9 $(pgrep -f "openclaw gateway")   # 停止 Gateway
# 重启：用 crontab 里配置的启动命令

# === 系统 ===
df -h                       # 磁盘使用
free -h                     # 内存使用
htop                        # 系统监控（需安装: dnf install -y htop）
```

---

## 六、更新博客

改代码后重新部署：

```bash
# 在本地
cd ~/Desktop/myblog
npm run build
tar -czf /tmp/myblog-update.tar.gz dist/ server/ package.json
scp /tmp/myblog-update.tar.gz root@<IP>:/tmp/

# SSH 到服务器
ssh root@<IP>
cd /opt/myblog
tar -xzf /tmp/myblog-update.tar.gz
npm install --omit=dev          # 如果依赖有变化
pm2 restart myblog-api          # 重启 API
systemctl reload nginx          # 重载 Nginx（如果 nginx 配置有变）
```

---

## 七、常见问题

| 问题 | 原因 | 解决 |
|------|------|------|
| 浏览器访问不了 | 防火墙未开放 80 端口 | 腾讯云控制台 → 防火墙 → 添加 TCP:80 |
| 502 Bad Gateway | Express 没启动 | `pm2 status` 检查，`pm2 restart myblog-api` |
| AI 聊天不工作 | API Key 没配或构建时没 `.env` | 本地创建 `.env` 后重新 `npm run build` 部署 |
| `tsc -b` 报 TS6133 | 未使用的 import / 变量 | 删除未使用的导入和变量声明（ChatFloat、DiaryCard、BoardPage、HomePage、UserPage） |
| 日记/相册数据丢失 | `data/` 目录未持久化 | 数据在 `/opt/myblog/data/` 是 JSON 文件，备份这个目录 |
| Nginx 启动报错 | 配置语法错误 | `nginx -t` 检查具体错误行 |
| `conflicting server name "_"` | Nginx 默认配置已有占位 server 块 | 无害警告，忽略；blog.conf 正常工作 |
| 端口冲突 | 3001 被占用 | 修改 `/opt/myblog/.env` 中 `API_PORT`，同步改 nginx 配置 |
| 和 OpenClaw 冲突 | 不可能——不同端口 | 博客用 80/3001，OpenClaw 用 18789 |
| `.env` 配置丢失（SESSION_SECRET 等） | 部署脚本仅从 `.env.example` 复制 | 部署后手动 `scp .env root@IP:/opt/myblog/.env` 上传完整配置 |
| PM2 进程占内存持续增长 | 正常（Express + SQLite） | `max_memory_restart: '300M'` 已配置自动重启 |

---

## 八、磁盘空间管理

40GB SSD 对于你的场景完全够用，注意定期清理：

```bash
# 清理 npm 缓存
npm cache clean --force

# 清理旧日志（保留 7 天）
journalctl --vacuum-time=7d

# 检查大文件
du -sh /opt/myblog/*
du -sh /root/.openclaw/workspace/*
```

---

## 附录 A：AI 聊天安全增强（可选）

当前方案 API Key 会暴露在前端 JS 中。如果你希望更安全，可以在 Express 后端添加代理接口：

在 `server/index.js` 中添加：

```js
// AI Chat 代理（Key 保留在服务端）
app.post('/api/chat', async (req, res) => {
  const DEEPSEEK_KEY = process.env.DEEPSEEK_API_KEY; // 从环境变量读取
  const response = await fetch('https://api.deepseek.com/chat/completions', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${DEEPSEEK_KEY}`,
    },
    body: JSON.stringify({ ...req.body, stream: true }),
  });
  // 流式转发...
});
```

然后前端 `src/services/openai.ts` 改为请求 `/api/chat`。这样 API Key 只存在于服务器的环境变量中，不会泄露到浏览器。

> 对于个人博客来说，当前方案已经够用——毕竟只有你自己访问，DeepSeek 的 Key 也不是高价值目标。

---

## 附录 B：绑定域名（将来）

如果你以后有了域名（比如 `zebeer.cn`），只需修改 nginx 配置：

```nginx
server {
    listen 80;
    server_name zebeer.cn;  # 改为你的域名
    # ...其余不变
}
```

然后去域名 DNS 后台添加 A 记录指向服务器 IP。有域名后还可以用 Let's Encrypt 免费申请 HTTPS 证书：

```bash
dnf install -y certbot python3-certbot-nginx
certbot --nginx -d zebeer.cn
```
