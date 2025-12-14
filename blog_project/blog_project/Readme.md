# Django 博客项目 (Blog Project)

这是一个基于 Django 框架开发的 Web 博客应用程序。该项目不仅实现了基础的博客增删改查功能，还集成了用户认证系统和对象级权限控制，确保数据的安全性和私有性。

## 📋 功能特性

### 实验一：基础博客系统
- **数据模型**：拥有 `BlogPost` 模型，包含标题、正文和发布日期。
- **文章展示**：主页按时间倒序展示所有博客文章。
- **表单处理**：利用 `ModelForm` 实现了新文章发布和现有文章编辑功能。
- **后台管理**：完整的 Django Admin 后台，支持超级用户管理所有数据。

### 实验二：受保护的博客 (User Authentication & Permissions)
- **用户关联**：每篇博文都与特定的用户账号绑定。
- **用户认证**：集成了登录 (Login) 和注销 (Logout) 系统。
- **权限控制**：
  - **访问限制**：未登录用户无法访问发布页面（自动跳转至登录页）。
  - **编辑保护**：只有文章的作者本人可以看到“编辑”按钮并修改文章。
  - **后端校验**：在视图层实现了严格的逻辑检查，防止非作者通过 URL 强行访问编辑接口（返回 404 错误）。
  
-----

## 🛠️ 技术栈
- Python 3.13
- Django 6.0
- SQLite (默认数据库)
- HTML5 / CSS3 (基础样式)

-----

## 🚀 快速开始

### 1. 克隆或下载项目
确保你已经拥有源代码。

### 2. 创建并激活虚拟环境 (可选但推荐)
```bash
python -m venv ll_env
````
# Windows
```bash
ll_env\Scripts\activate
````
# macOS/Linux
```bash
source ll_env/bin/activate
````

### 3.安装依赖
```bash
pip install django
````

### 4. 数据库迁移
初始化数据库表结构：
```bash
python manage.py migrate
````

### 5.创建管理员账号
为了访问后台管理界面（Admin Site），您需要创建一个超级用户：
```bash
python manage.py createsuperuser
````

### 6.启动开发服务器
```bash
python manage.py runserver
````

### 7. 访问应用
前台主页：http://127.0.0.1:8000/

后台管理：http://127.0.0.1:8000/admin/

-----
## 📂 项目结构
```bash
blog_project/
├── manage.py           # Django 项目管理工具
├── blog_project/       # 项目核心配置
│   ├── settings.py     # 配置文件 (注册 App, 数据库配置, 静态文件等)
│   ├── urls.py         # 全局路由配置
│   └── wsgi.py
└── blogs/              # 博客应用 (App)
    ├── admin.py        # 后台管理注册
    ├── models.py       # 数据模型 (BlogPost)
    ├── views.py        # 视图函数 (逻辑处理)
    ├── forms.py        # 表单定义 (ModelForm)
    ├── urls.py         # 应用级路由
    └── templates/      # HTML 模板文件
        ├── blogs/      # 博客页面 (index.html, new_post.html, etc.)
        └── registration/ # 用户认证页面 (login.html)
 ````       
 
 -----

 ##  📝 实验总结
 本项目完整实现了从数据建模到前端页面渲染的全流程开发。

核心难点：依靠理解Django的MVT架构以及如何通过request.user实现数据与用户的关联。

安全机制：重点解决了多用户环境下的数据隔离问题，通过@login_required和Http404异常处理，保证了系统的安全性。