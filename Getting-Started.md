# Начало работы

Для локального запуска подойдут Python 3.13 и Node.js 22.20 с npm. Ниже приведены команды для macOS и Linux.

```bash
git clone https://github.com/Ktofin/LexAI.git
cd LexAI
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
mkdir -p primer
npm --prefix frontend ci
npm --prefix frontend run build
python app.py
```

Откройте [локальное приложение](http://127.0.0.1:5050). Пустой каталог `primer/` нужен для запуска из свежего клона. В него можно положить общие примеры. Загруженные через интерфейс файлы сервер размещает отдельно для каждого пользователя.

## Настройка ИИ-аудита

Создайте в корне проекта локальный файл `.env`. Впишите свой ключ GigaChat и абсолютный путь к корневому сертификату из каталога `certs/`.

```dotenv
GIGACHAT_API_KEY=ваш_ключ
GIGACHAT_CA_BUNDLE=/абсолютный/путь/LexAI/certs/russian_trusted_root_ca.pem
```

Ключ используется сервером при запуске аудита. Для регистрации, загрузки и просмотра структуры достаточно локального приложения. Если нужна стабильная подпись сессий между перезапусками, задайте `LEXCHECK_SECRET_KEY` в окружении процесса Flask до запуска.

## Разработка интерфейса

Оставьте Flask запущенным. Во втором терминале выполните `npm --prefix frontend run dev` и откройте адрес из вывода Vite. Запросы к `/api` проксируются на порт 5050.
