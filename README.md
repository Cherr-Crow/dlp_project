# dlp_project
# DLP Service

Веб-сервис на FastAPI для анализа текста на наличие персональных данных (ПДн РФ) и коммерческой тайны. Объединяет regex-экстрактор, NER-экстрактор и ML-классификатор в единый API.

## Локальный запуск

### 1. Клонировать репозиторий

git clone https://github.com/Cherr-Crow/dlp_project/
cd dlp-project

### 2. Создать и активировать виртуальное окружение

python -m venv .venv

Linux / macOS:
source .venv/bin/activate

Windows (PowerShell):
.venv\Scripts\Activate.ps1

Windows (cmd):
.venv\Scripts\activate.bat

### 3. Установить зависимости

pip install --upgrade pip
pip install -r requirements.txt

### 4. Подготовить данные и модель

Убедитесь, что в корне проекта есть data.json. Если модели models/secret_model.joblib ещё нет — она будет обучена автоматически при старте сервиса (lifespan → _warmup()).

При необходимости обучить модель вручную:

python -c "import secret_classifier; secret_classifier.train()"

### 5. Запустить сервис

uvicorn app:app --host 0.0.0.0 --port 5000

Для разработки (авто-перезагрузка):

uvicorn app:app --host 0.0.0.0 --port 5000 --reload

При старте в логах должно появиться:
[warmup] NER загружен
[warmup] Классификатор загружен

### 6. Проверить работу

Health-check:
curl http://localhost:5000/health

Ожидаемый ответ:
{"status": "ok"}

Описание сервиса:
curl http://localhost:5000/

Анализ текста:
curl -X POST http://localhost:5000/analyze -H "Content-Type: application/json" -d "{\"text\": \"Гриф: Коммерческая тайна. ИНН 7707083893, паспорт 45 06 123456.\"}"

### 7. Swagger-документация

http://localhost:5000/docs

## Запуск через Docker

Сборка образа:
docker build -t dlp-service:latest .

Запуск контейнера:
docker run -d --name dlp-service -p 5000:5000 dlp-service:latest

Проверка:
curl http://localhost:5000/health

Логи контейнера (в том числе прогрев _warmup()):
docker logs dlp-service

Остановка и удаление:
docker stop dlp-service
docker rm dlp-service
