# FineSauces

一个基于 Django 开发的酱料/商品展示与购物车学习项目。项目支持商品分类浏览、商品详情、匿名评价和基于 Session 的购物车功能。

> 这是个人学习过程中的源码，具体参考书籍已无法确认，因此 README 中不标注未经核实的书名或作者。

## 功能简介

- 按分类浏览商品
- 查看商品详情、价格和图片
- 匿名提交商品评分与评价
- 自动计算商品平均评分
- 基于 Django Session 的购物车
- 增加、修改数量、移除和清空购物车商品
- 购物车总价计算
- Django 管理后台维护商品和分类
- 开发模式下提供媒体文件访问

## 技术栈

- Python
- Django 3.1
- PostgreSQL（运行配置依赖 `local_settings.py`）
- SQLite（未配置数据库时可自行用于本地开发）
- HTML
- Django Template
- Pillow（图片字段处理）

## 项目结构

```text
.
├── README.md
├── manage.py
├── finesauces_project/
│   ├── settings.py          # 项目配置
│   ├── urls.py              # 根 URL 配置
│   ├── context_processors.py# 购物车上下文处理器
│   ├── wsgi.py
│   └── asgi.py
├── listings/                # 分类、商品和评价
│   ├── models.py
│   ├── views.py
│   ├── forms.py
│   ├── urls.py
│   └── templates/
└── cart/                    # 基于 Session 的购物车
    ├── forms.py
    ├── views.py
    ├── urls.py
    └── templates/
```

主要模型：

- `Category`：商品分类，包含名称和 slug。
- `Product`：商品名称、分类、图片、描述、价格和库存状态。
- `Review`：商品评价，包含作者、评分和评价文本。

## 本地运行

### 1. 创建虚拟环境

```bash
python -m venv .venv
```

激活虚拟环境：

```bash
# macOS / Linux
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1
```

### 2. 安装依赖

仓库目前没有提供依赖清单。可先安装主要依赖：

```bash
python -m pip install "Django==3.1.14" Pillow psycopg2-binary
```

项目由 Django 3.1 代码生成。若运行在较新 Python 版本中遇到兼容性问题，建议使用与 Django 3.1 更匹配的 Python 环境。

建议将确认后的依赖和版本固化到 `requirements.txt`。

### 3. 配置本地设置

项目会尝试导入 `finesauces_project/local_settings.py`。仓库中未包含该文件，因此需要自行创建并配置数据库及密钥。例如：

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

如果使用 PostgreSQL，应将 `DATABASES` 修改为相应的 PostgreSQL 配置，并确保数据库和账号已经创建。

### 4. 初始化数据库

```bash
python manage.py migrate
python manage.py createsuperuser
```

### 5. 启动开发服务器

```bash
python manage.py runserver
```

访问：

- 商品首页：<http://127.0.0.1:8000/>
- 购物车：<http://127.0.0.1:8000/cart/>
- 管理后台：<http://127.0.0.1:8000/admin/>

## 数据与媒体文件

商品图片通过 `ImageField` 上传到 `media/products/`。在 `DEBUG=True` 时，项目会在开发服务器中提供媒体文件访问。

购物车使用 Django Session 存储，不使用数据库保存购物车记录。

## 测试

运行 Django 测试：

```bash
python manage.py test
```

## 现有实现说明

- 商品评价提交后会匿名保存，作者固定为 `Anonymous`。
- 购物车商品数量、价格和总价由 Session 中的数据计算。
- 商品和分类通过 slug 路径访问。
- 项目可能包含未完成或调试代码，例如购物车清空逻辑和视图中的打印语句。

## 安全提示

仓库目前没有完整的生产环境配置，且项目依赖本地配置文件提供密钥和数据库等信息。部署前应：

- 关闭 `DEBUG`
- 设置环境变量或独立密钥文件
- 明确配置 `ALLOWED_HOSTS`
- 使用受保护的 PostgreSQL 凭据
- 配置生产级静态文件和媒体文件存储
- 根据 Django 部署文档启用安全中间件和 HTTPS 设置
