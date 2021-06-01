유튜브 썸네일의 텍스트 정보(content)와 썸네일에서 텍스트가 차지하는 면적 정보로
조회수를 예측하기 위한 LSTM 모델링을 해보았습니다.

먼저 수집해둔 데이터를 숫자 sequence 형태로 변환하고
이를 train data와 test data로 나눈 후
LSTM 학습을 진행하였습니다.

## 1. 숫자 sequence로 변환
### 1-1. views - one hot encoding
조회수 데이터를 one hot encoding 방식으로 변환합니다.
```

```