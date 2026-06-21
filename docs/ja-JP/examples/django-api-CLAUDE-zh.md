# Django REST API — 项目 CLAUDE.md

> 使用 PostgreSQL 和 Celery 的 Django REST Framework API 真实世界示例。
> 将其复制到项目根目录，并根据你的服务进行自定义。

## 项目概览

**技术栈:** Python 3.12+, Django 5.x, Django REST Framework, PostgreSQL, Celery + Redis, pytest, Docker Compose

**架构:** 按业务领域划分应用的领域驱动设计 (Domain-Driven Design)。API 层使用 DRF、异步任务使用 Celery、测试使用 pytest。所有端点均返回 JSON — 不涉及模板渲染。

## 核心规则

### Python 编码规范

- 所有函数签名都需添加类型提示 — 使用 `from __future__ import annotations`
- 不使用 `print()` 语句 — 使用 `logging.getLogger(__name__)`
- 字符串格式化使用 f-string，不使用 `%` 或 `.format()`
- 文件操作使用 `pathlib.Path` 而非 `os.path`
- 使用 isort 对导入进行排序：stdlib、第三方、本地（由 ruff 强制）

### 数据库

- 所有查询使用 Django ORM — 原始 SQL 仅限 `.raw()` 与参数化查询
- 迁移文件需提交到 git — 生产环境绝对不使用 `--fake`
- 使用 `select_related()` 和 `prefetch_related()` 防止 N+1 查询
- 所有模型需包含 `created_at` 和 `updated_at` 自动字段
- 在 `filter()`、`order_by()` 或 `WHERE` 子句中使用的字段需添加索引

```python
# 反面示例: N+1 查询
orders = Order.objects.all()
for order in orders:
    print(order.customer.name)  # 每次循环都会查询数据库

# 正面示例: 通过 JOIN 实现单次查询
orders = Order.objects.select_related("customer").all()
```

### 认证

- 使用 `djangorestframework-simplejwt` 实现 JWT — 访问令牌（15分钟）+ 刷新令牌（7天）
- 所有视图需设置权限类 — 不依赖默认值
- 以 `IsAuthenticated` 为基础，对象级访问使用自定义权限
- 启用令牌黑名单机制用于登出

### 序列化器

- 简单 CRUD 使用 `ModelSerializer`，复杂验证使用 `Serializer`
- 当输入输出结构不同时，分离读写序列化器
- 验证在序列化器层进行，不在视图中进行 — 视图应保持轻量

```python
class CreateOrderSerializer(serializers.Serializer):
    product_id = serializers.UUIDField()
    quantity = serializers.IntegerField(min_value=1, max_value=100)

    def validate_product_id(self, value):
        if not Product.objects.filter(id=value, active=True).exists():
            raise serializers.ValidationError("Product not found or inactive")
        return value

class OrderDetailSerializer(serializers.ModelSerializer):
    customer = CustomerSerializer(read_only=True)
    product = ProductSerializer(read_only=True)

    class Meta:
        model = Order
        fields = ["id", "customer", "product", "quantity", "total", "status", "created_at"]
```

### 错误处理

- 使用 DRF 异常处理器实现一致的错误响应
- 在 `core/exceptions.py` 中定义业务逻辑的自定义异常
- 不向客户端暴露内部错误的详细信息

```python
# core/exceptions.py
from rest_framework.exceptions import APIException

class InsufficientStockError(APIException):
    status_code = 409
    default_detail = "Insufficient stock for this order"
    default_code = "insufficient_stock"
```

### 代码风格

- 代码和注释中不使用 emoji
- 最大行长度: 120 字符（由 ruff 强制）
- 类: PascalCase，函数/变量: snake_case，常量: UPPER_SNAKE_CASE
- 视图保持轻量 — 业务逻辑放在服务函数或模型方法中

## 文件结构

```
config/
  settings/
    base.py              # 通用配置
    local.py             # 开发环境覆盖（DEBUG=True）
    production.py        # 生产环境配置
  urls.py                # 根 URL 配置
  celery.py              # Celery 应用配置
apps/
  accounts/              # 用户认证、注册、资料
    models.py
    serializers.py
    views.py
    services.py          # 业务逻辑
    tests/
      test_views.py
      test_services.py
      factories.py       # Factory Boy 工厂
  orders/                # 订单管理
    models.py
    serializers.py
    views.py
    services.py
    tasks.py             # Celery 任务
    tests/
  products/              # 商品目录
    models.py
    serializers.py
    views.py
    tests/
core/
  exceptions.py          # 自定义 API 异常
  permissions.py         # 共享权限类
  pagination.py          # 自定义分页
  middleware.py          # 请求日志、耗时统计
  tests/
```

