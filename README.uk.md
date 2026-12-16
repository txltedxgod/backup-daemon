# backup-daemon

[English](README.md) · [Українська](README.uk.md)

Scheduled backup daemon and CLI in **Python** that dumps PostgreSQL (`pg_dump`) and SQLite databases, compresses archives with gzip, encrypts them with AES-GCM (`cryptography`), uploads to S3/MinIO (`boto3`), and enforces retention.

---

## Quick Start

```bash
pip install -r requirements.txt
pip install -e .
python -m backup_daemon.main --config=config.example.yaml --once
```

### Docker

```bash
docker build -t backup-daemon .
docker run --rm -v $(pwd)/config.example.yaml:/etc/backup-daemon/config.yaml backup-daemon
```

## Testing & Linting

```bash
pip install -r requirements.txt pytest ruff
ruff check backup_daemon tests
pytest -v
```

## License

[MIT](LICENSE)
