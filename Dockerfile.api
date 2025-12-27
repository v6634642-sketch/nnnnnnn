# Secrets Finder Dockerfile
FROM python:3.11-slim

# Установка метаданных
LABEL maintainer="Secrets Finder Team"
LABEL version="1.0.0"
LABEL description="Professional secrets and data leaks detection tool"

# Установка системных зависимостей
RUN apt-get update && apt-get install -y \
    gcc \
    g++ \
    git \
    curl \
    wget \
    unzip \
    jq \
    sqlite3 \
    postgresql-client \
    && rm -rf /var/lib/apt/lists/*

# Создание пользователя
RUN groupadd -r secretsfinder && useradd -r -g secretsfinder secretsfinder

# Установка рабочих директорий
WORKDIR /app

# Копирование файла с зависимостями
COPY requirements.txt .

# Установка Python зависимостей
RUN pip install --no-cache-dir --upgrade pip && \
    pip install --no-cache-dir -r requirements.txt

# Установка дополнительных инструментов
RUN wget -O /tmp/trufflehog https://github.com/trufflesecurity/trufflehog/releases/latest/download/trufflehog_linux_amd64 && \
    chmod +x /tmp/trufflehog && \
    mv /tmp/trufflehog /usr/local/bin/

RUN wget -O /tmp/gitleaks https://github.com/zricethezav/gitleaks/releases/latest/download/gitleaks-linux-amd64 && \
    chmod +x /tmp/gitleaks && \
    mv /tmp/gitleaks /usr/local/bin/

# Копирование исходного кода
COPY src/ ./src/
COPY config/ ./config/
COPY scripts/ ./scripts/

# Создание необходимых директорий
RUN mkdir -p /data /logs /reports && \
    chown -R secretsfinder:secretsfinder /app /data /logs /reports

# Переключение на пользователя
USER secretsfinder

# Установка переменных окружения
ENV PYTHONPATH=/app
ENV PYTHONUNBUFFERED=1

# Проверка установки
RUN python -c "import src.core.engine; print('✅ Secrets Finder installed successfully')" && \
    trufflehog version && \
    gitleaks version

# Открытие портов
EXPOSE 8000

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
    CMD python -c "import src.core.engine" || exit 1

# Команда по умолчанию
CMD ["python", "src/main.py", "--help"]