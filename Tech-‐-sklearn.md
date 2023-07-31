- offical : https://scikit-learn.org/stable/modules/classes.html

#### Quick start
```
import pandas
from sklearn import linear_model

df = pandas.read_csv("data.csv")

X = df[['Weight', 'Volume']]
y = df['CO2']

regr = linear_model.LinearRegression()
regr.fit(X, y)
predictedCO2 = regr.predict([[2300, 1300]])

print(predictedCO2)
```
#### Beginner 
|분류 | 설명 | 비고|
|-- | -- |--|
|regression | [multiple_regression](https://www.w3schools.com/python/python_ml_multiple_regression.asp) |[Linear](https://www.w3schools.com/python/python_ml_linear_regression.asp), [Polynomial](https://www.w3schools.com/python/python_ml_polynomial_regression.asp)|
|Classfication | [DecisionTree](https://www.w3schools.com/python/python_ml_decision_tree.asp), [Logistic Regression](https://www.w3schools.com/python/python_ml_logistic_regression.asp) |[youtube-트리 구조 그리기 및 설명 변수 중요도](https://www.youtube.com/hashtag/%ED%8C%8C%EC%9D%B4%EC%8D%AC)|
| Clustering | [Hierarchical](https://www.w3schools.com/python/python_ml_hierarchial_clustering.asp), [KNN](https://www.w3schools.com/python/python_ml_knn.asp) |--|

### Intermediate 
|분류 | 설명 | 비고|
|-- | -- |--|
|preprocessing | [Scale](https://www.w3schools.com/python/python_ml_scale.asp), [Categorical Data](https://www.w3schools.com/python/python_ml_preprocessing.asp) | |
|Modeling|Grid Search, [Cross Validation](https://www.w3schools.com/python/python_ml_cross_validation.asp), [K-means](https://www.w3schools.com/python/python_ml_k-means.asp)||
|Evaluation | [Train/Test](https://www.w3schools.com/python/python_ml_train_test.asp), [Confusion Matrix](https://www.w3schools.com/python/python_ml_confusion_matrix.asp), [AUC - ROC Curve](https://www.w3schools.com/python/python_ml_auc_roc.asp) |R2|
|Bootstrap Aggregation|[Bagging](https://www.w3schools.com/python/python_ml_bagging.asp)||

### Advanced 
|분류 | 설명 | 비고|
|-- | -- |--|
|Sampling | -- |--|
