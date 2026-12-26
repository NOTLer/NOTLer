# Илья Клименко · Ilya Klymenko

Разрабатываю серверные приложения и инструменты для разработчиков. В проектах по машинному обучению работаю с полным циклом от экспериментов до API для предсказаний.

![PyTorch](https://img.shields.io/badge/PyTorch-B34224?style=flat-square) ![Python](https://img.shields.io/badge/Python-285780?style=flat-square) ![FastAPI](https://img.shields.io/badge/FastAPI-00796B?style=flat-square) ![Docker](https://img.shields.io/badge/Docker-1466AD?style=flat-square) ![TensorFlow](https://img.shields.io/badge/TensorFlow-B74B00?style=flat-square)

## [Лесополосы на снимках Sentinel-2](https://github.com/NOTLer/shelterbelt-mapping)

Веб-приложение для инвентаризации лесополос между полями. Загрузите несколько спутниковых снимков, чтобы найти лесополосы, оценить их размеры и выбрать участки для обследования по индексу растительности NDVI.

[![Реестр лесополос с фильтрами по площади, NDVI и состоянию растительности](https://raw.githubusercontent.com/NOTLer/shelterbelt-mapping/main/docs/catalog.png)](https://github.com/NOTLer/shelterbelt-mapping)

### Как снимок превращается в карточку участка

1. **Подготовка данных.** Скрипт объединяет каналы Sentinel-2 в GeoTIFF и вычисляет NDVI по красному и ближнему инфракрасному каналам.
2. **Поиск лесополос.** U-Net обрабатывает снимок окнами 512 × 512 пикселей. Программа объединяет соседние пиксели маски и рассчитывает для каждого участка координаты центра, площадь, длину и примерную ширину.
3. **Проверка на карте.** В реестре можно отобрать участки по площади и NDVI, сравнить исходный снимок, маску и растительность в одном масштабе, а затем открыть координаты на карте.

Для локальной работы реестр использует SQLite, для хранения в PostgreSQL достаточно указать адрес базы. Данные доступны через HTTP API. Из командной строки можно обучить модель на своей разметке и выгрузить результаты в GeoTIFF и CSV для работы в QGIS.

**[Код и инструкция по запуску](https://github.com/NOTLer/shelterbelt-mapping#readme)** · [Веса U-Net и релиз v2.0.0](https://github.com/NOTLer/shelterbelt-mapping/releases/tag/v2.0.0)

## Другие проекты

**[city-response](https://github.com/NOTLer/city-response)** · Диспетчеризация городских инцидентов. Микросервисы координируют обработку заявки через Saga. Для локального запуска используется Docker Compose, для сборки и доставки — GitHub Actions.

**[ML-classification-trash](https://github.com/NOTLer/ML-classification-trash)** · Классификация фотографий отходов по шести категориям. Модель MobileNetV2 обучается в Keras, MLflow сохраняет результаты экспериментов, а FastAPI принимает изображения для классификации.

**[sdd-navigator](https://github.com/NOTLer/sdd-navigator)** · Проверка покрытия требований кодом. Инструмент сопоставляет требования и задачи из YAML с аннотациями @req и показывает, какие требования реализованы частично или пропущены.

## Данные и машинное обучение

**[machine-learning-portfolio](https://github.com/NOTLer/machine-learning-portfolio)** · Сравнение собственных реализаций алгоритмов машинного обучения с библиотечными моделями на разных наборах данных. Включает графики и метрики качества.
