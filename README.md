# backup-daemon

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/backup-daemon/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/backup-daemon/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

- **Multi-Database Support:** Dumps PostgreSQL databases and hot-copies SQLite files safely.

## Highlights

- **Focused Python codebase** — structured around `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Automated verification** — includes local checks and GitHub Actions CI.

---

## Architecture

```mermaid
flowchart LR
    CLI[Client / HTTP] --> API[FastAPI / App Entrypoint]
    API --> SVC[Core Logic & Storage]
```

## Project layout

```text
.ruff_cache/ (0.17.5, CACHEDIR.TAG)
Dockerfile
backup_daemon/ (crypto.py, dumpers.py, main.py, storage.py)
config.example.yaml
pyproject.toml
requirements.txt
tests/ (test_backup_daemon.py)
```

## Quick start

```bash
pip install -r requirements.txt && pip install -e .
python -m backup_daemon.main --config=config.example.yaml --once
```

### Docker

```bash
docker build -t backup-daemon .
```

## Testing

```bash
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
