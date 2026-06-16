# Homework Module 6

## Варіант A — Bash-скрипт для бекапу логів

У цьому завданні створено Bash-скрипт `backup.sh`, який приймає два аргументи:

```bash
./backup.sh /path/to/logs /path/to/backup
```

Перший аргумент — каталог із логами.  
Другий аргумент — каталог, куди буде збережено архів.

Скрипт перевіряє правильність аргументів, захищає процес від паралельного запуску за допомогою lock-файлу `/tmp/backup.lock`, створює архів логів у форматі `.tar.gz` та повідомляє про успішний або неуспішний результат.

## Код скрипта

```bash
#!/bin/bash

# Check if exactly 2 arguments were passed
if [ "$#" -ne 2 ]; then
    echo "Usage: ./backup.sh <log_dir><backup_dir>"
    exit 1
fi

LOG_DIR="$1"
BACKUP_DIR="$2"
LOCK_FILE="/tmp/backup.lock"

# Check if both arguments are existing directories
if [ ! -d "$LOG_DIR" ] || [ ! -d "$BACKUP_DIR" ]; then
    echo "Usage: ./backup.sh <log_dir><backup_dir>"
    exit 1
fi

# Check if backup is already running
if [ -f "$LOCK_FILE" ]; then
    echo "Backup already running"
    exit 1
fi

# Create lock file
touch "$LOCK_FILE"

# Remove lock file automatically when script finishes
trap 'rm -f "$LOCK_FILE"' EXIT

# Create archive name with current date and time
DATE=$(date +"%Y-%m-%d_%H-%M")
ARCHIVE_NAME="logs_backup_${DATE}.tar.gz"
ARCHIVE_PATH="${BACKUP_DIR}/${ARCHIVE_NAME}"

# Create archive from all files in log directory
tar -czf "$ARCHIVE_PATH" -C "$LOG_DIR" .

# Check if archive was created successfully
if [ "$?" -ne 0 ]; then
    echo "Backup failed"
    exit 2
fi

echo "Backup created: $ARCHIVE_PATH"
```

## Короткий опис роботи скрипта

1. Скрипт перевіряє, чи передано рівно два аргументи.
2. Перевіряє, чи обидва аргументи є існуючими каталогами.
3. Створює lock-файл `/tmp/backup.lock`, щоб не допустити паралельного запуску скрипта.
4. Формує назву архіву у форматі `logs_backup_YYYY-MM-DD_HH-MM.tar.gz`.
5. Архівує всі файли з каталогу логів у каталог бекапів.
6. Якщо архівація завершилася помилкою, виводить `Backup failed` і завершується з кодом `2`.
7. Якщо все успішно, виводить шлях до створеного архіву.

## Приклади перевірки

Створення тестових каталогів:

```bash
mkdir -p logs backup
echo "Test log 1" > logs/app.log
echo "Test log 2" > logs/error.log
```

Надання прав на виконання:

```bash
chmod +x backup.sh
```

Правильний запуск:

```bash
./backup.sh logs backup
```

Очікуваний результат:

```bash
Backup created: backup/logs_backup_YYYY-MM-DD_HH-MM.tar.gz
```

Перевірка запуску без аргументів:

```bash
./backup.sh
```

Очікуваний результат:

```bash
Usage: ./backup.sh <log_dir><backup_dir>
```

Перевірка запуску з неправильним каталогом:

```bash
./backup.sh wrong_folder backup
```

Очікуваний результат:

```bash
Usage: ./backup.sh <log_dir><backup_dir>
```

Перевірка захисту від паралельного запуску:

```bash
touch /tmp/backup.lock
./backup.sh logs backup
```

Очікуваний результат:

```bash
Backup already running
```

Після перевірки можна видалити lock-файл:

```bash
rm /tmp/backup.lock
```
