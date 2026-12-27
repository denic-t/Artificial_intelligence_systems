# Лабораторная работа №5. Transformer для классификации текстов

## Общие требования

Transformer Encoder реализуется самостоятельно и обучается с нуля. Нельзя использовать `nn.MultiheadAttention`, `nn.Transformer`, `nn.TransformerEncoder`, готовый `scaled_dot_product_attention`, предобученные модели и эмбеддинги, готовые токенизаторы и словари. Разрешено использовать базовые слои, autograd и оптимизаторы PyTorch, NumPy, Pandas, Matplotlib, Seaborn, `sklearn.metrics`.

Датасет: [AG News](https://huggingface.co/datasets/fancyzhx/ag_news), классификация новостей на 4 класса: World, Sports, Business, Sci/Tech.

## Часть 1. Подготовка данных

1. Загрузить и исследовать датасет: распределение классов, длины текстов, примеры.
2. Сформировать train, validation и test. Официальный test использовать только для финальной оценки.
3. Реализовать токенизацию, словарь по train, обработку неизвестных токенов, padding и truncation.
4. Реализовать батчи и padding mask, обосновать размер словаря и максимальную длину.

## Часть 2. Собственный Transformer

1. Реализовать Transformer Encoder: token embeddings, positional encoding, multi-head self-attention, feed-forward, residual connections, LayerNorm, dropout, агрегацию с учётом padding.
2. Реализовать обучение с Cross-Entropy Loss и историей loss и метрик по эпохам.
3. Проверить размерности тензоров и маску на маленьком примере.

## Часть 3. Эксперименты

1. Сравнить baseline Embedding + masked mean pooling + Linear с Transformer.
2. Сравнить Transformer с позиционной информацией и без неё.
3. Сравнить число голов внимания.
4. Сравнить `max_length` по качеству и времени.
5. Исследовать дополнительный гиперпараметр, выбрана глубина encoder.
6. Визуализировать веса внимания для верного и ошибочного предсказания.
7. Разобрать не менее пяти ошибок.
8. Оценить финальные baseline и Transformer на test.

## Что сдаётся

1. Ноутбук с воспроизводимым кодом и результатами.
2. Собственные реализации Transformer Encoder и baseline.
3. Таблицы итоговых метрик и графики экспериментов.
4. Выводы по каждому эксперименту.
5. Предсказание для нового текста.

## Файлы

| Путь | Что это |
|---|---|
| [lab5.ipynb](lab5.ipynb) | Реализация решения с выводами |
| [report/report.pdf](report/report.pdf) | Отчёт |

## Запуск

Ноутбук запускается из папки `lab5` и при первом запуске скачивает AG News в `lab5/data`, около 20 МБ. Нужны Python 3.10+, PyTorch, NumPy, pandas, Matplotlib, pyarrow. Полный прогон на CPU занимает около 32 минут.
