# My Blog

这是一个使用 Hexo 搭建的静态博客，支持后台管理和自定义页面创建。

## 技术栈

- **博客框架**: Hexo 8.x
- **主题**: Fluid
- **后台管理**: hexo-admin
- **数据库**: MySQL (通过 hexo-admin 管理)
- **部署**: GitHub Pages

## 快速开始

### 安装依赖

```bash
npm install
```

### 启动本地服务器

```bash
hexo server
# 或者
npm run server
```

访问 http://localhost:4000

### 后台管理

启动后台管理服务：

```bash
hexo admin
```

访问 http://localhost:4000/admin 使用以下凭据登录：
- 用户名：`admin`
- 密码：请联系管理员获取

### 创建新文章

```bash
hexo new post "文章标题"
```

### 创建自定义页面

```bash
hexo new custom "页面名称"
```

### 生成静态文件

```bash
hexo generate
# 或者
npm run build
```

### 部署到 GitHub Pages

```bash
hexo deploy
# 或者
npm run deploy
```

## 目录结构

```
my-blog/
├── _config.yml          # 站点配置
├── _config.admin.yml    # 后台管理配置
├── package.json         # 依赖配置
├── scaffolds/           # 模板目录
│   ├── post.md         # 文章模板
│   ├── page.md         # 页面模板
│   └── custom.md       # 自定义页面模板
├── source/              # 源文件目录
│   ├── _posts/         # 文章目录
│   ├── about/          # 关于页面
│   ├── categories/     # 分类目录
│   └── tags/           # 标签目录
└── themes/              # 主题目录
```

## 自定义页面

本博客支持创建自定义页面，目前支持的页面类型：

1. **关于页面** (`/about/`)
2. **分类页面** (`/categories/`)
3. **标签页面** (`/tags/`)
4. **自定义页面** (使用 `hexo new custom <page-name>`)

## MySQL 数据存储

hexo-admin 插件支持将文章数据存储在 MySQL 数据库中。

配置 MySQL 需要在 `_config.admin.yml` 中添加数据库配置：

```yaml
database:
  host: localhost
  port: 3306
  user: root
  password: your_password
  name: hexo_blog
```

## 链接

- [Hexo 官方文档](https://hexo.io/docs/)
- [Fluid 主题文档](https://fluid-dev.com/)
- [hexo-admin 插件](https://github.com/jaredly/hexo-admin)
