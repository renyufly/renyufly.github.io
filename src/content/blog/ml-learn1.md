---
title: "ML机器学习各算法代码&数据预处理"
description: ''
date: "2026-11-23"
updatedDate: "2026-11-23"
language: zh-CN
tags:
  - Machine Learning
categories:
  - Machine Learning
comments: false
---
# ML机器学习各算法代码&数据预处理

**AI 的数学基础：**

1. 输入数据（Input Data）：例如：一张猫的图像 $X$
2. 线性代数（Linear Algebra）—— 变换数据：$Z = WX + b$
3. 概率论（Probability Theory）—— 表示预测结果： $P(Y \mid X)$
4. 信息论（Information Theory）—— 衡量预测的信息代价：$\mathcal{L} = -\sum_i p_i \log q_i$  Cross-Entropy Loss（交叉熵损失函数）
5. 微积分（Calculus）—— 计算参数的梯度：$\frac{\partial \mathcal{L}}{\partial W}$
6. 最优化理论（Optimization）—— 更新模型参数： $W \leftarrow W-\eta\nabla_W\mathcal{L}$

| 数据类型             | 应用场景                     | 代表模型                 |
| -------------------- | ---------------------------- | ------------------------ |
| Tabular 表格         | 金融风控、销量预测、客户流失 | XGBoost、LightGBM        |
| Image 图像           | 图像识别、目标检测           | CNN、ViT                 |
| Text 文本            | 文本理解、文本生成           | BERT、GPT                |
| Time Series 时间序列 | 股票、天气、传感器预测       | ARIMA、LSTM、Transformer |
| Graph 图结构         | 社交网络、分子结构           | GNN                      |
| Audio 音频           | 语音识别                     | Whisper、Conformer       |



## 监督学习

### 线性回归 Linear Regression

任务：根据输入特征 X，**预测连续数值** y。   [ Regression ]

核心：找到一条最合适的直线，使预测值与真实值之间的误差尽可能小。

> 例如根据房屋面积预测房价，根据工作年限预测工资。

$$
\hat y=Xw+b
$$

- 数据点与拟合线之间的垂直距离：Residual（残差）
- \(w\)：Weight，权重或斜率。
- \(b\)：Bias，偏置或截距

损失函数：MSE（Mean Squared Error，均方误差）

评估 Metrics:

| Metric                                                    | 含义         | 趋势          |
| --------------------------------------------------------- | ------------ | ------------- |
| MAE  = $\frac{1}{n}\sum |y_i-\hat y_i |$                  | 平均绝对误差 | 越小越好      |
| MSE = $\frac{1}{n}\sum(y_i-\hat y_i)^2$                   | 均方误差     | 越小越好      |
| RMSE = $\sqrt{MSE}$                                       | 均方根误差   | 越小越好      |
| R² = $1-\frac{\sum(y_i-\hat y_i)^2} {\sum(y_i-\bar y)^2}$ | 决定系数     | 越接近 1 越好 |

```py
# 核心步骤
y_pred = X @ w + b
error = y_pred - y

dw = (2 / n) * X.T @ error
db = 2 * np.mean(error)

w -= lr * dw
b -= lr * db
```

```py
import numpy as np

# Training data
X = np.array([[1], [2], [3], [4], [5]])
y = np.array([3, 5, 7, 9, 11])  # 真实值

n_samples, n_features = X.shape

# Initialize parameters
w = np.zeros(n_features)
b = 0.0

lr = 0.01  # Learning Rate（学习率）
epochs = 1000

for epoch in range(epochs):

    # 1. Prediction
    y_pred = X @ w + b    # X @ w 矩阵乘法

    # 2. Calculate loss
    error = y_pred - y  # 预测误差
    loss = np.mean(error ** 2)  # MSE（Mean Squared Error，均方误差）

    # 3. Calculate gradients
    dw = (2 / n_samples) * X.T @ error   # X.T 转置矩阵
    db = 2 * np.mean(error)

    # 4. Update parameters
    w -= lr * dw
    b -= lr * db

print("Weight:", w)
print("Bias:", b)

# Predict new data
X_new = np.array([[6]])
print("Prediction:", X_new @ w + b)
```

实际项目如何调用（Scikit-learn）:

```py
# 核心步骤
model = Model()
model.fit(X_train, y_train)
y_pred = model.predict(X_test)
```

```py
from sklearn.datasets import load_diabetes
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
from sklearn.metrics import (
    mean_absolute_error,
    mean_squared_error,
    r2_score
)
import numpy as np

# 1. Load data
X, y = load_diabetes(return_X_y=True)

# 2. Split data
X_train, X_test, y_train, y_test = train_test_split(
    X, y,
    test_size=0.2,
    random_state=42
)

# 3. Initialize model
model = LinearRegression()

# 4. Train
model.fit(X_train, y_train)

# 5. Predict
y_pred = model.predict(X_test)

# 6. Evaluate
print("MAE:", mean_absolute_error(y_test, y_pred))
print("RMSE:", np.sqrt(mean_squared_error(y_test, y_pred)))
print("R2:", r2_score(y_test, y_pred))

# 7. Inspect parameters
print("Weights:", model.coef_)  # 获取权重
print("Bias:", model.intercept_)
```

Training（训练）与 Inference（推理）分离:

```PY
import joblib
# Save trained model
joblib.dump(model, "linear_regression.joblib")
# Load trained model
loaded_model = joblib.load("linear_regression.joblib")
# Inference
prediction = loaded_model.predict(X_test[:1])
```

### 逻辑回归 Logistic Regression

任务：输出一个 0 到 1 之间的概率   [ Classification ]   

> 例如：假设银行需要根据客户的收入、年龄、贷款金额，预测客户是否会违约：
>
> - y = 0：不会违约（Negative）
> - y = 1：会违约（Positive）

> 与 Linear Regression 的代码结构非常相似，只是在输出层增加了 Sigmoid 函数，并更换了 Loss Function

 **线性分类模型：**一个特征时，决策边界是一个点；两个特征时是一条直线；三个特征时是一个平面；更高维度时是一个 Hyperplane（超平面）。

> 需要处理非线性决策边界，可以引入 Polynomial Features，或使用 Decision Tree、SVM 等其他模型。

损失函数：Binary Cross Entropy（BCE，二元交叉熵），也称为 Log Loss 
$$
L=-\frac{1}{n}\sum_{i=1}^{n} [y_i\log(p_i)+(1-y_i)\log(1-p_i)]
$$
对于单个样本：

- 如果真实类别 y = 1，Loss = −log(p)
- 如果真实类别 y = 0，Loss = −log(1−p)

Logistic Regression 默认通常使用 L2 正则化.

