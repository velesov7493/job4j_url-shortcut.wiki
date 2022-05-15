# Развертывание приложения в контейнерах при помощи docker и docker compose #

#### Программные требования ##

+ java 14+ (jdk)
+ maven 3.6+
+ docker 20
+ docker compose 2.5

#### Инструкция ####

1. Собрать проект
+ Перейти в каталог проекта
+ 
```
mvn clean
```
+ 
```
mvn package -Dmaven.test.skip=true
```
2. Собрать docker-образ проекта
+ 
```
docker build -t shortcut .
```
3. Запустить сборку образов на выполнение
+ 
```
docker compose up
```