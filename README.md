# Локальная разработка в Kubernetes (Minikube)

Настраиваем горячую перезагрузку кода для интерпретируемых языков на примере Python.  

Изменения в коде автоматически применяются без пересборки образов.

## Предварительные требования

Minikube  
Docker  
kubectl  

## 1. Запускаем minikube

```bash
minikube start
```

Проверяем работоспособность:

```bash
kubectl get po -A
```

Ожидаемый результат:

```bash
kube-system   coredns-66bff467f8-mwqh4           1/1     Running   0          5m
kube-system   etcd-minikube                      1/1     Running   0          5m
kube-system   kube-apiserver-minikube            1/1     Running   0          5m
kube-system   kube-controller-manager-minikube   1/1     Running   0          5m
kube-system   kube-proxy-mq6g6                   1/1     Running   0          5m
kube-system   kube-scheduler-minikube            1/1     Running   0          5m
kube-system   storage-provisioner                1/1     Running   0         5m
```

## 2. Запуск приложения с горячей перезагрузкой

### 2.1 Настройка окружения Docker. 

```bash
# Подключаемся к Docker демону Minikube
eval $(minikube docker-env)
```

### 2.2 Сборка Docker образа

```bash
docker build . -t myapp:dev
```

### 2.3 Монтирование кода (в отдельном терминале)

> ВАЖНО: Выполнять из директории `/app/`

```bash
minikube mount .:/app
```

### 2.4 Развертывание приложения в k8s

```bash
kubectl apply -f kube/
```

### 2.5 Проверяем что приложение запустилось

```bash
kubectl get pod
```

Ищем наш pod:
```bash
NAME                        READY   STATUS    RESTARTS   AGE
myapp-6575944596-7gqnh      1/1     Running   0          30s
```

### 2.6 Открытие приложения в браузере

```bash
minikube service myapp
```

Мы готовы к локальной разработке.

---

## 3. Работа с горячей перезагрузкой

### 3.1 Внесение изменений в код
Открываем файл `app.py` и вносим изменения:

```python
# Было:
return "Hello, World!"

# Стало:
return "Hello, Updated!"
```

Сохраняем файл.

### 3.2 Проверка обновления

Смотрим логи пода:

```bash
kubectl logs <pod_name>
```

Ищем в логах строки:

```bash
 * Detected change in '/app/app.py', reloading
 * Restarting with stat
```

Обновляем страницу в браузере - изменения должны отобразиться мгновенно.

## 4. Очистка

```bash
# Удаление приложения
kubectl delete -f kube/

# Остановка Minikube
minikube stop

# Полная очистка
minikube delete
```