| 对比           |              L1正则化              |         L2 Regularization          |
| -------------- | :--------------------------------: | :--------------------------------: |
|                | $L_{total}=BCE+\lambda\sum_j|w_j|$ | $L_{total}=BCE+\lambda\sum_jw_j^2$ |
| 作用           |         特征筛选、限制权重         |              限制权重              |
| 权重可能变成 0 |                 是                 |              通常不会              |
| 稀疏模型       |                 是                 |                 否                 |
| 适合场景       |            大量无关特征            |        多重共线性、一般任务        |

模型评估 Metrics:

- Confusion Matrix（混淆矩阵）：输出顺序为 [[TN, FP], [FN, TP]]

| 分类Metric    | 公式            | 含义                                     |
| ------------- | --------------- | ---------------------------------------- |
| **Accuracy**  | (TP+TN) / Total | **整体预测正确率**                       |
| **Precision** | TP / (TP+FP)    | **预测为正类**的样本中，有**多少是真**的 |
| **Recall**    | TP / (TP+FN)    | **真实正类**中，有**多少被找出来**       |
| **F1-score**  | 2PR / (P+R)     | Precision 和 Recall 的调和平均           |
| **ROC-AUC**   | ROC 曲线下面积  | 模型区分正负样本的能力                   |
| PR-AUC        | PR 曲线下面积   | 关注正类检索效果，适合不平衡任务         |

Threshold（分类阈值）：降低 Threshold -> Recall 提高或不变，Precision 通常可能下降。

项目应当在 Validation Set 上选择合适的 Threshold，而不是在 Test Set 上。调整 Threshold 不需重训模型。

```py
y_prob = model.predict_proba(X_test)[:, 1]
# Default threshold
y_pred = (y_prob >= 0.5).astype(int)

# Custom threshold
y_pred = (y_prob >= 0.3).astype(int)
```

> 默认情况下，分类阈值通常为 0.5，但实际业务中不一定合适.  
>
> | 业务场景     | 优先考虑     | 原因               |
> | ------------ | ------------ | ------------------ |
> | 癌症筛查     | Recall       | 尽量避免漏诊       |
> | 欺诈检测     | Recall       | 尽量找出欺诈交易   |
> | 垃圾邮件检测 | Precision    | 避免正常邮件被误判 |
> | 一般分类任务 | F1 / ROC-AUC | 综合评估模型能力   |

Imbalanced Data（数据不平衡）：数据不平衡时不能只看 Accuracy。

```py
model = LogisticRegression(
    class_weight="balanced",  # 给少数类别更高的训练权重
    max_iter=1000
)
```

| 其他常见方法 应对 数据不平衡 | 作用                 |
| ---------------------------- | -------------------- |
| Class Weight                 | 增加少数类的损失权重 |
| Oversampling                 | 增加少数类样本       |
| Undersampling                | 减少多数类样本       |
| SMOTE                        | 合成少数类样本       |
| Threshold Tuning             | 调整分类阈值         |
| PR-AUC / Average Precision   | 评估不平衡分类任务   |

```py
# 核心步骤
def sigmoid(z):
    return 1 / (1 + np.exp(-z))

p = sigmoid(X @ w + b)

error = p - y

dw = X.T @ error / n
db = np.mean(error)

w -= lr * dw
b -= lr * db

y_pred = (p >= 0.5).astype(int)  # 预测类别
```

```py
import numpy as np
# Training data
X = np.array([[1], [2], [3], [4], [5], [6]])
y = np.array([0, 0, 0, 1, 1, 1])

n_samples, n_features = X.shape

# Initialize parameters
w = np.zeros(n_features)
b = 0.0

lr = 0.1
epochs = 2000

def sigmoid(z):
    z = np.clip(z, -500, 500)  ''' np.clip 是为了提高数值稳定性，避免指数溢出和 log(0)'''
    return 1 / (1 + np.exp(-z))

for epoch in range(epochs):

    # 1. Prediction
    z = X @ w + b
    p = sigmoid(z)

    # 2. Binary Cross Entropy Loss （BCE，二元交叉熵），也称为 Log Loss
    loss = np.mean(np.logaddexp(0, z) - y * z)
    ''' np.logaddexp() 是为了提高数值稳定性，避免指数溢出和 log(0) '''

    # 3. Calculate gradients
    error = p - y
    dw = X.T @ error / n_samples
    db = np.mean(error)

    # 4. Update parameters
    w -= lr * dw
    b -= lr * db

# Predict new data
X_new = np.array([[2.5], [4.5]])

probabilities = sigmoid(X_new @ w + b)
predictions = (probabilities >= 0.5).astype(int)

print("Weight:", w)
print("Bias:", b)
print("Probabilities:", probabilities)
print("Predictions:", predictions)
```

实际项目使用：

```py
from sklearn.datasets import load_breast_cancer
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import Pipeline
from sklearn.metrics import (
    accuracy_score,
    classification_report,
    confusion_matrix,
    roc_auc_score
)

# 1. Load data
X, y = load_breast_cancer(return_X_y=True)

# 2. Split data
X_train, X_test, y_train, y_test = train_test_split(
    X, y,
    test_size=0.2,
    random_state=42,
    stratify=y
)

# 3. Build pipeline : 将数据预处理和模型训练封装在一起，避免预处理造成的数据泄漏
model = Pipeline([
    ("scaler", StandardScaler()),   # StandardScaler：特征标准化
    ("classifier", LogisticRegression(
        C=1.0,   # 正则化强度的倒数
        solver="lbfgs",  # 优化求解算法
        max_iter=1000,   # 	最大迭代次数
        penalty="l2",   # 正则化类型
        class_weight=None  # 类别权重
    ))
])
'''
# Strong regularization
model = LogisticRegression(C=0.01)

# Weak regularization
model = LogisticRegression(C=100)
'''
'''
Solver	    常用正则化	             特点
lbfgs	     L2	                    默认常用选择
liblinear	 L1、L2	               适合较小的二分类数据集
saga	     L1、L2、Elastic Net    适合较大数据集
sag        	 L2	                   适合较大数据集

实际项目可以先使用默认的 lbfgs，需要 L1 特征筛选时考虑 saga 或 liblinear
'''

# 4. Train
model.fit(X_train, y_train)

# 5. Predict class
y_pred = model.predict(X_test)  # 预测类别

# 6. Predict probability of class 1
y_prob = model.predict_proba(X_test)[:, 1]
''' 数据集的标签为 0 = 恶性、1 = 良性，因此 y_prob 表示预测为良性的概率 '''

# 7. Evaluate
print("Accuracy:", accuracy_score(y_test, y_pred))
print("ROC-AUC:", roc_auc_score(y_test, y_prob))
print(confusion_matrix(y_test, y_pred))
print(classification_report(y_test, y_pred))

```

