## MongoDB (NoSQL)

Выполните все этапы работы с проектом по примеру с [Nginx](/content/Docker/ImageLibrary/Nginx.md)

> Никогда в разработке не используйте русские имена файлов и каталогов!

> Никогда в разработке не используйте пробелы и спец.символы в именах файлов и каталогов!

> Создание проекта лучше начать с "чистого листа", предварительно остановив и удалив все другие контейнеры и образы!

1. Запуск **MongoDB**

в **Windows Powershell**
```shell
docker run -d `
  --name my-mongo `
  -p 27017:27017 `
  mongo:latest
```

> Если эта команда в Powershell не работает, то удалите из кода апострофы `

в **Git-Bash/Linux/WSL 2.0/Mac**
```shell
docker run -d \
  --name my-mongo \
  -p 27017:27017 \
  mongo:latest
```
![1](/Docker/img/2026-11-30_08-49-20.png)

2. Подключиться через shell
```shell
docker exec -it my-mongo mongosh
```
![2](/Docker/img/2026-11-30_08-49-20.png)

Повыполняйте какие-нибудь команды в этой БД для проверки и пришлите скрины

Посмотреть базы данных
```shell
show dbs
```
![3](/Docker/img/2026-11-30_08-49-51.png)

Создать/переключиться на базу
```shell
use myapp
```
Создать коллекцию и вставить документ
```shell
db.users.insertOne({ name: "Tsu", age: 17, city: "Iacon" })
```
Найти документы
```shell
db.users.find()
```
Найти с фильтром
```shell
db.users.find({ age: { $gt: 15 } })
```
Обновить документ
```shell
db.users.updateOne({ name: "Tsu" }, { $set: { age: 18 } })
```
Удалить документ
```shell
db.users.deleteOne({ name: "Tsu" })
```
Посмотреть коллекции
```shell
show collections
```
Выйти
```shell
exit
```
![4](/Docker/img/2026-11-30_08-54-23.png)

> Если вы обнаружили ошибку в этом тексте - сообщите пожалуйста автору! 