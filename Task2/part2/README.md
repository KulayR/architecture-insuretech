# Часть 2. Масштабирование по RPS (запросы в секунду)

Автоматическое масштабирование на основании кастомной метрики `http_requests_per_second` из Prometheus. При превышении 10 RPS на под создаются новые реплики. Максимум 10 реплик.

## Файлы

| Файл                             | Описание                                          |
|----------------------------------|---------------------------------------------------|
| `deployment-v2.yaml`             | Deployment с аннотациями для Prometheus scraping  |
| `service.yaml`                   | Service типа NodePort (80 → 8080)                 |
| `prometheus-config.yaml`         | ConfigMap с конфигурацией Prometheus              |
| `prometheus-deployment.yaml`     | RBAC + Deployment + Service для Prometheus        |
| `prometheus-adapter-values.yaml` | Конфигурация Prometheus Adapter (values для Helm) |
| `hpa-rps.yaml`                   | HPA по метрике RPS, target 10 req/s на под        |
| `locustfile.py`                  | Сценарий нагрузочного тестирования                |

## Предварительные требования

- [Minikube](https://minikube.sigs.k8s.io/docs/start/)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [Helm](https://helm.sh/docs/intro/install/)
- [Locust](https://docs.locust.io/en/stable/installation.html) (`pip install locust`)

## Запуск

```bash
# 1. Запуск кластера
minikube start
minikube addons enable metrics-server

# 2. Загрузка образа (для Apple Silicon)
docker pull --platform linux/amd64 ghcr.io/yandex-practicum/scaletestapp:latest
minikube image load ghcr.io/yandex-practicum/scaletestapp:latest

# 3. Развернуть приложение
kubectl apply -f deployment-v2.yaml
kubectl apply -f service.yaml

# 4. Развернуть Prometheus
kubectl apply -f prometheus-config.yaml
kubectl apply -f prometheus-deployment.yaml

# 5. Дождаться запуска Prometheus
kubectl get pods -l app=prometheus

# 6. Проверить Prometheus UI
minikube service prometheus-service --url
# Перейти по URL → Status → Targets (scaletestapp должен быть UP)
# В разделе Graph ввести: http_requests_total

# 7. Установить Prometheus Adapter через Helm
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install prometheus-adapter prometheus-community/prometheus-adapter \
  -f prometheus-adapter-values.yaml

# 8. Проверить доступность custom metrics API
kubectl get --raw "/apis/custom.metrics.k8s.io/v1beta1" | python3 -m json.tool

# 9. Применить HPA по RPS
kubectl apply -f hpa-rps.yaml

# 10. Получить URL приложения
minikube service scaletestapp-service --url

# 11. Запустить нагрузочное тестирование
locust
# Открыть http://localhost:8089
# Указать URL из шага 10 как Host
# Задать количество пользователей и hatch rate, запустить тест

# 12. Наблюдать масштабирование
kubectl get hpa -w

# Или через дашборд
minikube dashboard
```

## Сброс

```bash
helm uninstall prometheus-adapter
kubectl delete -f hpa-rps.yaml
kubectl delete -f prometheus-deployment.yaml
kubectl delete -f prometheus-config.yaml
kubectl delete -f deployment-v2.yaml
kubectl delete -f service.yaml

# Или полный сброс кластера
minikube delete
```