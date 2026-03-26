# 张涵颖的个人主页

欢迎来到张涵颖的个人网站！这是一个文艺清新风格的个人主页，记录18岁青春的成长瞬间。

## 关于

这是一个用纯 HTML、CSS 和 JavaScript 构建的现代化个人网站。我通过这个平台分享我的成长历程、生活点滴和美好瞬间。

## 功能特性

- 📸 **相册展示** - 分类展示25张珍贵照片
- 👩 **个人介绍** - 18岁青春记录者的成长故事
- 📝 **博客分享** - 成长感悟和生活心得
- 📱 **社交媒体链接** - 小红书直达
- 🎨 **文艺清新风格** - 柔和优雅的视觉设计
- 📱 **响应式设计** - 完美适配移动设备

## 技术栈

- HTML5
- CSS3 (含动画和响应式设计)
- JavaScript (ES6+)
- 无需构建工具，开箱即用

## 本地预览

1. 克隆或下载此项目
2. 在浏览器中打开 `index.html`
3. 或使用本地服务器：
   ```bash
   # 使用 Python
   python -m http.server 8000

   # 使用 Node.js (需要安装 http-server)
   npx http-server
   ```
4. 在浏览器中访问 `http://localhost:8000`

## 项目结构

```
hanying-zhang/
├── index.html          # 主页
├── about.html          # 关于页面
├── gallery.html         # 相册页面
├── blog.html           # 博客页面
├── contact.html         # 联系页面
├── css/                # 样式文件
│   ├── main.css
│   └── responsive.css
├── js/                 # JavaScript 文件
│   └── main.js
├── data/               # 数据文件
│   └── photos.json      # 照片数据
├── assets/             # 静态资源
│   └── images/
│       ├── hero/         # 首页照片
│       ├── gallery/       # 相册照片
│       ├── birthday/      # 成人礼照片
│       ├── travel/        # 旅行照片
│       └── childhood/     # 童年照片
└── README.md           # 说明文档
```

## 内容管理

### 添加新照片

编辑 `data/photos.json` 文件，添加新的照片信息：

```json
{
  "id": 26,
  "filename": "new-photo.jpg",
  "title": "照片标题",
  "category": "daily",
  "description": "照片描述",
  "date": "2024-03-26"
}
```

然后将照片文件复制到 `assets/images/gallery/` 目录中。

### 修改个人信息

在各个 HTML 文件中搜索并替换以下内容：
- 姓名：张涵颖
- 年龄：18岁（3月）
- 学校：南宁市邕宁高级中学
- 小红书账号：https://xhslink.com/m/5KEQ7SWsLT3

## 照片分类

- **成人礼**：18岁成人礼，穿花裙子的照片
- **苏州园林**：苏州园林旅行照片
- **15-16岁**：15-16岁时期的青春记忆
- **日常**：日常生活中的小确幸

## 自定义

### 修改配色方案

编辑 `css/main.css` 文件中的 CSS 变量：

```css
:root {
    --primary: #FDF2F8;           /* 淡粉色 */
    --secondary: #E8F5E9;         /* 薄荷绿 */
    --tertiary: #E9D5FF;          /* 薰衣草紫 */
    /* ... 更多变量 */
}
```

### 修改个人信息

在各个 HTML 文件中搜索并替换以下内容：
- 姓名：张涵颖
- 邮箱：your-email@example.com
- 社交媒体链接
- 学校信息

## GitHub Pages 部署

### 方法一：直接上传（推荐）

1. 在 GitHub 上创建新仓库 `hanying-zhang`
2. 设置仓库为 Public
3. 进入仓库的 Settings → Pages
4. 在 Source 下选择 "Deploy from a branch"
5. 选择 "Branch: main" 和 "Folder: / (root)"
6. 点击 Save

然后使用 Git 上传代码：

```bash
# 进入网站目录
cd /Users/zhangletian/Desktop/website/hanying-zhang

# 初始化 Git
git init
git add .
git commit -m "Initial commit: Personal homepage for Hanying Zhang"

# 添加远程仓库
git remote add origin https://github.com/whwhey/hanying-zhang.git

# 推送到 GitHub
git branch -M main
git push -u origin main
```

### 方法二：GitHub Actions

创建 `.github/workflows/deploy.yml`：

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: .
```

### 自定义域名（可选）

1. 在根目录创建 `CNAME` 文件
2. 添加你的域名：`yourdomain.com`
3. 在域名提供商处配置 DNS

## 浏览器支持

- Chrome (最新版)
- Firefox (最新版)
- Safari (最新版)
- Edge (最新版)
- 移动浏览器

## 许可证

MIT License

## 联系方式

- 小红书：[https://xhslink.com/m/5KEQ7SWsLT3](https://xhslink.com/m/5KEQ7SWsLT3) (@cat)
- 学校：南宁市邕宁高级中学
- 年龄：18岁（3月）

---

**感谢访问！** ✨
