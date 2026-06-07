# NapCat QQ 机器人 - Railway 云端部署指南

## 🎯 方案说明

使用 Railway 部署 NapCat QQ 机器人，支持：
- ✅ 持久化存储（QQ 数据不会丢失）
- ✅ 免费额度（Trial 有 $5 免费额度）
- ✅ 全球访问
- ✅ 自动重启

---

## 🚀 部署步骤

### 第一步：注册 Railway 账号

1. 打开 https://railway.app
2. 点击 **Login** -> 使用 **GitHub 账号** 登录
3. 完成注册

### 第二步：创建项目

1. 登录后，点击 **New Project**
2. 选择 **Deploy from GitHub repo**
3. 选择你的仓库（需要先把代码推到 GitHub）

### 第三步：推送到 GitHub

在你的电脑上执行：

```bash
cd D:\桌面\tt\NapCatQQ

# 初始化 Git
git init
git add .
git commit -m "NapCat QQ 机器人"

# 创建 GitHub 仓库（需要先在 GitHub 网站创建）
# 然后执行：
git remote add origin https://github.com/你的用户名/napcat-qq-manager.git
git push -u origin main
```

### 第四步：配置 Railway

1. 在 Railway 项目中，点击你的服务
2. 进入 **Settings** -> **Networking**
3. 点击 **Generate Domain** 获取公网地址
4. 记下这个地址，格式类似：`https://napcat-xxx.up.railway.app`

### 第五步：添加持久化存储

1. 在 Railway 项目中，点击 **New** -> **Volume**
2. 选择 **Persistent Disk**
3. 设置挂载路径：`/data`
4. 点击 **Add**

### 第六步：设置环境变量

在 Railway 的 **Variables** 标签页添加：

```
NAPCAT_UID=1000
NAPCAT_GID=1000
```

### 第七步：部署

1. Railway 会自动构建和部署
2. 等待部署完成（约 3-5 分钟）
3. 点击 **View Logs** 查看日志

---

## 🔑 获取登录 Token

部署完成后，查看日志获取 Token：

1. 在 Railway 项目中，点击 **Logs** 标签页
2. 搜索 `Token` 或 `WebUI`
3. 默认 Token 是 `napcat`

---

## 🌐 访问管理面板

部署成功后，访问：
```
https://你的项目名.up.railway.app/webui
```

例如：`https://napcat-qq-manager.up.railway.app/webui`

---

## 📱 首次登录步骤

1. **打开管理面板**
   - 访问上面的 URL

2. **输入 Token**
   - 默认 Token：`napcat`
   - 或从日志中复制

3. **登录 QQ**
   - 首次登录会显示二维码
   - 使用你的 **QQ 小号** 扫码登录
   - 等待登录成功

4. **配置群管理**
   - 进入 **网络配置** -> 开启 HTTP/WebSocket
   - 进入 **系统配置** -> 开启进群验证和退群拉黑

---

## 💾 持久化存储说明

### 存储位置
- 持久化卷挂载到 `/data`
- QQ 数据保存在 `/data/.config/QQ`
- 配置文件保存在 `/data/napcat/config`
- 插件保存在 `/data/napcat/plugins`

### 数据备份
Railway 支持自动备份，可以在 Dashboard 中查看。

---

## ⚠️ 注意事项

1. **QQ 小号**：建议使用小号登录，避免主号被封
2. **免费额度**：Trial 有 $5 免费额度，足够使用一段时间
3. **网络要求**：需要稳定的网络连接到 QQ 服务器
4. **重启后**：服务重启后 QQ 需要重新登录（但数据会保留）
5. **存储限制**：免费版最大 0.5GB，Hobby 版 5GB

---

## 🔧 常见问题

### Q: 如何更新到最新版？
在 Railway Dashboard 点击 **Redeploy**

### Q: 如何查看实时日志？
在 Railway Dashboard 点击 **Logs**

### Q: 如何重启服务？
在 Railway Dashboard 点击 **Restart**

### Q: 存储满了怎么办？
升级到 Hobby 版（$5/月）获得更多存储空间

---

## 🎉 部署完成！

现在你有了一个：
- ✅ 免费部署的 QQ 机器人
- ✅ 持久化存储（数据不会丢失）
- ✅ 全球可访问的管理面板
- ✅ 支持进群验证和退群拉黑

**管理面板地址**：`https://你的项目名.up.railway.app/webui`