```py
import joblib

# Save entire pipeline
joblib.dump(model, "logistic_regression.joblib")

# Load pipeline
loaded_model = joblib.load(
    "logistic_regression.joblib"
)

# Inference
X_new = X_test[:1]

prediction = loaded_model.predict(X_new)
probability = loaded_model.predict_proba(X_new)

print(prediction)
print(probability)
```

### **Ridge Regression & Lasso Regression**

Ridge 和 Lasso 并没有改变 Linear Regression 的预测公式，而是改变了 Loss Function，通过限制模型权重来减少 Overfitting。

- Ridge Regression：L2 Regularization
- Lasso Regression：L1 Regularization
- Elastic Net：L1 + L2 Regularization

任务：当数据存在噪声、特征过多或者特征之间高度相关时，模型可能出现权重过大、参数不稳定、Overfitting 等问题。

> 例如 数据集有 100 个特征，但真正有预测价值的可能只有其中一部分。Lasso 可以将部分特征权重变成 0。
>
> Lasso 将某个特征权重设为 0，并不代表这个特征在业务上一定没有价值，特别是存在高度相关特征时。

核心：在原来的 Loss Function 中增加一个惩罚项（Penalty Term）。 模型不再单纯追求训练误差最小，而是在预测准确性和模型复杂度之间寻找平衡
$$
Loss=Training\ Error+Regularization
$$

> Regularization 本质上是在处理 Bias 和 Variance 之间的权衡。
>
> 限制模型复杂度, 减少过拟合, 降低模型对训练数据噪声的敏感程度, 提高泛化能力.

Ridge Regression（L2 正则化）
$$
L=\frac{1}{n}\sum_{i=1}^{n}(y_i-\hat y_i)^2 +\lambda\sum_{j=1}^{d}w_j^2
$$

> 圆形约束区域，最优解通常不在坐标轴上，因此权重通常不为 0

Lasso (L1 正则化) 全称：Least Absolute Shrinkage and Selection Operator。
$$
L=\frac{1}{n}\sum_{i=1}^{n}(y_i-\hat y_i)^2 +\lambda\sum_{j=1}^{d}|w_j|
$$

> 不仅可以缩小权重，还可以让部分权重完全等于 0，从而实现 Feature Selection（特征选择）
>
> 菱形约束区域，最优解容易落在坐标轴的尖角上，使某个权重为 0

Elastic Net（L1 + L2）
$$
L=MSE+\lambda_1\sum_j|w_j| +\lambda_2\sum_jw_j^2
$$

```py
# Ridge Regression 核心步骤
error = X @ w + b - y

dw = 2 * X.T @ error / n
dw += 2 * alpha * w   # 与普通 Linear Regression 相比，只有梯度中增加了一项

db = 2 * np.mean(error)

w -= lr * dw
b -= lr * db
```

```py
# Lasso Regression 核心步骤 - Proximal Gradient Descent (每一步同时更新所有权重)
error = X @ w + b - y

dw = 2 * X.T @ error / n
db = 2 * np.mean(error)

w -= lr * dw
b -= lr * db

w = np.sign(w) * np.maximum(
    np.abs(w) - lr * alpha, 0
)  # Soft Thresholding
```

 sklearn 的 `Lasso` 默认使用的优化方法：Coordinate Descent（坐标下降法）- 固定其他权重，每次只优化一个权重。

实际项目调用：

```py
import numpy as np

from sklearn.datasets import load_diabetes
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import Pipeline

from sklearn.linear_model import (
    LinearRegression,
    Ridge,
    Lasso,
    ElasticNet
)

from sklearn.metrics import (
    mean_absolute_error,
    mean_squared_error,
    r2_score
)

# 1. Load data
X, y = load_diabetes(return_X_y=True)

# 2. Split data
X_train, X_test, y_train, y_test = train_test_split(
    X, y,
    test_size=0.2,
    random_state=42
)

# 3. Define models
models = {
    "Linear": LinearRegression(),

    "Ridge": Ridge(alpha=1.0),  # Alpha 控制正则化的强度
    ''' Alpha 很大	正则化过强，可能欠拟合 '''

    "Lasso": Lasso(
        alpha=1.0,
        max_iter=10000
    ),

    "ElasticNet": ElasticNet(
        alpha=1.0,
        l1_ratio=0.5,  # l1_ratio越大,L1 / Lasso 混合权重 占比越大
        max_iter=10000
    )
}

# 4. Train and evaluate
for name, estimator in models.items():

    model = Pipeline([
        ("scaler", StandardScaler()), # 将不同特征转换到可比较的尺度
        ("regressor", estimator)
    ])

    model.fit(X_train, y_train)   # Train
    y_pred = model.predict(X_test)

    rmse = np.sqrt(
        mean_squared_error(y_test, y_pred)
    )

    mae = mean_absolute_error(y_test, y_pred)
    r2 = r2_score(y_test, y_pred)

    weights = model["regressor"].coef_  # 获取权重

    print(name)
    print("RMSE:", rmse)
    print("MAE:", mae)
    print("R2:", r2)
    print("Weights:", weights)
    print("Non-zero features:", np.count_nonzero(weights))
    print("-" * 30)
```

> 即使 Ridge 和 Lasso 都设置 `alpha=1.0`，也不能认为它们的正则化强度完全相同。因为并不具有完全相同的数学缩放。

应该使用 Cross Validation 来选择 alpha：

```py
import numpy as np

from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import Ridge
from sklearn.model_selection import GridSearchCV

# 1. Pipeline
pipeline = Pipeline([
    ("scaler", StandardScaler()),
    ("regressor", Ridge())
])

# 2. Hyperparameter search space
param_grid = {
    "regressor__alpha": np.logspace(-4, 4, 30)
}

# 3. Cross validation
search = GridSearchCV(
    estimator=pipeline,
    param_grid=param_grid,
    cv=5,
    scoring="neg_root_mean_squared_error",
    n_jobs=-1
)

# 4. Search using training data only
search.fit(X_train, y_train)

# 5. Best model
best_model = search.best_estimator_

print("Best params:", search.best_params_)
print("CV RMSE:", -search.best_score_)

# 6. Final test
y_pred = best_model.predict(X_test)

print(
    "Test RMSE:",
    np.sqrt(mean_squared_error(y_test, y_pred))
)

```

```
Linear Regression 出现过拟合或权重不稳定
        |
        v
是否需要自动 Feature Selection？
        |
        +-- No --> Ridge Regression (L2)
        |          - 缩小权重
        |          - 保留特征
        |          - 缓解多重共线性
        |
        +-- Yes --> 特征之间是否高度相关？
                        |
                        +-- No --> Lasso Regression (L1)
                        |          - 缩小权重
                        |          - 部分权重变为 0
                        |          - 自动特征选择
                        |
                        +-- Yes --> Elastic Net (L1 + L2)
                                    - 自动特征选择
                                    - 稳定权重
                                    - 处理高度相关特征
```