## 核心模式

### 服务层

```python
# apps/orders/services.py
from django.db import transaction

def create_order(*, customer, product_id: uuid.UUID, quantity: int) -> Order:
    """创建订单，包含库存验证和支付保留。"""
    product = Product.objects.select_for_update().get(id=product_id)

    if product.stock < quantity:
        raise InsufficientStockError()

    with transaction.atomic():
        order = Order.objects.create(
            customer=customer,
            product=product,
            quantity=quantity,
            total=product.price * quantity,
        )
        product.stock -= quantity
        product.save(update_fields=["stock", "updated_at"])

    # 异步: 发送确认邮件
    send_order_confirmation.delay(order.id)
    return order
```

### 视图模式

```python
# apps/orders/views.py
class OrderViewSet(viewsets.ModelViewSet):
    permission_classes = [IsAuthenticated]
    pagination_class = StandardPagination

    def get_serializer_class(self):
        if self.action == "create":
            return CreateOrderSerializer
        return OrderDetailSerializer

    def get_queryset(self):
        return (
            Order.objects
            .filter(customer=self.request.user)
            .select_related("product", "customer")
            .order_by("-created_at")
        )

    def perform_create(self, serializer):
        order = create_order(
            customer=self.request.user,
            product_id=serializer.validated_data["product_id"],
            quantity=serializer.validated_data["quantity"],
        )
        serializer.instance = order
```

### 测试模式（pytest + Factory Boy）

```python
# apps/orders/tests/factories.py
import factory
from apps.accounts.tests.factories import UserFactory
from apps.products.tests.factories import ProductFactory

class OrderFactory(factory.django.DjangoModelFactory):
    class Meta:
        model = "orders.Order"

    customer = factory.SubFactory(UserFactory)
    product = factory.SubFactory(ProductFactory, stock=100)
    quantity = 1
    total = factory.LazyAttribute(lambda o: o.product.price * o.quantity)

# apps/orders/tests/test_views.py
import pytest
from rest_framework.test import APIClient

@pytest.mark.django_db
class TestCreateOrder:
    def setup_method(self):
        self.client = APIClient()
        self.user = UserFactory()
        self.client.force_authenticate(self.user)

    def test_create_order_success(self):
        product = ProductFactory(price=29_99, stock=10)
        response = self.client.post("/api/orders/", {
            "product_id": str(product.id),
            "quantity": 2,
        })
        assert response.status_code == 201
        assert response.data["total"] == 59_98

    def test_create_order_insufficient_stock(self):
        product = ProductFactory(stock=0)
        response = self.client.post("/api/orders/", {
            "product_id": str(product.id),
            "quantity": 1,
        })
        assert response.status_code == 409

    def test_create_order_unauthenticated(self):
        self.client.force_authenticate(None)
        response = self.client.post("/api/orders/", {})
        assert response.status_code == 401
```

## 环境变量

```bash
# Django
SECRET_KEY=
DEBUG=False
ALLOWED_HOSTS=api.example.com

# 数据库
DATABASE_URL=postgres://user:pass@localhost:5432/myapp

# Redis（Celery 代理 + 缓存）
REDIS_URL=redis://localhost:6379/0

# JWT
JWT_ACCESS_TOKEN_LIFETIME=15       # 分钟
JWT_REFRESH_TOKEN_LIFETIME=10080   # 分钟（7天）

# 邮件
EMAIL_BACKEND=django.core.mail.backends.smtp.EmailBackend
EMAIL_HOST=smtp.example.com
```

## 测试策略

```bash
# 运行所有测试
pytest --cov=apps --cov-report=term-missing

# 运行特定应用的测试
pytest apps/orders/tests/ -v

# 并行运行
pytest -n auto

# 仅运行上次失败的测试
pytest --lf
```

## ECC 工作流

```bash
# 规划
/plan "Add order refund system with Stripe integration"

# 使用 TDD 开发
/tdd                    # 基于 pytest 的 TDD 工作流

# 审查
/python-review          # Python 专属代码审查
/security-scan          # Django 安全审计
/code-review            # 通用质量检查

# 验证
/verify                 # 构建、代码检查、测试、安全扫描
```

## Git 工作流

- `feat:` 新功能，`fix:` 错误修复，`refactor:` 代码重构
- 从 `main` 创建功能分支，需要 PR
- CI: ruff（代码检查 + 格式化）、mypy（类型检查）、pytest（测试）、safety（依赖检查）
- 部署: 通过 Kubernetes 或 Railway 管理 Docker 镜像
