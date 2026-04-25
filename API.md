# API УЛАД

Документация по использованию парсера УЛАД в Python-приложениях.

---

## Установка

Парсер — один файл без зависимостей.

```bash
# Скопируйте в ваш проект
cp ulad_parser.py /путь/к/проекту/

# Или импортируйте напрямую
import sys
sys.path.append('/путь/к/папке/с/парсером')
from ulad_parser import UladParser
```

---

## Класс UladParser

Основной класс для работы с конфигурациями УЛАД.

### Инициализация

```python
from ulad_parser import UladParser

parser = UladParser()
```

**Параметры:** нет  
**Возвращает:** экземпляр парсера

---

## Методы

### parse(content)

Парсит строку с конфигурацией УЛАД в словарь Python.

```python
config = parser.parse('''
УЛАД-СХЕМА:3.0
[НАЧАЛО:ТЕСТ]
    ИМЯ ЭТО => «пример»
[КОНЕЦ:ТЕСТ]
''')
```

**Параметры:**

| Имя | Тип | Обязательный | Описание |
|-----|-----|--------------|----------|
| `content` | `str` | Да | Строка с конфигурацией УЛАД |

**Возвращает:** `dict` — распарсенный конфиг

**Исключения:**

- `UladError` — ошибка формата, отсутствие заголовка, несовпадение секций

---

### load_file(filepath)

Загружает и парсит файл `.улад` с диска.

```python
config = parser.load_file('configs/сервер.улад')
```

**Параметры:**

| Имя | Тип | Обязательный | Описание |
|-----|-----|--------------|----------|
| `filepath` | `str` | Да | Путь к файлу `.улад` |

**Возвращает:** `dict` — распарсенный конфиг

**Исключения:**

- `FileNotFoundError` — файл не найден
- `UladError` — ошибка формата
- `UnicodeDecodeError` — файл не в UTF-8

**Пример:**

```python
parser = UladParser()

try:
    config = parser.load_file('/etc/myapp/config.улад')
except FileNotFoundError:
    print('Файл конфигурации не найден')
except UladError as e:
    print(f'Ошибка в конфиге: {e}')
```

---

## Класс UladError

Исключение для ошибок парсинга УЛАД.

```python
from ulad_parser import UladError, UladParser

try:
    parser = UladParser()
    config = parser.parse(bad_content)
except UladError as e:
    print(f'Ошибка УЛАД: {e}')
```

**Наследуется от:** `Exception`

**Типичные ошибки:**

| Сообщение | Причина |
|-----------|---------|
| `File must start with "УЛАД-СХЕМА:3.0"` | Нет заголовка или неверная версия |
| `Section mismatch: started X, ended Y` | Имена секций не совпадают |

---

## Структура возвращаемых данных

Парсер возвращает стандартный Python `dict`.

### Пример результата

```python
{
    "СЕРВЕР": {
        "ХОЗЯИН": "localhost",
        "ПОРТ": 8080,
        "ОТЛАДКА": True
    },
    "БАЗА_ДАННЫХ": {
        "ХОСТ": "postgres",
        "ПОРТ": 5432
    }
}
```

### Доступ к значениям

```python
# Через ключи словаря
host = config['СЕРВЕР']['ХОЗЯИН']
port = config['СЕРВЕР']['ПОРТ']

# Через метод get (с значением по умолчанию)
timeout = config.get('ТАЙМАУТ', 30)

# Проверка наличия ключа
if 'СЕРВЕР' in config:
    print('Секция Сервер найдена')
```

### Обход всех секций

```python
for section_name, section_data in config.items():
    print(f'Секция: {section_name}')
    for key, value in section_data.items():
        print(f'  {key} = {value} ({type(value).__name__})')
```

---

## Работа с типами данных

Парсер автоматически преобразует значения в типы Python.

### Таблица соответствия

