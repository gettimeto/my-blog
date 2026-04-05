# 部署指南

## SSH 密钥配置

在推送代码到 GitHub 之前，你需要添加 SSH 公钥到 GitHub：

### 公钥内容
```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIHnS8zqxeYTPU95AEaSvVKvmzziqBTWWT0p6+GTS6/QY gettimeto@github.com
```

### 添加步骤
1. 打开 https://github.com/settings/keys
2. 点击 "New SSH key"
3. 粘贴上面的公钥内容
4. 点击 "Add SSH key"

### 推送代码
添加 SSH 密钥后，运行以下命令推送：
```bash
cd /root/my-blog
git push origin master
```

## GitHub Pages 配置

### 方法 1：使用 GitHub Actions（推荐）

已经配置了 GitHub Actions 工作流，推送到 master 分支后会自动部署：

1. 推送代码到 master 分支
2. GitHub Actions 会自动构建并部署到 gh-pages 分支
3. 访问 `https://gettimeto.github.io/my-blog/`

### 方法 2：手动部署

```bash
cd /root/my-blog
hexo generate
hexo deploy
```

## 后台管理配置

### 启动后台管理服务

```bash
cd /root/my-blog
hexo admin
```

然后访问 http://localhost:4000/admin

### 登录凭据
- 用户名：`admin`
- 密码：需要生成（见下方）

### 生成密码哈希

使用以下命令生成新的密码哈希：

```bash
npx hexo-admin-password-hash
```

然后在 `_config.admin.yml` 中更新 `password_hash` 字段。

## MySQL 配置（可选）

如果你需要使用 MySQL 存储文章数据，需要：

1. 安装 MySQL 数据库
2. 创建数据库：
```sql
CREATE DATABASE hexo_blog CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

3. 在 `_config.admin.yml` 中配置数据库连接：
```yaml
database:
  host: localhost
  port: 3306
  user: root
  password: your_password
  name: hexo_blog
```

**注意**：Hexo 默认使用 Markdown 文件存储文章，MySQL 存储需要额外的插件支持。
推荐使用 Markdown 文件存储，简单且易于版本控制。

## 本地预览

```bash
cd /root/my-blog
hexo server
```

访问 http://localhost:4000

## 常用命令

```bash
# 创建新文章
hexo new post "文章标题"

# 创建自定义页面
hexo new custom "页面名称"

# 生成静态文件
hexo generate

# 启动本地服务器
hexo server

# 部署
hexo deploy

# 清理缓存
hexo clean

# 一键部署（生成 + 部署）
hexo clean && hexo generate && hexo deploy
```

## 自定义页面

已创建的自定义页面：
- `/about/` - 关于页面

创建新的自定义页面：
```bash
hexo new custom "contact"
```

然后在 `source/contact/index.md` 中编辑内容。

## 故障排查

### 推送失败：Permission denied (publickey)
- 确保 SSH 公钥已添加到 GitHub
- 检查 SSH 密钥权限：`chmod 600 ~/.ssh/id_ed25519`

### GitHub Actions 部署失败
- 检查仓库设置 -> Actions -> General，确保 Actions 已启用
- 查看 Actions 日志获取详细错误信息

### 本地预览正常但部署后样式丢失
- 运行 `hexo clean` 清理缓存
- 重新生成并部署：`hexo generate && hexo deploy`