### KNN (**K-Nearest Neighbors，K 近邻**)

KNN 不需要通过 Gradient Descent 学习权重，也没有需要优化的 w 和 b。它直接利用训练样本之间的距离进行预测。     **Lazy Learning（惰性学习）**，因为它将大量计算推迟到预测阶段。

> 后续理解 Similarity Search、Recommendation System、Vector Search

核心：距离相近的样本，往往具有相似的属性。

预测过程：

1. 计算新样本与所有训练样本的距离。
2. 找到距离最近的 K 个样本。
3. Classification：通过**多数投票决定类别**。
4. Regression：通过**平均值预测连续数值**。

Distance Metric（距离度量）：

- Euclidean Distance（欧氏距离）：最常用。 适合 数值型表格数据

  ```py
  distance = np.sqrt(np.sum((x - z) ** 2))
  ```

- Manhattan Distance（曼哈顿距离）： 适合 网格、部分高维数据。

  ```py
  distance = np.sum(np.abs(x - z))
  ```

- Minkowski Distance（闵可夫斯基距离）：前两种距离的统一形式。

- Cosine Similarity（余弦相似度）：在 NLP、Embedding、Recommendation、Vector Search 中常见：

  ```py
  similarity = np.dot(x, z) / (
      np.linalg.norm(x) * np.linalg.norm(z)
  )
  distance = 1 - similarity
  ```

- Hamming ：用于 二进制、离散特征

| K 值   | Bias     | Variance | 风险             |
| ------ | -------- | -------- | ---------------- |
| K 很小 | Low      | High     | Overfitting      |
| K 适中 | Balanced | Balanced | 泛化能力可能较好 |
| K 很大 | High     | Low      | Underfitting     |

使用 Cross Validation 寻找 K。

KNN 特别依赖 Feature Scaling：需要不同特征可以在可比较的尺度上计算距离。

KNN 最大的缺点之一是预测成本：训练数据达到百万级别时，每次预测都计算所有样本的距离，非常昂贵。

```py
# 没有必要对所有距离进行完整排序，只需要找到最小的 K 个距离
def knn_predict(X_train, y_train, x, k=5):
    distances = np.sum(
        (X_train - x) ** 2,
        axis=1
    )

    indices = np.argpartition(
        distances, k - 1
    )[:k]

    return Counter(
        y_train[indices]
    ).most_common(1)[0][0]
```

KNN 搜索算法：

- Brute Force：遍历所有训练样本，计算距离，选择最近邻。   适合 小数据集
- KD-Tree （K-Dimensional Tree）：按特征维度递归划分空间，通过剪枝跳过不可能包含最近邻的区域。
- Ball Tree：将数据组织成层级嵌套的球形区域，利用距离上下界进行剪枝。

```py
# Brute Force
model = KNeighborsClassifier(
    algorithm="brute"
)
'''
algorithm="kd_tree"   # 适合 低维数值数据
algorithm="ball_tree"  # 适合 有一定空间结构的数据
algorithm="auto"   # Automatically choose. 适合 一般 sklearn 项目,不保证选择最快方案
'''
```

**Curse of Dimensionality（维度灾难）**：随着特征维度增加，数据在高维空间中变得相对稀疏，需要更多样本才能覆盖特征空间。在一些常见数据分布下，最近距离与最远距离的相对差异变小。 => 最近邻的区分能力和树搜索的剪枝效率可能下降。

> KNN、K-means、PCA、向量检索等算法都会涉及。

| 解决Method        | 作用                       |
| ----------------- | -------------------------- |
| Feature Selection | 删除无关特征               |
| PCA               | 降低特征维度               |
| Metric Learning   | 学习更有效的距离度量       |
| Embedding         | 学习具有语义意义的向量表示 |
| ANN Search        | 降低大规模近邻搜索成本     |

>  ANN Search（Approximate Nearest Neighbor Search）主要解决搜索效率问题，并不会自动消除高维距离失去区分度的问题。
>
> ```PY
> from sklearn.decomposition import PCA
> 
> model = Pipeline([
>     ("scaler", StandardScaler()),
>     ("pca", PCA(n_components=0.95)), # 保留至少约 95% 的累计解释方差
>     ("classifier", KNeighborsClassifier(
>         n_neighbors=5
>     ))
> ])
> 
> model.fit(X_train, y_train)
> ```
>
> 



```py
# 核心步骤：Distance → Sort → Select K → Vote
distances = np.linalg.norm(X_train - x, axis=1)  # 每个样本的距离

indices = np.argsort(distances)[:k]  # 最近邻索引

labels = y_train[indices]  # 最近邻标签

prediction = Counter(labels).most_common(1)[0][0]
```

```py
# KNN Classification
import numpy as np
from collections import Counter

class KNN:

    def __init__(self, k=3):
        self.k = k

    def fit(self, X, y):
        # Store training data
        self.X_train = np.asarray(X, dtype=float)
        self.y_train = np.asarray(y)
        return self

    def _predict(self, x):

        # 1. Calculate Euclidean distances
        distances = np.sqrt(
            np.sum((self.X_train - x) ** 2, axis=1)
        )
        ''' X_train - x : Broadcasting 同时计算新样本与所有训练样本的特征差值'''

        # 2. Find K nearest neighbors
        k_indices = np.argsort(distances)[:self.k]

        # 3. Get neighbor labels
        k_labels = self.y_train[k_indices]

        # 4. Majority voting
        prediction = Counter(
            k_labels
        ).most_common(1)[0][0]

        return prediction

    def predict(self, X):
        return np.array([
            self._predict(x) for x in X
        ])


# Training data
X_train = np.array([
    [1, 1],
    [2, 1],
    [1, 2],
    [5, 5],
    [6, 5],
    [5, 6]
])

y_train = np.array([0, 0, 0, 1, 1, 1])

# Train
model = KNN(k=3)
model.fit(X_train, y_train)

# Predict
X_test = np.array([
    [2, 2],
    [6, 6]
])

print(model.predict(X_test))

# 分类使用 Majority Voting，回归使用 Mean
def knn_regression(X_train, y_train, x, k=3):
    distances = np.linalg.norm(
        X_train - x, axis=1
    )

    indices = np.argsort(distances)[:k]

    return np.mean(y_train[indices])
```

实际项目调用：

