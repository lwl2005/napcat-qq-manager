# NapCat QQ 机器人管理面板

基于 NapCatQQ 的 QQ 机器人管理面板，支持：
- ✅ QQ 机器人登录（扫码）
- ✅ 群成员管理（进群验证、退群拉黑）
- ✅ Web UI 管理面板
- ✅ 持久化存储

## 快速部署

### Railway 部署

1. Fork 本仓库到你的 GitHub
2. 登录 https://railway.app
3. 点击 New Project -> Deploy from GitHub repo
4. 选择本仓库
5. 添加 Volume（挂载路径：/data）
6. 设置环境变量：NAPCAT_UID=1000, NAPCAT_GID=1000
7. 获取公网地址，访问 /webui

### 本地 Docker 部署

```bash
docker-compose up -d
```

访问 http://localhost:6099/webui

## 默认 Token

默认登录 Token：`napcat`

## 文档

详细部署说明请查看 [RAILWAY_DEPLOY.md](RAILWAY_DEPLOY.md)
