# FitLife — Фітнес-клуб

Навчальний вебсайт для лабораторної роботи №8, варіант 6.

## Локальний запуск через Docker

```bash
docker build -t fitness-club .
docker run --name fitness-club -d -p 8080:80 fitness-club
```

Відкрити у браузері: http://localhost:8080

Зупинити та видалити контейнер:

```bash
docker stop fitness-club
docker rm fitness-club
```
