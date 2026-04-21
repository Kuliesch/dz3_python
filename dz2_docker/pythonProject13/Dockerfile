# Використовуємо легкий образ Python 3.11
FROM python:3.11-slim

# Встановлюємо робочу директорію всередині контейнера
WORKDIR /app

# Копіюємо файл залежностей та встановлюємо їх
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Копіюємо скрипт
COPY script.py .

# Команда за замовчуванням — виконати скрипт
CMD ["python", "script.py"]