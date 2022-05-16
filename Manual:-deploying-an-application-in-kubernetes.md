## Развертывание приложения в k8s minikube ##

#### Программные требования ####
+ docker 20+
+ kubectl 1.24+
+ minikube 1.24+
+ docker должен драйвером по умолчанию у minikube. Это можно сделать командой:
```
minikube config set driver docker
```

#### Инструкция ####
+ запустить minikube
```
minikube start
```
+ перейти в каталог проекта
+ запустить скрипт k8s-deploy.sh
+ дождаться завершения его работы и ссылки на сервис spring-boot