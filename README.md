# 📸 gRPC Photo Catalog Service

Простой gRPC-сервер на Python для загрузки и получения фотографий.  
Сервис реализован с использованием **gRPC + Protobuf**, управляется через **Poetry**, а для тестирования запросов можно использовать **grpcurl**.

---

## 🚀 Установка и запуск

### 1. Склонировать репозиторий
```bash
    git clone https://github.com/avdarya/grpc_qa_guru.git
    cd grpc_qa_guru
```

### 2. Установить зависимости с помощью Poetry
```bash
  poetry install
```

### 3. Активировать виртуальное окружение
```bash
# Рекомендуемый способ
  poetry env activate

# Альтернативно (если установлен плагин poetry-plugin-shell)
  # poetry shell
```

### 4. Запустить сервер
```bash
  poetry run python app/main.py
```

По умолчанию сервер слушает порт **50051**.

---

## 🧪 Тестирование с помощью grpcurl

Для тестирования gRPC-методов можно использовать утилиту [grpcurl](https://github.com/fullstorydev/grpcurl).

### Список сервисов
```bash
  grpcurl -plaintext localhost:50051 list
```

### Методы конкретного сервиса
```bash
  grpcurl -plaintext localhost:50051 list PhotoCatalogService
```

### Добавить фото
```bash
    grpcurl -plaintext \
      -d '{"description": "test photo", "content": "image_data"}' \
      localhost:50051 PhotoCatalogService.AddPhoto
```

### Получить фото по ID
```bash
    grpcurl -plaintext \
      -d '{"id": "fe604b6b-f446-4e72-a5f0-ae9248fb0e25"}' \
      localhost:50051 PhotoCatalogService.Photo
```

### Получить случайные фото
```bash
    grpcurl -plaintext \
      -d '{"count": 10}' \
      localhost:50051 PhotoCatalogService.RandomPhoto
```

### Загрузить несколько фото (стриминг)
```bash
    grpcurl -plaintext -d @ localhost:50051 PhotoCatalogService.UploadPhotos <<EOM
    {"description": "photo1", "content": "img1"}
    {"description": "photo2", "content": "img2"}
    EOM
```

---

## 📂 Структура проекта
```
.
├── app/                  # точка входа (main.py)
├── internal/
│   └── pb/               # сгенерированные protobuf-классы
├── protos/               # .proto-файлы
├── pyproject.toml        # зависимости Poetry
└── README.md             # документация
```

---

## ⚡ Полезные команды

Сгенерировать Python-код из `.proto`:
```bash
poetry run python -m grpc_tools.protoc \
  -I./protos \
  --python_out=./internal/pb \
  --pyi_out=./internal/pb \
  --grpc_python_out=./internal/pb \
  ./protos/photocatalog.proto
```

---

## 📌 Требования
- Python 3.10+
- Poetry
- grpcio / grpcio-tools
- grpcurl (для тестов)

---

## ✅ Пример ответа на успешную загрузку
```json
{
  "success": true,
  "message": "Successfully uploaded 2 photos"
}
```