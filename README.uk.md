# backup-daemon

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/backup-daemon/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/backup-daemon/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Scheduled backup daemon and CLI in **Python** that dumps PostgreSQL (`pg_dump`) and SQLite databases, compresses archives with gzip, encrypts them with AES-GCM (`cryptography`), uploads to S3/MinIO (`boto3`), and enforces retention.

## Ключові особливості

- **Чітка структура на Python** — основні компоненти зосереджені в `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Автоматична перевірка** — локальні тести та GitHub Actions CI.

---

## Архітектура

```mermaid
flowchart LR
    CLI[Клієнт / HTTP] --> API[FastAPI / Точка входу]
    API --> SVC[Основна логіка та сховище]
```

## Структура проєкту

```text
.ruff_cache/ (0.17.5, CACHEDIR.TAG)
Dockerfile
backup_daemon/ (crypto.py, dumpers.py, main.py, storage.py)
config.example.yaml
pyproject.toml
requirements.txt
tests/ (test_backup_daemon.py)
```

## Швидкий старт

```bash
pip install -r requirements.txt && pip install -e .
python -m backup_daemon.main --config=config.example.yaml --once
```

### Docker

```bash
docker build -t backup-daemon .
```

## Тестування

```bash
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
