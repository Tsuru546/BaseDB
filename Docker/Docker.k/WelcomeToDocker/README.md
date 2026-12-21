## 3. Загрузить образ, создать и запустить контейнер

```shell
docker run -d -p 8088:80 --name welcome-to-docker docker/welcome-to-docker
```

Проверка: открыть http://localhost:8088 в браузере

![](/Docker/img/2026-12-21_05-02-28.png)

![](/Docker/img/2026-12-21_05-02-59.png)

Зайти в контейнер

```shell
docker exec -it welcome-to-docker /bin/sh
```

Повыполнять разные команды:

Показать ин-фу по ОС

```shell
uname -a
```

```shell
cat /etc/os-release
```

![](/Docker/img/2026-12-21_05-03-35.png)

Диспетчер ресурсов

```shell
top
```

![](/Docker/img/2026-12-21_05-03-56.png)

```shell
tree
```

![](/Docker/img/2026-12-21_05-05-04.png)

Обновить источники приложений

```shell
apk update && apk upgrade
```

Установить приложение

```shell
apk add fastfetch
```

Запустить приложение

```shell
fastfetch
```
![](/Docker/img/2026-12-21_05-05-41.png)

![](/Docker/img/2026-12-21_05-06-01.png)

Выйти из контейнера

```shell
exit
```