# Лабораторная работа №3. Support Vector Machine

## Общие требования

Основные элементы реализуются самостоятельно. Нельзя использовать `SVC`, `LinearSVC`, `SGDClassifier`, `train_test_split`, `StandardScaler` и аналогичные готовые реализации из sklearn. Разрешено использовать NumPy, Pandas, Matplotlib и библиотеки для загрузки данных.

Цель - реализовать Linear Soft-Margin SVM и разобраться с margin, hinge loss, регуляризацией и batch/mini-batch обучением.

## Задание

Датасет: [Banknote Authentication](https://archive.ics.uci.edu/dataset/267/banknote+authentication), бинарная классификация банкнот. Целевая переменная - `class`.

1. Загрузить и кратко исследовать датасет.
2. Сформировать `X` и `y`, привести target к `{-1, +1}`.
3. Самостоятельно выполнить stratified train/validation/test split.
4. Самостоятельно реализовать scaling с обучением только на train.
5. Реализовать класс `LinearSVM` с методами `__init__`, `fit`, `decision_function`, `predict`.
6. Реализовать hinge loss, L2-регуляризацию, subgradient и обновление параметров.
7. Реализовать обучение по batch/mini-batch с перемешиванием между эпохами.
8. Хранить историю loss и построить график обучения.
9. Проверить несколько значений λ и `batch_size`, выбирать только по validation.
10. Сравнить SVM без scaling и со scaling.
11. Оценить модель по Accuracy, Precision, Recall, F1, ROC-AUC, PR-AUC.
12. Построить confusion matrix, ROC-кривую и Precision-Recall кривую.
13. Сравнить SVM с Logistic Regression из [лабораторной №1](../lab1) на одном split.
14. Построить 2D-визуализацию границы решения и margin.
15. Сделать вывод.

Бонус: One-vs-Rest для многоклассовой задачи или исследование kernel SVM. Выполнен kernel SVM.

## Что сдаётся

1. Ноутбук с полностью воспроизводимым кодом.
2. Собственные реализации LinearSVM, split и scaling.
3. Графики обучения и сравнения гиперпараметров.
4. Итоговые метрики, confusion matrix, ROC и Precision-Recall кривые.
5. 2D-визуализация границы и margin.
6. Сравнение с собственной Logistic Regression.
7. Краткий вывод.

## Файлы

| Путь | Что это |
|---|---|
| [lab3.ipynb](lab3.ipynb) | Реализация решения с выводами |
| [report/report.pdf](report/report.pdf) | Отчёт |
| [data/data_banknote_authentication.txt](data/data_banknote_authentication.txt) | Banknote Authentication, копия с [UCI](https://archive.ics.uci.edu/dataset/267/banknote+authentication) |

## Запуск

Ноутбук читает данные по относительному пути `data/data_banknote_authentication.txt`, поэтому запускается из папки `lab3`. Нужны Python 3.10+, PyTorch, NumPy, pandas, Matplotlib.
