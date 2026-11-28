# Практическая работа №9. Деплой Flask + Redis в Kubernetes (Minikube)

## Структура проекта
- flask_redis/ — исходный код приложения на Flask и Dockerfile (версии v1 и v5).
- flask_redis_k8s/ — манифесты Kubernetes:
  - flask.yml — Deployment на 5 реплик веб-приложения.
  - flask-service.yml — Service типа LoadBalancer (порт 8000 -> 5000).
  - redis.yml — Deployment для Redis.
  - redis-service.yml — Service типа ClusterIP для внутреннего DNS-доступа.
