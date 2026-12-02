# Начало работы

Руководство для локального запуска MVP LexCheck из репозитория LexAI. Команды ниже выполняются в каталоге проекта.

## Требования

- Python 3.10 или новее.
- Node.js 22.12 или новее и npm.
- macOS, Linux или Windows с оболочкой для команд ниже. Быстрый файл запуска подготовлен для macOS.
- Для ИИ-аудита — доступ к GigaChat и настроенная переменная окружения из локального файла .env. Не добавляйте этот файл в Git.

## Установка

Склонируйте репозиторий и перейдите в его каталог:

~~~bash
git clone https://github.com/Ktofin/LexAI.git
cd LexAI
~~~

Создайте Python-окружение, установите backend-зависимости и frontend-пакеты:

~~~bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
npm --prefix frontend ci
~~~

При необходимости создайте локальный файл настроек на основе **.env.example** и укажите параметры GigaChat согласно этому шаблону. Не публикуйте ключи доступа в Wiki или Git.

Соберите интерфейс и запустите сервер:

~~~bash
npm --prefix frontend run build
python app.py
~~~

Откройте http://127.0.0.1:5050. При первом запуске зарегистрируйте пользователя. Приложение работает локально; для ИИ-аудита текст документа передаётся GigaChat.

## Быстрый запуск на macOS

Из Finder запустите **Start LexCheck.command**. Файл проверит frontend-зависимости, соберёт интерфейс, поднимет Flask и откроет страницу приложения. Если macOS не разрешает запуск, откройте файл через контекстное меню или выполните команды ручной установки.

## Разработка интерфейса

В одном терминале запустите Flask:

~~~bash
python app.py
~~~

Во втором терминале включите Vite:

~~~bash
npm --prefix frontend run dev
~~~

Vite обслуживает frontend в режиме разработки и проксирует запросы **/api** на Flask-сервер **127.0.0.1:5050**.

## Проверки перед изменениями

~~~bash
python -m pytest -q
npm --prefix frontend test -- --reporter=verbose
npm --prefix frontend run build
npm --prefix frontend audit --audit-level=moderate
~~~

Если браузер показывает старую страницу или стили не загрузились, убедитесь, что открыт адрес **http://127.0.0.1:5050**, а не HTML-файл через **file://**, затем повторите production-сборку.