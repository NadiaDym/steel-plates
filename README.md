# Распознавание типа дефекта стального листа по измеренным характеристикам

## Данные
Источник: UCI Machine Learning Repository - Steel Plates Faults Dataset (1941 наблюдение, 27 признаков, 7 классов дефектов) https://archive.ics.uci.edu/dataset/198/steel+plates+faults
Файл `Faults.NNA` уже находится в папке проекта
Ограничение: в наборе нет класса годной продукции - классифицируются только уже обнаруженные дефекты.

## Описание задачи и зачем нужен проект
Задача: По `27` измеренным характеристикам определить тип дефекта стального листа (`Pastry`, `Z_Scratch`, `K_Scatch`, `Stains`, `Dirtiness`, `Bumps`, `Other_Faults`)

Проект необходим, чтобы помочь инженеру ОТК и технологу прокатного цеха быстрее локализовать причину брака на линии и корректировать технологический режим обработки. Сравниваются базовый прогноз (`DummyClassifier`), дерево решений (`DecisionTreeClassifier`) и случайный лес (`RandomForestClassifier`), проверяется качество на отложенной выборке и сохраняется готовая модель для вызова на новых данных

## Состав проекта
`project.ipynb` - ноутбук с проверкой данных, графиками, обучением и сравнением моделей, оценкой качества и примером вызова функции
`rf_steel_faults_model.joblib` - сохранённая модель `RandomForestClassifier` вместе с `StandardScaler` в составе `Pipeline`
`requirements.txt` - список зависимостей
`Faults.NNA`, `Faults27x7_var` - исходные файлы датасета
   
## Запуск
Среда проверки: `Python 3.10.0`, `numpy>=1.24.0`, `pandas>=2.0.0`, `matplotlib>=3.7.0`, `scikit-learn>=1.3.0`, `joblib>=1.3.0`
Установка зависимостей:
  pip install -r requirements.txt
Запуск `project.ipynb` через "Выполнить все" или через терминал командой:
  jupyter nbconvert --to notebook --execute --inplace project.ipynb

## Источники
UCI Machine Learning Repository: Steel Plates Faults Dataset https://archive.ics.uci.edu/dataset/198/steel+plates+faults
Kaggle Notebook: Steel Plate https://www.kaggle.com/code/adhyanbaluja/steel-plate
Разбор задачи классификации дефектов стальных листов https://philipmou.cv/index.php/2022/11/27/automating-quality-control-machine-learning-driven-classification-of-faults-in-steel-plates/