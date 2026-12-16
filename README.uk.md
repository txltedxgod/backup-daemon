# backup-daemon

[English](README.md) · [Українська](README.uk.md)

Automated encrypted database backup daemon with S3/MinIO upload and retention management

## Швидкий старт

```bash
docker build -t backup-daemon .
docker run --rm backup-daemon
```

```bash
pip install -r requirements.txt
pytest
```

## Ліцензія

[MIT](LICENSE)
