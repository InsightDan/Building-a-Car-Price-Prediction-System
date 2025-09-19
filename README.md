# В этом проекте я работал с набором характеристик 205 моделей автомобилей (габариты, двигатель, трансмиссия, расход, цена и др.).
Цель — выяснить, какие факторы влияют на цену машины, и построить модели для её предсказания.

### Мои задачи
* Изучить данные: проверить столбцы и статистику моделей.

* Провести корреляционный анализ признаков и цены.

* Построить простую линейную регрессию цены от мощности (horsepower).

* Построить множественную регрессию с основными признаками (габариты, двигатель, компания и др.).

* Проанализировать качество моделей: коэффициент детерминации, p-values, поведение остатков.

### Инструменты, которые я использовал
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)  
![Jupyter Notebook](https://img.shields.io/badge/jupyter-%23FA0F00.svg?style=for-the-badge&logo=jupyter&logoColor=white)  
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)  
![Pingouin](https://img.shields.io/badge/Pingouin-%230091EA.svg?style=for-the-badge&logo=pingouin&logoColor=white)  
![SciPy](https://img.shields.io/badge/SciPy-%230C55A5.svg?style=for-the-badge&logo=scipy&logoColor=white)  
![Matplotlib](https://img.shields.io/badge/Matplotlib-%23ffffff.svg?style=for-the-badge&logo=matplotlib&logoColor=black)  
![Seaborn](https://img.shields.io/badge/Seaborn-3776AB?style=for-the-badge&logo=seaborn&logoColor=white)  
![Statsmodels OLS](https://img.shields.io/badge/Statsmodels-%2388CCEE.svg?style=for-the-badge&logo=statsmodels&logoColor=black)

### Шаги моего анализа
* Загрузил данные и убедился в корректности типов:

python
df = pd.read_csv('car_data.csv')
* Извлёк из CarName завод-изготовитель и удалил лишние столбцы (car_ID, CarName).

* Построил матрицу корреляций между числовыми признаками:

python
corr = df.corr()
sns.heatmap(corr)
* Простая регрессия (price ~ horsepower): получил R² ≈ 0.65, коэффициент ≈ 163 за каждую лошадиную силу.

* Применил One-Hot Encoding к категориальным признакам (компания, тип топлива, тип кузова и др.).

Множественная регрессия со всеми признаками: R² ≈ 0.96, но заметил мультиколлинеарность (Cond. No. ≈ 1e16) и статистические нарушения по остаткам.

### Что я узнал
* Самые сильные корреляции: размер двигателя (enginesize) и мощность (horsepower) с ценой.

* Простая модель объясняет 65% вариации цены, сложная — до 96%.

* Наблюдается мультиколлинеарность, из-за чего некоторые коэффициенты менее интерпретируемы.

* Остатки не полностью нормально распределены — можно улучшить модель.