```py
# KNN Classification
from sklearn.datasets import load_breast_cancer
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.neighbors import KNeighborsClassifier
from sklearn.pipeline import Pipeline

from sklearn.metrics import (
    accuracy_score,
    classification_report,
    confusion_matrix,
    roc_auc_score
)

# 1. Load data
X, y = load_breast_cancer(return_X_y=True) # sklearn 自带的 Breast Cancer 数据集

# 2. Split data
X_train, X_test, y_train, y_test = train_test_split(
    X, y,
    test_size=0.2,
    random_state=42,
    stratify=y
)

# 3. Build pipeline
model = Pipeline([
    ("scaler", StandardScaler()),  # Feature Scaling

    ("classifier", KNeighborsClassifier( 
        n_neighbors=5,        # 最近邻数量 K
        weights="uniform",    # 邻居投票权重: 每个邻居的投票权重相同
        metric="minkowski",   # 距离计算方式
        p=2,      # Minkowski 距离参数 (p=1:Manhattan Distance ; p=2:Euclidean)
        n_jobs=-1             # 并行计算任务数
    ))  # KNN 分类模型
])
 
''' Distance Weighted KNN 中，距离越近的邻居，投票权重越大
model = KNeighborsClassifier(
    n_neighbors=5,
    weights="distance"
)
'''

''' KNN Regression:
model = Pipeline([
    ("scaler", StandardScaler()),
    ("regressor", KNeighborsRegressor(
        n_neighbors=5,
        weights="distance"
    ))
])
'''

# 4. Train
model.fit(X_train, y_train)

# 5. Predict
y_pred = model.predict(X_test)
y_prob = model.predict_proba(X_test)[:, 1]

# 6. Evaluate
print("Accuracy:", accuracy_score(y_test, y_pred))
print("ROC-AUC:", roc_auc_score(y_test, y_prob))
print(confusion_matrix(y_test, y_pred))
print(classification_report(y_test, y_pred))

'''  kneighbors() 在相似样本检索、推荐系统等任务中 应用
from sklearn.neighbors import NearestNeighbors

model = NearestNeighbors(n_neighbors=3) # 只负责搜索最近邻，不需要 y，也不负责分类或回归
model.fit(X_train)
distances, indices = model.kneighbors(X_test[:1])  # 获取最近邻距离和索引

print(distances)
print(indices)
'''
```



 Naive Bayes 概率分类 Decision Tree 决策树 分类与回归 SVM/ SVR 最大间隔分类与回归





## 集成学习 Ensemble Learning

Bagging 并行集成 Random Forest 随机森林 多棵随机化决策树 Extra Trees 随机化树集成 AdaBoost 自适应提升 GBDT 梯度提升决策树 XGBoost 高性能梯度提升

LightGBM 高效梯度提升 CatBoost 类别特征处理 Stacking / Blending 多模型融合







## 无监督学习 Unsupervised Learning

K-means 聚类 Hierarchical Clustering 层次聚类 DBSCAN 密度聚类 HDBSCAN 层次密度聚类 GMM 高斯混合模型 概率聚类

EM Algorithm 隐变量参数估计 PCA 线性降维, 去噪 SVD 矩阵分解 t-SNE 高维数据可视化 UMAP 非线性降维 Isolation Forest 异常检测 One-Class SVM 异常检测



## 概率模型与序列模型

Markov Chain 马尔可夫链 HMM 隐马尔可夫模型 CRF 条件随机场, 序列标注 Bayesian Network 概率图模型 Kalman Filter 动态状态估计 Gaussian Process 概率回归





## 特征工程

特征工程（Feature Engineering）就是对原始数据进行人工选择、提取、转换和组合，生成更有利于机器学习模型完成任务的输入数据。

- 人类根据自己的经验，提前告诉模型哪些信息值得关注，以及如何表达这些信息。

- 特征工程通常需要人类理解业务，根据经验提出哪些信息可能有价值，再通过数据和实验验证这些判断。

  > 不需要提前知道哪个特征一定重要，只需要提出合理的候选特征。
  >
  > 模型训练和实验会帮助你判断这些特征是否真的有用

```mermaid
flowchart TD
    A["特征工程 Feature Engineering"]
    A --> B["特征提取<br/>Feature Extraction"]
    A --> C["特征构造<br/>Feature Construction"]
    A --> D["特征转换<br/>Feature Transformation"]
    A --> E["特征选择<br/>Feature Selection"]

    B --> F["从原始数据提取信息<br/>例如从时间戳提取月份"]
    C --> G["生成新特征<br/>例如单价乘以数量"]
    D --> H["改变特征表示方式<br/>例如归一化、编码"]
    E --> I["筛选已有特征<br/>例如删除冗余字段"]
```

| 操作     | 英文名称               | 核心目的     | 举例               |
| -------- | ---------------------- | ------------ | ------------------ |
| 特征提取 | Feature Extraction     | 提取已有信息 | 从订单时间提取月份 |
| 特征构造 | Feature Construction   | 计算新的特征 | 单价 × 数量        |
| 特征转换 | Feature Transformation | 改变表示方式 | 消费金额归一化     |
| 特征选择 | Feature Selection      | 筛选有用特征 | 删除无关字段       |

> 假设你要训练一个机器学习模型预测房价，数据库中有以下原始数据：
>
> | 原始字段 | 数据          |
> | -------- | ------------- |
> | 建造年份 | 2006          |
> | 当前年份 | 2026          |
> | 房屋面积 | 100 m²        |
> | 卧室数量 | 3             |
> | 经纬度   | 31.23, 121.47 |
> | 楼层     | 8             |
> | 总楼层   | 20            |
>
> 你可以直接将这些数据输入模型，但也可以利用人类的经验，构造一些更有价值的特征。
>
> | 人工设计的特征       | 计算方式                | 结果        |
> | -------------------- | ----------------------- | ----------- |
> | 房龄                 | **当前年份 - 建造年份** | 20 年       |
> | 平均每间卧室对应面积 | 房屋面积 / 卧室数量     | 33.3 m²     |
> | 相对楼层             | 楼层 / 总楼层           | 0.4         |
> | 距市中心距离         | **根据经纬度计算**      | 假设为 5 km |
> | 是否为老房子         | 房龄 ≥ 20               | 1           |
>
> - 这些特征不是模型自己发现的，而是程序员或数据科学家根据业务经验设计的。
>
> 例如，房龄可能比建造年份更直接地反映房屋的折旧情况。
>
> 这个过程就是特征工程。



**如果我完全不知道哪些特征重要怎么办？**

工程实践中通常有以下几种解决办法。

| 方法                          | 本质                                   |
| ----------------------------- | -------------------------------------- |
| Domain Knowledge              | 向业务人员**了解业务规律**             |
| EDA（探索性数据分析）         | 使用**统计方法观察**数据               |
| Feature Importance            | 分析训练后的模型如何使用特征           |
| Feature Selection             | 通过算法筛选有用的特征                 |
| Ablation Study（消融实验）    | **删除某个特征**，观察**模型性能变化** |
| Automated Feature Engineering | **自动生成和筛选候选特征**             |
| Representation Learning       | 让**神经网络自动学习**特征表示         |

