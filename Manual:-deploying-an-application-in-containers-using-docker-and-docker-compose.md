# Развертывание приложения в контейнерах при помощи docker и docker compose #

#### Программные требования ##

+ java 14+ (jdk)
+ maven 3.6+
+ docker 20
+ docker compose 2.5

#### Инструкция ####

Запустить скрипт dc-deploy.sh в каталоге проекта или выполнить все его команды в ручном режиме.

+ перейти в каталог проекта
+ очистить target
```
mvn clean
```
+ пересобрать пакет
```
mvn package -Dmaven.test.skip=true
```
+ собрать docker-образ проекта
```
docker build -t shortcut .
```
+ запустить сборку образов на выполнение
```
docker compose up
```