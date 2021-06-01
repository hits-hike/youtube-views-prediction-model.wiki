YoutubeAPI로 모으로, AWS API로 분석한
유튜브 영상 썸네일과 조회수를 LSTM으로 분석하기 전,
전처리를 해 주었던 방법입니다.

AWS에서 불러온 데이터를 그대로 저장해 두었으므로, 이를 모델링에 활용할 수 있는 형태로 변환하는 것입니다.

## 1. 필요한 정보 추출

앞서 불러온 텍스트에 대한 정보엔 Text 내용, 가로세로 길이, 위치가 있습니다.
이 중 유의미한 정보들을 가장 간단한 형태로 추리기 위해
- 텍스트 내용
- 썸네일 중 텍스트가 차지하는 면적
로 정보를 정리하였습니다.

따라서
- content : 단어/줄 단위로 끊어여 넘어오는 Text 내용을 하나로 합친 것
- area : 각 면적을 값의 합
만들어 썸네일 속 텍스트에 대한 정보를 이 2가지 값으로 변환합니다.

### 1-1. 정보 불어오기 & Data Frame 생성
먼저 기존에 수집해준 정보를 불러옵니다.
```
import pandas as pd
data_original = pd.read_csv("../../data/english_data_including_thumbnailtext.csv")
df = pd.DataFrame(data_original)
```
그리고 불러온 데이터에 content와 area를 저장하기 위한 column을 추가해 줍니다.
```
df['thumbnail_text_content']='not-yet'
df['thumbnail_text_area']=-1
```
이때 불러온 데이터 중 thumbnail_text의 경우,
본래 Dictionary type이지만 csv에서 불러오면 string 형태로 넘어오게 됩니다.
따라서 해당 내용을 다시 Dictionary type으로 바꿔줍니다.
```
for index in range(0, len(df)):
    df['thumbnail_text'][index] = eval(df['thumbnail_text'][index])
```

### 1-2. 텍스트 내용과 면적 계산
불러온 데이터 중 content와 area 값을 계산해줍니다.

분석한 값은 같은 내용이 줄(LINE) 단위와 단어(WORD) 단위로 각각 한번씩 나와 중복되게 됩니다.
따라서 그 중 LINE 정보만 활용합니다.
또한 부정확한 정보나 무의미한 값을 없애기 위해 confidence는 70 이상인 값만 활용합니다.
width, height, area 너무 길기 때문에 소수점 5째 자리까지만 활용하였습니다.
```
for index in range(len(df)):
    content=''
    area=0
    for detected in df['thumbnail_text'][index]['TextDetections']:
        if(detected['Type']=="LINE" and detected['Confidence']>70):
            content = content + detected['DetectedText'] + ' '
            width = round(detected['Geometry']['BoundingBox']['Width'], 5)
            height = round(detected['Geometry']['BoundingBox']['Height'], 5)
            area = round(area + width * height, 5)
    df.loc[index, 'thumbnail_text_content'] = content
    df.loc[index, 'thumbnail_text_area'] = area
```


## 2. 전처리 
LSTM 모델에서 활용할 수 있도록 앞서 정리해둔 내용을
간단한 숫자나 문자열 형태로 전처리해 준다.

조회수와 면적(area)값은 범위별로 나누어 5~6가지의 정수로 변환하고
내용(content)는 token 형태로 정리해 주었습니다.

우선 모델링에 사용할 정보만 새로운 dataframe으로 정리해주고 시작합니다.
```
data_cat = df.copy()           
#print(data_cat.info())           
data_cat['views'] = (data_cat['view'].floordiv(1000))
data_cat['content'] = data_cat['thumbnail_text_content'].fillna('  ')
data_cat['area'] = (data_cat['thumbnail_text_area']*10000).astype('int64')
data_cat.drop(['view', 'thumbnail_text_content', 'thumbnail_text_area'], axis='columns', inplace=True)
data_cat.head(4)
```
drop 부분에서 views, area, content제외한 다른 column이 있다면 모두 제거해 줍니다.

### 2-1. 조회수 전처리
조회수를 범위에 따라 0~5의 정수로 변환합니다.
```
import math
for index, view in enumerate(data_cat['views']):
  if view >=10000:  data_cat['views'][index] =  5
  elif view >=1000:  data_cat['views'][index] =  4
  elif view >=100:  data_cat['views'][index] = 3
  elif view >=10: data_cat['views'][index] = 2
  elif view > 0: data_cat['views'][index] = 1
  else data_cat['views'][index] = 0
```

### 2-2. area 전처리
면적값을 범위에 따라 0~4의 정수로 변환합니다.
```
import math
for index, area in enumerate(data_cat['area']):
    if area >=3000:  data_cat['area'][index] =  4
    elif area >=1000:  data_cat['area'][index] =3
    elif area >=100:  data_cat['area'][index] = 2
    elif area >=1: data_cat['area'][index] = 1
    else : data_cat['area'][index] = 0
```

### 2-3. content 전처리
우선 token들을 저장할 column을 추가해줍니다.
```
data_cat['content_tokens']=None
```
영문 전처리 도구인 nltk 중 단어 단위로 잘라주는 word_tokenize와 단어의 원형을 찾아주는 PorterStemmer를 이용해 token으로 변환합니다.

```
import nltk
#nltk.download('punkt')
#nltk.download('wordnet')
from nltk.tokenize import word_tokenize
from nltk.stem import PorterStemmer

for index in range(len(df)):
    data_cat['content_tokens'][index] = word_tokenize(data_cat['content'][index])

st1 = PorterStemmer()
for index in range(len(df)):
    data_cat['content_tokens'][index] = [st1.stem(w) for w in data_cat['content_tokens'][index]]
```

## csv 파일로 저장
```
data_cat.to_csv("../../data/english_thumbnailtext_preprocessed.csv", header=True, index=False)
```