| УЛАД | Python | Проверка типа |
|------|--------|---------------|
| `«строка»` | `str` | `isinstance(val, str)` |
| `42` | `int` | `isinstance(val, int)` |
| `3.14` | `float` | `isinstance(val, float)` |
| `ИСТИНА` | `True` | `val is True` |
| `ЛОЖЬ` | `False` | `val is False` |
| `(И) ... (И)` | `list` | `isinstance(val, list)` |
| `{А В НЁМ ...}` | `dict` | `isinstance(val, dict)` |
| пусто | `None` | `val is None` |

### Примеры проверок

```python
config = parser.load_file('config.улад')

# Проверка типа значения
db_config = config['БАЗА_ДАННЫХ']
if isinstance(db_config, dict):
    host = db_config.get('ХОСТ', 'localhost')

# Проверка булева значения
if config['СЕРВЕР'].get('ОТЛАДКА', False):
    print('Режим отладки включён')

# Работа с массивом
hosts = config['СЕРВЕР'].get('ХОСТЫ', [])
for host in hosts:
    print(f'Хост: {host}')
```

---

## Примеры использования

### Базовый пример

```python
from ulad_parser import UladParser

parser = UladParser()
config = parser.load_file('app.улад')

db_host = config['БАЗА']['ХОСТ']
db_port = config['БАЗА']['ПОРТ']

print(f'Подключение к {db_host}:{db_port}')
```

### С обработкой ошибок

```python
from ulad_parser import UladParser, UladError

def load_app_config(path):
    parser = UladParser()
    
    try:
        config = parser.load_file(path)
        print('Конфигурация загружена успешно')
        return config
    except FileNotFoundError:
        print(f'Ошибка: файл {path} не найден')
        return {}
    except UladError as e:
        print(f'Ошибка формата УЛАД: {e}')
        return {}
    except UnicodeDecodeError:
        print('Ошибка: файл должен быть в кодировке UTF-8')
        return {}
```

### С валидацией структуры

```python
def validate_config(config):
    required_sections = ['СЕРВЕР', 'БАЗА_ДАННЫХ']
    
    for section in required_sections:
        if section not in config:
            raise ValueError(f'Отсутствует обязательная секция: {section}')
    
    required_keys = {
        'СЕРВЕР': ['ХОЗЯИН', 'ПОРТ'],
        'БАЗА_ДАННЫХ': ['ХОСТ', 'ПОРТ', 'ИМЯ']
    }
    
    for section, keys in required_keys.items():
        for key in keys:
            if key not in config[section]:
                raise ValueError(f'В секции {section} отсутствует ключ: {key}')
    
    return True

# Использование
config = parser.load_file('config.улад')
if validate_config(config):
    print('Конфигурация валидна')
```

---

## Полный рабочий пример

```python
#!/usr/bin/env python3
from ulad_parser import UladParser, UladError

def main():
    # Создаём парсер
    parser = UladParser()
    
    # Загружаем конфиг
    try:
        config = parser.load_file('configs/сервер.улад')
    except FileNotFoundError:
        print('Файл конфигурации не найден')
        return 1
    except UladError as e:
        print(f'Ошибка парсинга: {e}')
        return 1
    
    # Достаём значения
    server_host = config.get('СЕРВЕР', {}).get('ХОЗЯИН', '0.0.0.0')
    server_port = config.get('СЕРВЕР', {}).get('ПРОХОД', 8080)
    debug_mode = config.get('СЕРВЕР', {}).get('ОТЛАДКА', False)
    
    # Используем
    print(f'Запуск сервера {server_host}:{server_port}')
    if debug_mode:
        print('Режим отладки ВКЛЮЧЁН')
    
    return 0

if __name__ == '__main__':
    exit(main())
```

---

## Совместимость

| Python | Статус |
|--------|--------|
| 3.7+ | ✅ Полностью |
| 3.6 | ✅ Работает |
| 3.5 | ⚠️ Не тестировался |
| 2.7 | ❌ Не поддерживается |

---

## Следующий раздел

→ [Примеры](Примеры)

---

**УЛАД — API с русским характером 🇷🇺**