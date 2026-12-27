# Лабораторная работа №4. Decision Tree, Random Forest, Gradient Boosting

## Общие требования

Основные модели реализуются самостоятельно. Нельзя использовать готовые Decision Tree, Random Forest и Gradient Boosting из sklearn, XGBoost, LightGBM, CatBoost и аналогичные реализации. Разрешено использовать NumPy, Pandas, Matplotlib.

## Часть 1. Decision Tree

Датасет: [Wine Quality](https://archive.ics.uci.edu/dataset/186/wine+quality), белое вино. Целевая переменная - `quality`, многоклассовая классификация.

1. Реализовать `DecisionTreeClassifierManual`: поиск лучшего split, критерий Gini, `predict`, `predict_proba`, `max_depth`, `min_samples_split`, `min_samples_leaf`.
2. Сравнить Gini и Entropy.
3. Эксперимент 1. Показать переобучение дерева при росте `max_depth`.
4. Эксперимент 2. Проверить, нужен ли дереву scaling.
5. Эксперимент 3. Построить области решений дерева на двух признаках.

## Часть 2. Random Forest

1. Реализовать `RandomForestClassifierManual`: bootstrap, случайное подмножество признаков, агрегация предсказаний, `predict`, `predict_proba`.
2. Эксперимент 4. Исследовать влияние `n_estimators`, сравнить лес с одним деревом.
3. Эксперимент 5. Получить и визуализировать важность признаков.
4. Бонус: Out-of-Bag оценка и сравнение с validation.

## Часть 3. Gradient Boosting

Датасет: [Concrete Compressive Strength](https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength). Целевая переменная - прочность бетона, регрессия.

1. Реализовать `DecisionTreeRegressorManual` с критерием MSE и `GradientBoostingRegressorManual`.
2. Эксперимент 6. Отследить train и validation RMSE по мере добавления деревьев.
3. Эксперимент 7. Исследовать совместное влияние `learning_rate` и `n_estimators`.
4. Эксперимент 8. Сравнить одно дерево и boosting по MAE, RMSE, R².

## Что сдаётся

1. Ноутбук с полностью воспроизводимым кодом.
2. Собственные реализации четырёх моделей.
3. Все эксперименты и графики.
4. Итоговые метрики моделей.
5. Выводы по каждому эксперименту и общий вывод.

## Файлы

| Путь | Что это |
|---|---|
| [lab4.ipynb](lab4.ipynb) | Реализация решения с выводами |
| [report/report.pdf](report/report.pdf) | Отчёт |
| [data/winequality-white.csv](data/winequality-white.csv) | Wine Quality, белое вино, копия с [UCI](https://archive.ics.uci.edu/dataset/186/wine+quality). Описание в [winequality.names](data/winequality.names) |
| [data/Concrete_Data.xls](data/Concrete_Data.xls) | Concrete Compressive Strength, копия с [UCI](https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength). Описание в [Concrete_Readme.txt](data/Concrete_Readme.txt) |

## Запуск

Ноутбук читает данные по относительным путям `data/winequality-white.csv` и `data/Concrete_Data.xls`, поэтому запускается из папки `lab4`. Нужны Python 3.10+, NumPy, pandas, Matplotlib, xlrd. Полный прогон занимает около 5 минут.
