```
import os
import time
import re
from prometheus_client import start_http_server, Gauge
import requests

# Считываем токен и адрес хоста из переменных окружения
BEARER_TOKEN = os.getenv("BEARER_TOKEN")
API_HOST = os.getenv("API_HOST")
POLL_INTERVAL = os.getenv("POLL_INTERVAL")

if not BEARER_TOKEN:
    raise ValueError("BEARER_TOKEN is not set in environment variables")

if not API_HOST:
    raise ValueError("API_HOST is not set in environment variables")

if not POLL_INTERVAL:
    raise ValueError("POLL_INTERVAL is not set in environment variables")

# Словарь для хранения метрик
api_metrics = {}

# Максимально допустимая разница во времени (например, 5 минут = 300 секунд)
MAX_TIME_DIFF = 10  # Укажите интервал в секундах

def seconds_to_dhms(seconds):
    """Конвертирует секунды в формат XX days HH:MM:SS"""
    seconds = int(seconds)
    days = seconds // 86400
    hours = (seconds % 86400) // 3600
    minutes = (seconds % 3600) // 60
    seconds = seconds % 60

    if days > 0:
        return f"{days} days {hours:02d}:{minutes:02d}:{seconds:02d}"
    else:
        return f"{hours:02d}:{minutes:02d}:{seconds:02d}"

def sanitize_metric_name(name):
    """
    Преобразует описание метрики в валидное имя:
    - Приводит к нижнему регистру
    - Заменяет пробелы и специальные символы на подчеркивания
    - Удаляет недопустимые символы
    """
    name = name.lower()  # Приводим к нижнему регистру
    name = re.sub(r'[^\w]', '_', name)  # Заменяем всё, кроме букв, цифр и подчеркиваний, на "_"
    name = re.sub(r'_+', '_', name)  # Убираем повторяющиеся подчеркивания
    name = name.strip('_')  # Убираем подчеркивания в начале и конце
    return name

def fetch_data():
    global api_metrics
    try:
        # Запрашиваем данные из API
        response = requests.get(
            f"{API_HOST}/stream_json.php",
            headers={"Authorization": f"Bearer {BEARER_TOKEN}"}
        )
        response.raise_for_status()  # Вызывает исключение для HTTP ошибок (4xx, 5xx)

        # Попытка преобразования ответа в JSON
        data = response.json()

        # Проверяем, содержит ли JSON ошибку
        if "error" in data:
            print(f"API returned an error: {data['error']}")
            return  # Прекращаем обработку, если есть ошибка

        # Текущее время (в миллисекундах)
        current_time_ms = int(time.time() * 1000)

        # Обрабатываем каждый объект в массиве
        for item in data:
            metric_name = sanitize_metric_name(item["description"])  # Преобразуем description в валидное имя
            metric_time = int(item["time"])  # Время из API (в миллисекундах)
            time_diff = (current_time_ms - metric_time) / 1000  # Разница во времени (в секундах)

            # Если метрика еще не создана, создаем новую
            if metric_name not in api_metrics:
                print(f"New metric {metric_name} added")
                api_metrics[metric_name] = Gauge(
                    f"api_{metric_name}",  # Префикс "api_" для всех метрик
                    f"Metric for {item['description']}",
                    ["description", "unit"]  # Используем description и unit как лейблы
                )

            # Проверяем, устарели ли данные
            if time_diff > MAX_TIME_DIFF:
                time_str = seconds_to_dhms(time_diff)
                print(f"Skipping outdated metric: {metric_name} (Last updated {time_str} ago)")
                api_metrics[metric_name].labels(description=item["description"], unit=item["unit"]).set(float('nan'))
                continue

            # Обновляем значение метрики
            api_metrics[metric_name].labels(description=item["description"], unit=item["unit"]).set(float(item["value"]))

    except requests.exceptions.RequestException as e:
        # Обработка HTTP ошибок или проблем с подключением
        print(f"Error fetching data from API: {e}")
    except ValueError as e:
        # Обработка ошибок JSON-декодирования
        print(f"Error decoding JSON response: {e}")
    except Exception as e:
        # Обработка других непредвиденных ошибок
        print(f"Unexpected error: {e}")

if __name__ == "__main__":
    # Запускаем HTTP-сервер для Prometheus
    start_http_server(7979)
    print(f"Exporter is running on port 7979 and fetching data from {API_HOST}...")

    # Опрос API каждые POLL_INTERVAL секунд
    while True:
        fetch_data()
        time.sleep(int(POLL_INTERVAL))
```