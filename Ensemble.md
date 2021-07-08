일반적으로 machine learning의 앙상블 기법은 voting, bagging, booting, stacking 등 이 있다.

* voting은 여러 알고리즘에 대해 예측한 결과로 vote를 수행하는 방법. voting은 majority vote를 하면 hard vote, mean vote를 하면 soft vote라 불리운다.
* bagging(boostrap aggregation)은 하나의 알고리즘으로 boostrap samping(random sampling with replacement)를 수행해서 얻은 각각의 training set으로 학습한 모델로 vote를 수행하는 방법
* boosting은 boostrap sampling을 하되 sequential한 방식으로 틀린 데이터 셋(false positive, true negative)들에 가중치를 더 부여해 나가면서 학습, 예측을 진행하는 방법
* stacking은 여러 다른 모델들의 예측 값을 학습 데이터로 만들어서 예측한 모델과는 다른 모델로 재 학습시켜 결과를 예측하는 방법

## bagging vs boosting

![](https://quantdare.com/wp-content/uploads/2016/04/bb3-800x307.png)