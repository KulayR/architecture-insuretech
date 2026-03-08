# Часть 1. Масштабирование по утилизации памяти

Автоматическое масштабирование приложения при превышении 80% утилизации оперативной памяти (от лимита 30Mi). Максимум 10 реплик.

## Файлы

| Файл              | Описание                                 |
|-------------------|------------------------------------------|
| `deployment.yaml` | Deployment: 1 реплика, лимит памяти 30Mi |
| `service.yaml`    | Service типа NodePort (80 → 8080)        |
| `hpa.yaml`        | HPA по memory, target 80%, max 10 реплик |
| `locustfile.py`   | Сценарий нагрузочного тестирования       |

## Предварительные требования

- [Minikube](https://minikube.sigs.k8s.io/docs/start/)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [Locust](https://docs.locust.io/en/stable/installation.html) (`pip install locust`)

## Запуск

```bash
# 1. Запуск кластера
minikube start
minikube addons enable metrics-server

# 2. Загрузка образа (для Apple Silicon)
docker pull --platform linux/amd64 ghcr.io/yandex-practicum/scaletestapp:latest
minikube image load ghcr.io/yandex-practicum/scaletestapp:latest

# 3. Применить манифесты
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f hpa.yaml

# 4. Проверить, что под запустился
kubectl get pods

# 5. Получить URL приложения
minikube service scaletestapp-service --url

# 6. Запустить нагрузочное тестирование
locust
# Открыть http://localhost:8089
# Указать URL из шага 5 как Host
# Задать количество пользователей и hatch rate, запустить тест

# 7. Наблюдать масштабирование
kubectl get hpa -w

# Или через дашборд
minikube dashboard
```

## Сброс

```bash
minikube delete
```