# FineSauces

[English version](#english)

一个基于 Django 开发的酱料/商品展示与购物车学习项目。项目支持商品分类浏览、商品详情、匿名评价和基于 Session 的购物车功能。

> 这是个人学习过程中的源码，具体参考书籍已无法确认，因此不标注未经核实的书名或作者。

## 功能简介

- 按分类浏览商品并查看商品详情、价格和图片
- 匿名提交商品评分与评价，并查看商品平均评分
- 基于 Django Session 的购物车，支持添加商品、修改数量、移除商品和计算总价
- Django 管理后台维护商品和分类
- 开发模式下提供媒体文件访问

## 技术栈

- Python、Django 3.1
- PostgreSQL（项目描述的目标数据库；本地也可配置 SQLite）
- HTML、Django Template
- Pillow（图片字段处理）

## 项目结构

```text
.
├── README.md
├── manage.py
├── finesauces_project/       # Django 配置、URL 和上下文处理器
├── listings/                 # 商品分类、商品、评价及页面
└── cart/                     # 基于 Session 的购物车
```

主要模型：`Category`（商品分类）、`Product`（商品）和 `Review`（商品评价）。

## 本地运行

### 环境准备

建议使用与 Django 3.1 兼容的 Python 环境。仓库没有依赖清单，可先安装主要依赖：

```bash
python -m venv .venv

# macOS / Linux
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1

python -m pip install "Django==3.1.14" Pillow psycopg2-binary
```

### 配置

项目会尝试导入 `finesauces_project/local_settings.py`，但此文件不在仓库中。请自行创建该文件并设置 `SECRET_KEY`、数据库配置等。SQLite 配置示例：

```python
SECRET_KEY = "replace-with-a-local-development-secret"
DEBUG = True
ALLOWED_HOSTS = ["127.0.0.1", "localhost"]

DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.sqlite3",
        "NAME": BASE_DIR / "db.sqlite3",
    }
}
```

如使用 PostgreSQL，请配置对应的数据库名称、用户、密码和主机，并确保数据库已创建。

### 初始化并启动

在仓库根目录执行：

```bash
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

- 商品首页：<http://127.0.0.1:8000/>
- 购物车：<http://127.0.0.1:8000/cart/>
- 管理后台：<http://127.0.0.1:8000/admin/>

运行测试：

```bash
python manage.py test
```

## 数据与安全说明

商品图片保存在 `media/products/`；开发环境中，`DEBUG=True` 时提供媒体文件访问。购物车内容由 Django Session 保存。

这是学习项目，当前配置不应直接用于生产环境。部署前请关闭 `DEBUG`、安全管理密钥、设置 `ALLOWED_HOSTS`，并配置生产级数据库、静态文件和媒体文件存储。仓库没有包含 `requirements.txt`；建议将验证过的依赖版本记录下来。

---

<a id="english"></a>

# English

FineSauces is a Django learning project for browsing sauce products and managing a shopping cart. It includes product categories and details, anonymous reviews, and a session-based cart.

> This source code was created while learning from a book, but the book title is no longer known. No unverified book or author attribution is made here.

## Features

- Browse products by category and view product details, prices, and images
- Submit anonymous product ratings and reviews; calculate average ratings
- Session-based shopping cart with add, quantity update, removal, and total calculation
- Manage products and categories in the Django admin site
- Serve uploaded media files during development

## Tech stack

- Python and Django 3.1
- PostgreSQL (the project's stated target database; SQLite can also be configured locally)
- HTML and Django Templates
- Pillow for image fields

## Project structure

```text
.
├── README.md
├── manage.py
├── finesauces_project/       # Django settings, URLs, and context processors
├── listings/                 # Product categories, products, reviews, and pages
└── cart/                     # Session-based shopping cart
```

Main models are `Category`, `Product`, and `Review`.

## Run locally

### Prerequisites and dependencies

Use a Python version compatible with Django 3.1. The repository does not include a dependency file; install the main packages with:

```bash
python -m venv .venv

# macOS / Linux
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1

python -m pip install "Django==3.1.14" Pillow psycopg2-binary
```

### Configuration

The project attempts to import `finesauces_project/local_settings.py`, which is not included in the repository. Create it locally and configure `SECRET_KEY`, the database, and other environment-specific settings. Example SQLite configuration:

```python
SECRET_KEY = "replace-with-a-local-development-secret"
DEBUG = True
ALLOWED_HOSTS = ["127.0.0.1", "localhost"]

DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.sqlite3",
        "NAME": BASE_DIR / "db.sqlite3",
    }
}
```

For PostgreSQL, configure the database name, user, password, and host, and make sure the database exists.

### Initialize and run

From the repository root:

```bash
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

- Product home: <http://127.0.0.1:8000/>
- Shopping cart: <http://127.0.0.1:8000/cart/>
- Admin site: <http://127.0.0.1:8000/admin/>

Run tests with:

```bash
python manage.py test
```

## Data and security notes

Product images are stored under `media/products/`. Uploaded media is served by the development configuration when `DEBUG=True`. Cart data is stored in Django sessions.

This is a learning project and its current configuration is not production-ready. Before deployment, turn off `DEBUG`, protect the secret key, configure `ALLOWED_HOSTS`, and set up production-grade database, static-file, and media storage. The repository does not include `requirements.txt`; consider recording verified dependency versions.
