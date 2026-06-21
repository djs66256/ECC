---
name: django-celery
description: 使用 Django 和 Celery 进行异步任务处理。任务队列、Worker 管理、错误处理、调度。集成 Redis/RabbitMQ 消息代理。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Django + Celery 异步任务

Django 中的后台任务与异步处理。

## 使用时机

- 在后台执行邮件发送
- 调度繁重的处理任务
- 执行定时任务（日报、清理）
- 将外部 API 调用加入队列
- 协调复杂的工作流

## 设置

### 1. 安装 Celery

```bash
pip install celery redis
```

### 2. 定义任务

```python
from celery import shared_task

@shared_task
def send_email(recipient):
    # メール送信ロジック
    pass
```

### 3. 启动 Worker

```bash
celery -A myapp worker -l info
```

## 任务

### 异步执行

```python
send_email.delay(recipient)  # すぐにキューに追加、非同期実行
```

### 调度

```python
from celery.schedules import crontab

app.conf.beat_schedule = {
    'send-report-daily': {
        'task': 'app.tasks.send_report',
        'schedule': crontab(hour=9, minute=0),
    },
}
```

## 错误处理

- [ ] 实现重试逻辑
- [ ] 死信处理 (Dead Letter)
- [ ] 日志配置
- [ ] 监控配置 (Flower)

详细信息，请参阅文档。
