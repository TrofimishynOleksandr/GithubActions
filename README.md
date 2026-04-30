# GitHub Actions Python CI

У цьому репозиторії реалізовано 5 задач за допомогою GitHub Actions:

1. Автоматичне тестування з Pytest
2. Перевірка стилю коду через Flake8
3. Мультиверсійне тестування Python 3.10, 3.11, 3.12
4. Збірка Docker-контейнера
5. Автоматичний HTML-звіт Pytest

## Запуск локально

```bash
pip install -r requirements.txt
pytest
flake8 src tests
pytest --html=report.html --self-contained-html