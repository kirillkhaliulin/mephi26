# Task 11 — Docker-образ с курсовой работой

Архив с образом: `webdev/KHTask11.tar` (хранится через Git LFS).

Внутри образа: Apache + PHP 8.2 + MariaDB. База данных создаётся
и наполняется автоматически при запуске контейнера.
Вход на сайт: логин **admin**, пароль **12345**.

## Запуск из репозитория

```bash
git lfs install
git clone https://github.com/kirillkhaliulin/mephi26.git
cd mephi26
docker load -i webdev/KHTask11.tar
docker run -d --name khtask11 -p 8080:80 khtask11
```

Затем откройте в браузере: http://localhost:8080/calc.php

## Альтернатива: скачать архив с Google Drive

**[Скачать KHTask11.tar с Google Drive](https://drive.google.com/file/d/1f9S4vgFoZ640CmfXR3a2STAI6y7EIarf/view?usp=drive_link)**

Скачайте архив, откройте терминал в папке с ним и выполните:

```bash
docker load -i KHTask11.tar
docker run -d --name khtask11 -p 8080:80 khtask11
```
