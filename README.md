# Boston Marathon 2015-2017

Datos de los maratones de Boston de 2015, 2016 y 2017 utilizados como dataset
para una actividad académica del máster en IA Aplicada al Deporte.

Fuente original: [Kaggle — Boston Results](https://www.kaggle.com/datasets/rojour/boston-results)

## Archivos

- `marathon_results_2015.csv`
- `marathon_results_2016.csv`
- `marathon_results_2017.csv`

## Uso desde un notebook

```python
import pandas as pd

BASE_URL = "https://raw.githubusercontent.com/fisiondurance/boston-marathon-2015-2017/main"

df_2015 = pd.read_csv(f"{BASE_URL}/marathon_results_2015.csv")
df_2016 = pd.read_csv(f"{BASE_URL}/marathon_results_2016.csv")
df_2017 = pd.read_csv(f"{BASE_URL}/marathon_results_2017.csv")
```
