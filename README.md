# LifeDays

Україномовний Flask-застосунок для підрахунку кількості календарних днів від дати народження. Введена дата не зберігається.

## Docker
```bash
docker build -t lifedays:1.0 .
docker run -d --name lifedays -p 8080:8000 lifedays:1.0
```
Відкрийте http://localhost:8080. Перевірка стану: http://localhost:8080/health

## Тести
```bash
pip install -r requirements-dev.txt
pytest -q
```

## Публікація
GitHub Actions збирає Docker-образ і надсилає його в Docker Hub після push у main. Потрібні GitHub Actions secrets: DOCKERHUB_USERNAME та DOCKERHUB_TOKEN.
