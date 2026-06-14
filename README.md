# Домашнее задание к занятию "`Настройка приложений и управление доступом в Kubernetes`" - `Белов Михаил`

### Примерное время выполнения задания

120 минут

### Цель задания

Научиться:

- Настраивать конфигурацию приложений с помощью **ConfigMaps** и **Secrets**
- Управлять доступом пользователей через **RBAC**

Это задание поможет вам освоить ключевые механизмы Kubernetes для работы с конфигурацией и безопасностью. Эти навыки необходимы для уверенного администрирования кластеров в реальных проектах. На практике навыки используются для:

- Хранения чувствительных данных (Secrets)
- Гибкого управления настройками приложений (ConfigMaps)
- Контроля доступа пользователей и сервисов (RBAC)

------

## Подготовка

### Чеклист готовности

- Установлен Kubernetes (MicroK8S, Minikube или другой)

![MicroK8s version](./img/mk8s_vers.png)

- Установлен kubectl

![Kubectl version](./img/kctl_vrs.png)

- Редактор для YAML-файлов (VS Code, Vim и др.)

![VS Code version](./img/vsc_vrs.png)

- Утилита `openssl` для генерации сертификатов

![OpenSSL version](./img/opssl_vrs.png)

------

### Инструменты, которые пригодятся для выполнения задания

1. [Инструкция](https://microk8s.io/docs/getting-started) по установке MicroK8S
2. [Инструкция](https://minikube.sigs.k8s.io/docs/start/) по установке Minikube
3. [Инструкция](https://kubernetes.io/docs/tasks/tools/) по установке kubectl
4. [Инструкция](https://marketplace.visualstudio.com/items?itemName=ms-kubernetes-tools.vscode-kubernetes-tools) по установке VS Code

### Дополнительные материалы, которые пригодятся для выполнения задания

1. [Описание](https://kubernetes.io/docs/concepts/configuration/secret/) Secret.
2. [Описание](https://kubernetes.io/docs/concepts/configuration/configmap/) ConfigMap.
3. [Описание](https://github.com/wbitt/Network-MultiTool) Multitool.
4. [Описание](https://kubernetes.io/docs/reference/access-authn-authz/rbac/) RBAC.
5. [Пользователи и авторизация RBAC в Kubernetes](https://habr.com/ru/company/flant/blog/470503/).
6. [RBAC with Kubernetes in Minikube](https://medium.com/@HoussemDellai/rbac-with-kubernetes-in-minikube-4deed658ea7b).

------

## Задание 1: Работа с ConfigMaps

### Задача

Развернуть приложение (nginx + multitool), решить проблему конфигурации через ConfigMap и подключить веб-страницу.

### **Шаги выполнения**
1. **Создать Deployment** с двумя контейнерами
   - `nginx`
   - `multitool`
3. **Подключить веб-страницу** через ConfigMap
4. **Проверить доступность**

- Запуск Deployment с подключенным ConfigMap:
```
alias k=kubectl
k apply -f configmap-web.yaml
k apply -f deployment.yml
```
- Проверка доступности Pod:

![Pod is running](./img/pod_runs.png)

- Поднять [сервис](deploy_svc.yml) для доступа к контейнерам Deployment:
```
k apply -f deploy_svc.yml
```
### **Что сдать на проверку**
- Манифесты:
  - [deployment.yaml](deployment.yml)
  - [configmap-web.yaml](configmap-web.yaml)
- Скриншот вывода `curl` или браузера

![Curl Nginx/Multitool](./img/curl_nodeport.png)

---
## **Задание 2: Настройка HTTPS с Secrets**  
### **Задача**  
Развернуть приложение с доступом по HTTPS, используя самоподписанный сертификат.

### **Шаги выполнения**  
1. **Сгенерировать SSL-сертификат**
```bash
openssl req -x509 -newkey rsa:4096 -nodes \
  -keyout localhost.key \
  -out localhost.crt \
  -days 365 \
  -subj "/CN=localhost" \
  -addext "subjectAltName=DNS:localhost,DNS:*.localhost,IP:127.0.0.1"
```
![Openssl generate](./img/opnssl.png)

2. **Создать Secret**

- Преобразовать сертификат и ключ в base64-формат:
```
cat tls.crt | base64 -w 0
cat tls.key | base64 -w 0
```
- Создать Secret:
```
k apply -f secret-tls.yml
```
![Secret create](./img/secret.png)

3. **Настроить Ingress**

[Файл Ingress](ingress.yml)

4. **Проверить HTTPS-доступ**

![Curl ingress](./img/curl_ingress.png)

### **Что сдать на проверку**  
- Манифесты:
  - `secret-tls.yaml`
  - `ingress-tls.yaml`
- Скриншот вывода `curl -k`

---

## Задание 3: Настройка RBAC

### Задача

Создать пользователя с ограниченными правами (только просмотр логов и описания подов).

### Шаги выполнения

1. **Включите RBAC в microk8s**
```bash
microk8s enable rbac
```
![RBAC enable](./img/rbac_enbl.png)

2. **Создать SSL-сертификат для пользователя**
- Копировать CA-сертификат и CA-ключ из кластера в текущую директорию:
```
cp /var/snap/microk8s/current/certs/ca.crt .
cp /var/snap/microk8s/current/certs/ca.key .
```
- Создать ключ и сертификат для пользователя `developer`
```bash
openssl genrsa -out developer.key 2048
openssl req -new -key developer.key -out developer.csr -subj "/CN=developer"
openssl x509 -req -in developer.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out developer.crt -days 365
```
![Crt and key generate](./img/crt_key_gen.png)

- Создание пользователя `developer`:
```
kubectl config set-credentials developer --client-certificate=developer.crt --client-key=developer.key --embed-certs=true
```
- Создать контекст developer в кластере microk8s-cluster для пользователя developer:
```
kubectl config set-context developer --cluster=microk8s-cluster --user=developer
```
- Проверка конфигурации:
```
cat ~/.kube/config
```
![Kube config](./img/kube_conf.png)

3. **Создать Role (только просмотр логов и описания подов) и RoleBinding**

[Файл описывающий роль](./role.yml)
[Файл описывающий привязку роли к пользователю](./role-binding.yml)
- Создание роли и ее привязка к пользователю developer:
```
k apply -f role.yml
k apply -f role-binding.yml
```
- Переключение на контекст пользователя netology:
```
kubectl config use-context developer
```

4. **Проверить доступ**
- Просмотр подов и логов разрешен, нод - нет:
![developer role](./img/developer_role.png)

### **Что сдать на проверку**  
- Манифесты:
  - `role-pod-reader.yaml`
  - `rolebinding-developer.yaml`
- Команды генерации сертификатов
- Скриншот проверки прав (`kubectl get pods --as=developer`)
![Get pods as developer](./img/get_pods_as_developer.png)
---