Model | Doer | Log loss | Avg. roc auc | Avg. flatness | Link |
----- | ----- | ------- | ------------ | ------------- | ---- | 
| Baseline | Mikhail | - | 0.9651 | 0.025 | [notebook] (https://github.com/yandexdataschool/PID/blob/master/mikhail_hushchyn/Analysis_scheme_pyroot_tmva_mlp.ipynb)|
| Multiclass. XGBoost. Simple model + baseline features | Mikhail | - | 0.9576 | 0.028 | [notebook] (https://github.com/yandexdataschool/PID/blob/036d8449fe0037a50bf110f3e5abd651984ed3b3/mikhail_hushchyn/Analysis_scheme_xgboost_multiclass.ipynb) |
| Multiclass. XGBoost. Balanced data + weights + baseline features | Mikhail | 0.6702 | 0.9717 | 0.027 | [notebook] (https://github.com/yandexdataschool/PID/blob/caac09f24be22d1dc12afbf5e8a8d67e806072d2/mikhail_hushchyn/Analysis_scheme_xgboost_multiclass.ipynb)
| One vs All. XGBoost. Balanced data + weights + baseline features | Mikhail | - | 0.9712 | 0.029 | [notebook] (https://github.com/yandexdataschool/PID/blob/eef58661792a0b29d906ffe3db7e3131a1433ebf/mikhail_hushchyn/xgboost-multiclass.ipynb)
| Multiclass. XGBoost. Balanced data + weights + all features | Mikhail | 0.6506 | 0.9734 | 0.027 | [notebook] (https://github.com/yandexdataschool/PID/blob/25c5ec7b55eb6177150b953b3c3d3abf2fb71b2d/mikhail_hushchyn/xgboost-multiclass.ipynb)
|Multiclass. XGBoost. 5k balanced data + all features | Evgeny | 0.6799 | 0.9710 | 0.023 | [notebook] (https://github.com/yandexdataschool/PID/blob/master/evgeny_eltyshev/multiclass_xgboost/xgboost_try.ipynb)|