**消融实验（Ablation Study）**：假设你已经训练了一个包含全部特征的模型，然后每次删除一个特征，重新训练并评估模型。

> 消融实验，其实就是传统软件工程中的**控制变量实验**。

- 删除登录天数后，模型性能明显下降，说明这个特征对当前模型很有价值。
- 删除手机品牌后，模型性能没有明显变化，说明它可能是冗余特征。
- 删除注册月份后，模型性能反而提升，说明它可能引入了噪声，也可能只是实验波动，需要进一步验证。



**如果连候选特征都想不到：**就是表征学习（Representation Learning）能够发挥作用。

假设你有大量用户行为日志：

```
用户A：
登录 → 浏览 → 搜索 → 加购 → 购买 → 登录
用户B：
登录 → 浏览 → 退款 → 退出 → 长期未登录
```


你不一定知道哪些行为组合与用户流失相关，也不知道应该设计什么统计特征。

- 那么可以将编码后的行为序列输入 神经网络 NN，让模型自动学习有用的行为表征。

| 务场景           | 常见技术选择            |
| ---------------- | ----------------------- |
| 银行信用风险预测 | 特征工程 + 传统机器学习 |
| 电商用户流失预测 | 特征工程 + LightGBM     |
| 广告点击率预测   | 特征工程 + 深度学习     |
| 推荐系统         | 特征工程 + 表征学习     |
| 图像识别         | 深度学习                |
| 大语言模型       | 深度学习与表征学习      |

对于结构化业务数据，人工特征工程依然非常有效，而且通常具有计算成本低、可解释性较强等优势。

### **特征提取**

特征提取（Feature Extraction）：原始数据中已经包含某些信息，但是这些信息没有以适合模型使用的形式存在，因此需要将其提取出来。  强调从原始数据中获取有用的信息。

> 例如，原始数据是一个订单时间：
>
> ```
> order_time = "2026-12-03 14:30:25"
> ```
>
> 从中提取特征：
>
> ```
> month = 12day = 3hour = 14weekday = 3
> ```
>
> 这些信息原本就包含在时间戳中，只是没有被单独表示出来。

> 一段商品评论：
>
> ```
> text = "这个商品质量很好，物流也很快"
> ```
>
> 可以从中提取文本长度、关键词出现次数、情感倾向等特征。

**常见特征提取方法**

| 方法                 | 英文名称                      | 举例                                      |
| -------------------- | ----------------------------- | ----------------------------------------- |
| **时间信息**提取     | Datetime Extraction           | 从时**间戳提取小时**、月份                |
| **字符串**提取       | String Extraction             | 从**邮箱地址提取域名**                    |
| **词袋**模型         | Bag of Words                  | 统计**文本中各单词出现次数**              |
| **TF-IDF**           | TF-IDF                        | 提取**能够区分不同文档的关键词权重**      |
| **N-gram**           | N-gram                        | 从**文本提取连续两个或多个词的组合**      |
| **图像特征**提取     | Image Feature Extraction      | 提取**图像的边缘、颜色、纹理**            |
| 音频特征提取         | Audio Feature Extraction      | 从音频中提**取频率信息**                  |
| 主成分分析           | **PCA**                       | 从**100维数据中提取10个主要成分**         |
| 词嵌入               | Word Embedding                | 将单词表示为稠密向量                      |
| **神经网络特征**提取 | Neural Feature Extraction     | 使用 **CNN 提取图像特征**                 |
| **上下文特征**提取   | Contextual Feature Extraction | 使用 **Transformer 提取文本的上下文信息** |

- 特征提取既可以通过人工编写规则实现，也可以通过表征学习自动实现。

### 特征构造

特征构造（Feature Construction）本质上就是通过数学运算、统计计算、业务规则等方式，将原始数据转换成更有利于模型学习的输入数据。

以下是常见的方法，统一以电商业务为例。

| 特征构造方法     | 英文名称                 | 举例                                         |
| ---------------- | ------------------------ | -------------------------------------------- |
| 算术运算         | Arithmetic Features      | 商品单价 × 数量 = 订单金额                   |
| 比率特征         | Ratio Features           | 退款次数 / 购买次数 = 退款率                 |
| 差值特征         | Difference Features      | 本月消费金额 − 上月消费金额                  |
| 交叉特征         | Feature Crossing         | 用户所在城市 × 商品类别，形成组合类别        |
| 统计**聚合**     | Aggregation Features     | 用户历史订单的均值、最大值、总金额           |
| 计数特征         | Count Features           | 用户历史购买**次数**                         |
| 频率特征         | Frequency Features       | 用户平均每天登录次数                         |
| 时间特征         | Time Features            | 从订单时间提取小时、星期、月份               |
| **时间间隔**特征 | Recency Features         | 当前时间 − 最近一次登录时间                  |
| **滑动窗口**特征 | Rolling Window Features  | **最近7天**的平均消费金额                    |
| 滞后特征         | Lag Features             | 用户昨天的消费金额                           |
| 趋势特征         | Trend Features           | **最近30天**消费金额的**变化趋势**           |
| 分箱特征         | Binning                  | 将**年龄划分为18–25岁**、26–35岁等区间       |
| 布尔特征         | Boolean Features         | 用户**是否购买**过商品                       |
| 多项式特征       | Polynomial Features      | 消费金额的**平方** \(x^2\)                   |
| **对数**变换     | Log Transformation       | 对消费金额计算 \(\log(1+x)\)                 |
| **类别编码**     | Categorical Encoding     | 将商品类**别转换为 One-Hot 向量**            |
| **周期性**编码   | Cyclical Encoding        | 使用 **sin、cos 表示一天中的24小时**         |
| **排名**特征     | Rank Features            | 用户消费金额在所有用户中的排名               |
| 缺失指示特征     | Missing Indicator        | 用户是否填写收货地址                         |
| 文本特征         | Text Features            | 商品**评论的字数**、关键词出现次数           |
| 降维特征         | Dimensionality Reduction | 使用 **PCA 将100维特征转换为10维**           |
| 学习型特征       | Learned Features         | 使用 **Embedding 将商品 ID 转换为128维向量** |

> 严格来说，编码、对数变换、降维等也可以归入特征转换（Feature Transformation）

可以归纳为几类熟悉的操作：

| 基本操作     | 对应特征方法                |
| ------------ | --------------------------- |
| 数学运算     | 加减乘除、平方、对数        |
| 统计计算     | SUM、AVG、COUNT、MAX、MIN   |
| 时间序列分析 | 滑动窗口、滞后、趋势        |
| 条件判断     | 布尔特征、分箱、缺失指示    |
| 数据编码     | One-Hot、周期性编码         |
| 数据组合     | 特征交叉                    |
| 线性代数     | PCA、矩阵投影               |
| 参数学习     | Embedding、神经网络特征提取 |

