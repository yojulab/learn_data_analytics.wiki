- offical : https://pandas.pydata.org/docs/reference/index.html

### refer 
+ **pandas 강의 순서 : [yotube - [실무] Pandas 데이터 전처리](https://youtube.com/playlist?list=PLhdHuKlSngGzXKDQvC4LF_xVOnXHg_c1q)**
+ [데이터사이언스 스쿨-url](https://datascienceschool.net/01%20python/04.00%204%EC%9E%A5%20%ED%8C%90%EB%8B%A4%EC%8A%A4%20%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EB%B6%84%EC%84%9D.html)
+ [git](https://github.com/KeithGalli/pandas)

#### 이해 위한 필요 설명
Series = list
DataFrame = dict
dataframe.describe() :  각 항목 그래프로 표현, 설명
#### package
```
numpy
[pandas.DataFrame.replace](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.replace.html)  
to_save(.., encoding='utf-8-sig')
dataframe.dropna(.., subset=?, thresh=?)
dataframe.fillna(value=alt)   # alt='age':0,'gender':'U'
dataframe.get_dummies()
dataframe.to_datetime()
dataframe.query()
dataframe.merge(), concate()
dataframe.group()
dataframe.pivot_table()
```