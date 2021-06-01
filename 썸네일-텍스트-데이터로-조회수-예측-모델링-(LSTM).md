유튜브 썸네일의 텍스트 정보(content)와 썸네일에서 텍스트가 차지하는 면적 정보로
조회수를 예측하기 위한 LSTM 모델링을 해보았습니다.

먼저 수집해둔 데이터를 숫자 sequence 형태로 변환하고
이를 train data와 test data로 나눈 후
LSTM 학습을 진행하였습니다.

## 1. 숫자 sequence로 변환
### 1-1. views - one hot encoding
조회수 데이터를 one hot encoding 방식으로 변환합니다.
```
from keras.utils import to_categorical
y = to_categorical(df['views']).astype('int64')
```
### 1-2. area - one hot encoding
텍스트 면적 데이터를 one hot encoding 방식으로 변환합니다.
```
area = to_categorical(df['area']).astype('int64')
```
### 1-3. content - token to sequence
텍스트 토큰을 integer sequence로 변환합니다.

우선 tensorflow의 tokenizer로 각 토큰들을 대응하는 index 값을 지정해서, 숫자로 바꾸어 줍니다.
```
from tensorflow.keras.preprocessing.text import Tokenizer
tokenizer = Tokenizer()
tokenizer.fit_on_texts(X_train)
print(tokenizer.word_index)
```

이때 단어별 빈도를 확인해보면
```
threshold = 2                         
total_cnt = len(tokenizer.word_index) # 단어의 수
rare_cnt = 0                          # 등장 빈도수가 threshold보다 작은 단어의 개수를 카운트
total_freq = 0                        # 훈련 데이터의 전체 단어 빈도수 총 합
rare_freq = 0                         # 등장 빈도수가 threshold보다 작은 단어의 등장 빈도수의 총 합

# 단어와 빈도수의 쌍(pair)을 key와 value로 받는다.
for key, value in tokenizer.word_counts.items():
    total_freq = total_freq + value

    # 단어의 등장 빈도수가 threshold보다 작으면
    if(value < threshold):
        rare_cnt = rare_cnt + 1
        rare_freq = rare_freq + value

print('단어 집합(vocabulary)의 크기 :',total_cnt)
print('등장 빈도가 %s번 이하인 희귀 단어의 수: %s'%(threshold - 1, rare_cnt))
print("단어 집합에서 희귀 단어의 비율:", (rare_cnt / total_cnt)*100)
print("전체 등장 빈도에서 희귀 단어 등장 빈도 비율:", (rare_freq / total_freq)*100)
```
단어 집합(vocabulary)의 크기 : 5882  
등장 빈도가 1번 이하인 희귀 단어의 수: 4211  
단어 집합에서 희귀 단어의 비율: 71.59129547772866  
전체 등장 빈도에서 희귀 단어 등장 빈도 비율: 22.69469145782808  
  
와 같은 결과를 확인할 수 있습니다.  

이제 해당 단어들을 숫자 시퀀스로 변환해줍니다.
```
content = tokenizer.texts_to_sequences(content)
```
그러면 아래와 같은 결과가 나옵니다.  
![token to sequence](https://media.vlpt.us/images/recoder/post/68c57f60-79e8-4c82-8c6c-1034b75a9312/image.png)  

위 사진을 보면 데이터 별로 sequence의 길이가 다르게 나타납니다.
이를 일정하게 통일해 줍니다.

이를 위해 우선 기존 데이터 셋들 각각의 길이를 확인해보면
```
def below_threshold_len(max_len, nested_list):
    cnt = 0
    for s in nested_list:
        if(len(s) <= max_len):
            cnt = cnt + 1
    print('전체 샘플 중 길이가 %s 이하인 샘플의 비율: %s'%(max_len, (cnt / len(nested_list))*100))
max_len = 20
below_threshold_len(max_len, X_train)
```
전체 샘플 중 길이가 20 이하인 샘플의 비율: 99.45833333333334  

이므로 20개를 최대 길이로 만들어 줍니다.
```
content = pad_sequences(content, maxlen = max_len)
```
![.](https://media.vlpt.us/images/recoder/post/416c0b2d-28c1-4869-80fb-60bdb3e39c8b/image.png)

## 2. train data 와 test data 로 나누기
숫자 sequence로 변환 완료된 데이터들을 학습을 위해 train data와 test data로 변환해 줍니다.

### 2-1. 입력 데이터 형성
조회수 예측에 사용 될 텍스트 내용(content)와 면적(area) 값을 합쳐서 하나의 입력 데이터로 만들어 줍니다.
예측할 결과값은 조회수 하나 이므로 y값을 그대로 사용합니다.
```
X = np.concatenate((np.array(content), area), axis=1)
```

### 2-2. train data 와 test data 로 나누기
X, y 각각 train data 와 test data로 나누어 줍니다.
```
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 0.2, random_state = 42)
```


## 3. LSTM 학습
먼저 필요한 기능들을 모두 import 해 줍니다.
```
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Embedding, Dense, LSTM, GRU, Bidirectional
from tensorflow.keras.models import load_model
from tensorflow.keras.callbacks import EarlyStopping, ModelCheckpoint
```

모델을 생성하고 기본적인 설정을 진행합니다.
```
model = Sequential([
    Embedding(total_cnt+1, 100),  ##total_cnt가 아니라 vocab_size로 한번 나오는 단어는 제거하고 다시 해보기 
    LSTM(128,  dropout= 0.2),
    Dense(6,activation='softmax')
])
es = EarlyStopping(monitor='val_loss', mode='min', verbose=1, patience=5)
mc = ModelCheckpoint('Bi-LSTM_class6.h5', monitor='val_acc', mode='max', verbose=1, save_best_only=True)
```

만들어둔 train data로 학습을 진행합니다. 10번 반복으로 설정하였습니다.
```
model.compile(optimizer='adam', loss='CategoricalCrossentropy', metrics=['acc'])
history = model.fit(X_train, y_train, epochs=10, callbacks=[es, mc], batch_size=50, validation_data=(X_test, y_test))
```

## 4. 모델 테스트
학습시킨 모델을 앞서 생성해둔 test data로 사용해 봅니다.
```
loaded_model = load_model('Bi-LSTM_class6.h5')
```

해당 결과를 출력해보면 아래와 같은 결과도 확인할 수 있습니다.
```
print("\n 테스트 정확도: %.4f" % (loaded_model.evaluate(X_test, y_test)[1]))
```
30/30 [==============================] - 0s 6ms/step - loss: 1.7825 - acc: 0.4229  
  
테스트 정확도: 0.4229  
의 결과를 얻을 수 있습니다.

또한 카테고리 별로 결과를 출력해보면
```
from sklearn.metrics import confusion_matrix
conf_mat=confusion_matrix(true, pred)  # confusion matrix 계산
class_accuracy=100*conf_mat.diagonal()/conf_mat.sum(1)  # 각 클래스 별 accuracy 담은 list
class_accuracy = pd.DataFrame(class_accuracy, columns = ['Accuracy']) # dataframe 화하기
cat_to_id = {0:0, 1:1, 10:2, 100:3, 1000:4, 10000:5}
id_to_cat = {0:0, 1:1, 2:10, 3:100, 4:1000, 5:10000}
class_accuracy.insert(0, 'View Category', list(cat_to_id.keys())[:20])
class_accuracy
```
![](https://media.vlpt.us/images/recoder/post/6bcba1ba-0219-4a40-a7b1-1136a775ef6b/image.png)