**特征工程并不存在一套固定的特征构造公式。原则上，任何能够将原始数据转换为有助于模型完成任务的信息的函数，都可以成为特征构造方法。**

### **特征转换**

两者都属于特征工程，本质上都是对数据执行某种转换函数，只是目的有所不同：

- **特征构造（Feature Construction）强调创造新的特征**

  > 假设原始数据为：单价和数量。
  >
  > 通过计算构造一个新特征： `total_amount = price * quantity`  
  >
  > 现在增加了订单总金额这个具有独立业务含义的特征。

- **特征转换（Feature Transformation）强调改变已有特征的表示方式。**

  > 假设原始数据为：年龄和工资。但两个特征的数值尺度差异很大，于是进行归一化（Normalization）：
  >
  > ```python
  > age = 25
  > salary = 100000
  > age_normalized = age / 100           # 0.25
  > salary_normalized = salary / 200000  # 0.5
  > ```
  >
  > 年龄仍然是年龄，工资仍然是工资，只是改变了数值的表示方式，使其更适合某些模型进行计算和训练。

**常见特征转换方法**

| 方法         | 英文名称                 | 举例                           |
| ------------ | ------------------------ | ------------------------------ |
| 归一化       | **Normalization**        | 将**数值缩放至 [0, 1]**        |
| 标准化       | **Standardization**      | 将数据**转换为均值0、标准差1** |
| **对数**变换 | Log Transformation       | 10000 → \(\ln(10001)\)         |
| **独热**编码 | **One-Hot** Encoding     | 红色 → [1, 0, 0]               |
| 标签编码     | Label Encoding           | 红、绿、蓝 → 0、1、2           |
| 分箱         | Binning                  | 年龄25 → 青年                  |
| 周期性编码   | Cyclical Encoding        | 小时 → sin、cos 数值           |
| 降维         | Dimensionality Reduction | PCA 将100维向量转换为10维      |
| 幂变换       | Power Transformation     | \(x\rightarrow\sqrt{x}\)       |
| 截断         | Clipping                 | 将超过1000的数值限制为1000     |

### **特征选择**

特征选择（Feature Selection）强调从已有特征中筛选有用的特征。

- 特征选择的主要目的包括减少无关信息、降低过拟合风险、减少计算开销，以及提高模型的可解释性。

> 假设经过特征工程，我们已经获得了以下用户特征：
>
> ```
> features = [    "age",    "gender",    "phone_brand",    "login_count",    "order_count",    "total_amount",    "days_since_login",    "refund_rate"]
> ```
>
> 但是，并不是所有特征都有助于预测用户流失。
>
> 经过数据分析和模型实验后，假设发现年龄、性别和手机品牌没有提供明显的额外预测价值，于是只保留：
>
> ```
> selected_features = [    "login_count",    "order_count",    "total_amount",    "days_since_login",    "refund_rate"]
> ```
>
> 这个筛选过程就是特征选择。

特征选择通常分为三大类。

| 类别               | 核心思想                                 |
| ------------------ | ---------------------------------------- |
| Filter（过滤法）   | 通过**统计分析筛选**特征                 |
| Wrapper（包裹法）  | 通过**反复训练模型筛选**特征             |
| Embedded（嵌入法） | 利用模型**训练过程中产生的信息筛选**特征 |

具体方法如下：

| 方法                | 所属类别 | 举例                                       |
| ------------------- | -------- | ------------------------------------------ |
| 方差筛选            | Filter   | **删除****所有用户取值都相同**的字段       |
| 相关性筛选          | Filter   | 根据**特征与预测目标的相关性筛选**         |
| 互信息              | Filter   | 衡量特征包含多少关于预测目标的信息         |
| 卡方检验            | Filter   | 检验商品类别与用户流失是**否存在统计关联** |
| 前向选择            | Wrapper  | 从**零个特征开始**，**逐步添加有效**特征   |
| 后向消除            | Wrapper  | 从**全部特征开始**，**逐步删除无用**特征   |
| 递归特征消除（RFE） | Wrapper  | **反复训练**模型**并删除重要性较低**的特征 |
| L1 正则化（Lasso）  | Embedded | 将**部分特征对应的权重压缩为0**            |
| 树模型特征重要性    | Embedded | 根据 LightGBM 的特征重要性筛选字段         |

- 注意，单个特征的重要性较低，不代表它与其他特征组合后也没有价值。 要在 验证set 上测试。



## EDA

EDA（Exploratory Data Analysis，探索性数据分析）就是在正式训练模型之前，使用统计计算、数据查询和可视化等手段，观察数据的特点、质量以及潜在规律。

> 其实就是对业务数据执行 SQL 查询、统计聚合和可视化分析，只不过目的是为后续的机器学习提供依据。

```mermaid
flowchart TD
    A["明确业务问题"] --> B["收集原始数据"]
    B --> C["EDA 探索性数据分析"]
    C --> D["发现数据质量问题"]
    C --> E["发现潜在的数据规律"]
    D --> F["数据清洗"]
    E --> G["特征工程"]
    F --> G
    G --> H["模型训练"]
    H --> I["模型评估"]
    I -->|效果不佳| C
```

