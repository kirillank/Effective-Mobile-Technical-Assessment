FROM python:3.14-slim

# Порт, на котором работает приложение
EXPOSE 8080

# Рабочая директория внутри контейнера
WORKDIR /app

# Копируем нужный файл
COPY app.py .

# Запускаем приложение не от root:
# создаём системного пользователя appuser без домашней директории и пароля
RUN adduser --system --no-create-home appuser
USER appuser

CMD ["python", "app.py"]
