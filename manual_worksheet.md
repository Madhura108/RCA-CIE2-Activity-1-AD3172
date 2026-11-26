# Manual calculation worksheet - multiple linear regression (2 features, 6 observations)

Data: diabetes dataset, 6 rows drawn with `df.sample(n=6, random_state=42)`.
x1 = BMI (kg/m²), x2 = mean blood pressure (mm Hg), y = disease-progression index.

## 1. Sample
| obs | bmi | bp | target |
|---|---|---|---|
| 1 | 25.8 | 90.0 | 219.0 |
| 2 | 29.8 | 101.0 | 70.0 |
| 3 | 26.0 | 91.0 | 202.0 |
| 4 | 31.2 | 117.7 | 230.0 |
| 5 | 24.5 | 94.0 | 111.0 |
| 6 | 24.1 | 87.0 | 84.0 |

## 2. Design matrix X (1, x1, x2) and vector y
```
X =
[[  1.    25.8   90.  ]
 [  1.    29.8  101.  ]
 [  1.    26.    91.  ]
 [  1.    31.2  117.67]
 [  1.    24.5   94.  ]
 [  1.    24.1   87.  ]]

y = [219.  70. 202. 230. 111.  84.]
```

## 3. Building blocks
- n = 6.0000
- Σx1 = 161.4000
- Σx2 = 580.6700
- Σx1² = 4,384.1800
- Σx1x2 = 15,768.8040
- Σx2² = 56,833.2289
- Σy = 916.0000
- Σx1y = 24,908.1000
- Σx2y = 89,968.1000

## 4. Normal-equation matrices
```
X'X =
[[    6.       161.4      580.67  ]
 [  161.4     4384.18   15768.804 ]
 [  580.67   15768.804  56833.2289]]

X'y = [  916.  24908.1 89968.1]
```

## 5. Solution of (X'X) b = X'y
det(X'X) = 29,685.0100

```
(X'X)^-1 =
[[17.2453 -0.5529 -0.0228]
 [-0.5529  0.1287 -0.0301]
 [-0.0228 -0.0301  0.0086]]

b = (X'X)^-1 X'y = [-25.4119  -5.2049   3.2868]
```
Gauss-Jordan elimination gives the same b (all row operations are printed in the notebook).

## 6. Fitted equation
y_hat = -25.412 + -5.205·x1 + 3.287·x2

## 7. One prediction and its residual
Observation 1: x1 = 25.8, x2 = 90.0, actual y = 219.0
y_hat = 136.113, residual = 82.887

## 8. Verification with scikit-learn
| coefficient | by hand (normal equations) | scikit-learn | difference |
|---|---|---|---|
| b0 (intercept) | -25.4119 | -25.4119 | 0.0000 |
| b1 (BMI) | -5.2049 | -5.2049 | 0.0000 |
| b2 (BP) | 3.2868 | 3.2868 | -0.0000 |