> 假设公司给了你10万名用户的历史数据，要求你**预测**哪些用户未来30天可能**流失**。
>
> - 但是，你对电商业务并不熟悉，也不知道应该设计哪些特征。
>
> 这时就可以先进行 EDA。
>
> 1. 查看数据的基本情况
>
>   首先观察原始数据。
>
>   | 用户ID | 距上次登录天数 | 近30天订单数 | 近30天消费金额 | 是否流失 |
>   | ------ | -------------- | ------------ | -------------- | -------- |
>   | 1001   | 2              | 5            | 1200           | 0        |
>   | 1002   | 45             | 0            | 0              | 1        |
>   | 1003   | 3              | 2            | 350            | 0        |
>   | 1004   | 30             | 0            | 0              | 1        |
>   | 1005   | 7              | 3            | 500            | 0        |
>   | 1006   | 15             | 1            | 99             | 1        |
>
> ```py
> import pandas as pd
> df = pd.read_csv("users.csv")
> 
> df.head()          # 查看前几行
> df.shape           # 数据行数和列数
> df.info()          # 字段类型、非空值数量
> df.describe()      # 均值、标准差、最大值等
> df.isnull().sum()  # 缺失值数量
> ```
>
> - 检查数据结构和数据质量
>
> 2. 分析**数据分布（Distribution）**
>
>   例如，观察用户最近30天的消费金额。
>
>   发现大部分用户的消费金额较低，只有少部分用户消费金额非常高。这种分布称为右偏分布（Right-skewed Distribution）。根据这个发现，你可以考虑构造一个新特征 $x'=\log(1+x)$ .
>
>   ```py
>   import numpy as np
>   df["log_amount"] = np.log1p(df["amount"])
>   ```
>
>   > 对数变换可以压缩极大值与普通数值之间的差距，在某些模型中有助于改善训练效果，但并不是所有模型都需要这种转换。
>
> - **发现**消费金额**分布不均匀**：EDA。
> - 对消费金额**进行对数变换**：特征工程。
> 3. 分析**特征与预测目标之间的关系** （ EDA 中非常重要）
>
>   假设我们按照用户**距离上次登录的天数**进行分组，然后统计每组的**流失率**。
>
>   > 通过这个统计结果，发现：距离上次登录的天数 可能是一个有价值的预测特征。
>   >
>   > 不需要提前理解所有电商业务规律，也可以通过数据分析发现候选规律。
>
> 4. 分析**特征之间的相关性**
>
>   计算不同特征之间的 Pearson 相关系数：Correlation Matrix（相关系数矩阵）
>
>   - -1 负相关
>   - +1 正相关
>
>   ```py
>   import seaborn as sns
>   import matplotlib.pyplot as plt
>   
>   corr = df.corr(numeric_only=True)
>   
>   sns.heatmap(corr, annot=True, cmap="coolwarm")
>   plt.show()
>   ```
>
>   > 从图中可以发现：
>   >
>   > - 未登录天数与流失的相关系数为 0.81，值得关注。
>   > - 订单数量与消费金额的相关系数为 0.92，可能存在信息冗余。
>   > - 退款次数与流失的相关系数为 0.21，线性相关性相对较弱。
>
> - 相关系数接近0并不代表两个变量没有关系，它们仍可能存在非线性关系。因此不能仅凭相关系数删除特征。
>
> 5. 发现**异常值和缺失值**
>
>   例如，经过统计发现：
>
>   | 字段     | 异常情况     | 可能的处理方式         |
>   | -------- | ------------ | ---------------------- |
>   | 用户年龄 | 300岁        | 检查数据来源           |
>   | 消费金额 | -99999元     | 检查退款记录或数据错误 |
>   | 登录次数 | NULL         | 判断是缺失还是从未登录 |
>   | 注册时间 | 晚于当前时间 | 检查时间记录           |
>   | 用户ID   | 重复         | 检查数据聚合逻辑       |
>
> - 发现问题属于 EDA，**实际修复问题属于数据清洗**。

| EDA 发现                     | 后续特征工程决策         |
| ---------------------------- | ------------------------ |
| 长期未登录的用户更容易流失   | 构造距上次登录天数       |
| 消费金额呈右偏分布           | 尝试对数变换             |
| 近期消费下降的用户流失率较高 | 构造消费金额变化率       |
| 周末与工作日的行为不同       | 构造周末活跃度           |
| 订单数与消费金额高度相关     | 实验验证是否需要同时保留 |
| 部分用户从未购买商品         | 构造是否购买过的布尔特征 |

**业务知识提供假设，EDA 提供数据证据，模型训练和评估验证这些特征是否真正有用。**

**通常分析哪些内容：**

| 分析类型     | 英文名称               | 本质                       |
| ------------ | ---------------------- | -------------------------- |
| 描述性统计   | Descriptive Statistics | 均值、方差、中位数等       |
| 单变量分析   | Univariate Analysis    | 观察**单个字段的分布**     |
| 双变量分析   | Bivariate Analysis     | 观察两个变量之间的关系     |
| 多变量分析   | Multivariate Analysis  | 分析**多个变量之间**的关系 |
| 缺失值分析   | Missing Value Analysis | 检查 NULL 和缺失比例       |
| 异常值分析   | Outlier Analysis       | 寻找**异常数据**           |
| 相关性分析   | Correlation Analysis   | 计算变量之间的**相关程度** |
| 类别分布分析 | Class Distribution     | 检查训练标签的比例         |

> 主要是传统统计学和数据分析方法在机器学习中的应用

| 术语                | 通俗理解                           |
| ------------------- | ---------------------------------- |
| EDA                 | 先观察数据，寻找规律               |
| Data Cleaning       | 修复数据质量问题                   |
| Feature Engineering | 根据业务知识和数据规律构造输入特征 |
| Feature Selection   | 筛选有用的输入特征                 |
| Model Training      | 优化模型参数                       |
| Model Evaluation    | 验证模型效果                       |





## 贝叶斯优化（Bayesian Optimization）

**贝叶斯优化（Bayesian Optimization）\**是一种专门用于优化\**“黑盒函数”**（不知道内部公式，且每次评估成本极高）的全局优化算法。

最经典的用途就是**超参数调优（Hyperparameter Tuning）**——比如寻找神经网络的最佳学习率、层数或正则化系数，目标是用**最少的实验次数**，找到让模型准确率最高的那组参数。



训练一个大型机器学习模型，跑一次完整的训练往往需要数小时甚至数天（评估成本极高），而且不知道“学习率”和“最终准确率”之间的具体数学公式（黑盒函数）。

面对这种情况，传统方法往往效率低下：

- **网格搜索（Grid Search）**：把**参数切分成整齐的格子**，挨个死板试一遍。一旦参数多了（维度高），计算量会呈指数级爆炸，而且大量时间浪费在明显表现很差的参数区域。
- **随机搜索（Random Search）**：在参数空间里盲目随机。虽然比网格搜索稍好，但**每次试验都是孤立的——前 10 次实验惨败的教训，完全不会指导第 11 次该往哪试**。

贝叶斯优化的核心：会利用过去每一次实验的结果，动态建立一张关于“参数与得分”的概率地图，每次都极其聪明地挑选最有潜力的下一个测试点。



| **对比维度**         | **网格搜索 (Grid Search)** | **随机搜索 (Random Search)** | **贝叶斯优化 (Bayesian Optimization)**                       |
| -------------------- | -------------------------- | ---------------------------- | ------------------------------------------------------------ |
| **选点逻辑**         | 机械遍历预设网格           | 独立均匀随机抽样             | 根据历史结果动态推理，专挑高潜力点                           |
| **是否利用历史信息** | 否                         | 否                           | **是（核心优势）**                                           |
| **并行能力**         | 极强（可同时跑所有组合）   | 极强（可完全并行）           | 较弱（本质上是**串行迭代**，需等上一轮出结果，虽有批量并行改进版） |
| **单次评估耗时高时** | 极其浪费算力               | 较浪费算力                   | **最省算力，收敛最快**                                       |
| **适用维度**         | 仅限 1~3 个参数            | 中低维度                     | 适合 20 维以下连续/离散混合参数（超高维下高斯过程计算变慢）  |
