- offical : https://pandas.pydata.org/docs/reference/index.html

#### Quick start
```
import pandas as pd

mydataset = {
  'cars': ["BMW", "Volvo", "Ford"],
  'passings': [3, 7, 2]
}

myvar = pd.DataFrame(mydataset)

print(myvar)
```
#### Beginner 
|분류 | 설명 | 비고|
|-- | -- |--|
|data | [Series](https://www.w3schools.com/python/pandas/pandas_series.asp), [DataFrames](https://www.w3schools.com/python/pandas/pandas_dataframes.asp) |Read From Any| [CSV](https://www.w3schools.com/python/pandas/pandas_csv.asp), [JSON](https://www.w3schools.com/python/pandas/pandas_json.asp) | |

### Intermediate 
|분류 | 설명 | 비고|
|-- | -- |--|
|Cleaning Data | [Empty Cells](https://www.w3schools.com/python/pandas/pandas_cleaning_empty_cells.asp), [Wrong Format](https://www.w3schools.com/python/pandas/pandas_cleaning_wrong_format.asp)  ||
|Cleaning Data | [Wrong Data](https://www.w3schools.com/python/pandas/pandas_cleaning_wrong_data.asp), [Removing Duplicates](https://www.w3schools.com/python/pandas/pandas_cleaning_duplicates.asp) ||
| Visualization | [Plotting](https://www.w3schools.com/python/pandas/pandas_plotting.asp) |--|
| preprocessing | df.get_dummies(), df.to_datetime() |--|

### Advanced 
|분류 | 설명 | 비고|
|-- | -- |--|
|Correlations | [Corr](https://www.w3schools.com/python/pandas/pandas_correlations.asp) |--|
| grouping | df.merge(), df.concate(), **df.pivot_table()** |--|

- refer : **[yotube-[실무] Pandas 데이터 전처리](https://youtube.com/playlist?list=PLhdHuKlSngGzXKDQvC4LF_xVOnXHg_c1q)**, [url-데이터사이언스 스쿨](https://datascienceschool.net/01%20python/04.00%204%EC%9E%A5%20%ED%8C%90%EB%8B%A4%EC%8A%A4%20%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EB%B6%84%EC%84%9D.html)
