썸네일 이미지 속 텍스트 데이터를 추출하기 위해 AWS API를 활용하였습니다.

### 1. AWS API 사용을 위한 설정
설정 방법은 공식 홈페이지에 설명이 자세히 나와있으므로, 그대로 따라가면 됩니다.
https://docs.aws.amazon.com/rekognition/latest/dg/getting-started.html

### 2. 텍스트 데이터를 분석할 이미지 url 불러오기
위 설정을 마쳤다면,
앞서 수집해둔 썸네일 이미지를 AWS API로 보내 Text 정보를 불러오는 작업을 시작합니다.

이를 위해 우선 앞서 수집해둔 썸네일 이미지 url을 불러옵니다.  
```
data_original = pd.read_csv("../../data/english_data_including_thumbnailtext.csv")
df = pd.DataFrame(data_original)
df
```

### 3. AWS로 분석 실행
불러온 데이터를 APW로 보내 분석을 실시합니다.

우선 필요한 기능을 import 합니다.
```
import boto3
from urllib.request import urlopen
from PIL import Image
```

url을 통해 AWS Image Detect_Text를 수행하는 기본 코드는 아래와 같습니다.  
`client.detect_text(Image={'Bytes': urlopen(url주소 1개).read()})`

이를 반복문을 통해 모든 썸네일에 대해 수행합니다.
이때 반복 호출을 피하기 위해, 우선 불러온 내용을 정제 없이 모두 저장하였습니다.
AWS Image Detection API는 프리티어가 5000번으로 한정적이고, 이후 호출 시 마다 추가 과금되므로 호출 횟수를 최소화하기 위함입니다.

먼저 분석한 내용을 저장할 column을 생성합니다.
```
df['thumbnail_text'] = 'not-yet'
```

그리고 반복문을 통해 수집을 실시합니다.  
잘못된 url 등 문제가 발생하는 경우를 대비해서 예외처리를 하고, 그 경우 'error'라는 string을 저장하도록 하였습니다.
```
for index in range(start_index, len(df)):
    try:
        response = client.detect_text(Image={'Bytes': urlopen(df['thumbnail'][index]).read()})
        df['thumbnail_text'][index]=response
        print(index)
    except:
        df['thumbnail_text'][index]='error'
        print(index, 'error')
        pass
```


### 4. 결과 및 저장

AWS 호출 한 번 당 Response Syntax은 아래와 같습니다.
```
{'TextDetections': [{'DetectedText': 'Sweets',
   'Type': 'LINE',
   'Id': 0,
   'Confidence': 89.78119659423828,
   'Geometry': {'BoundingBox': {'Width': 0.2719896733760834,
     'Height': 0.23932215571403503,
     'Left': 0.13738571107387543,
     'Top': 0.08321105688810349},
    'Polygon': [{'X': 0.14179900288581848, 'Y': 0.08321105688810349},
     {'X': 0.4093753695487976, 'Y': 0.09998105466365814},
     {'X': 0.40496209263801575, 'Y': 0.3225332200527191},
     {'X': 0.13738571107387543, 'Y': 0.30576321482658386}]}},
  {'DetectedText': 'How',
   'Type': 'LINE',
   'Id': 1,
   'Confidence': 77.16109466552734,
   'Geometry': {'BoundingBox': {'Width': 0.23749999701976776,
     'Height': 0.20000000298023224,
     'Left': 0.171875,
     'Top': 0.28333333134651184},
    'Polygon': [{'X': 0.171875, 'Y': 0.28333333134651184},
     {'X': 0.40937501192092896, 'Y': 0.28333333134651184},
     {'X': 0.40937501192092896, 'Y': 0.4833333194255829},
     {'X': 0.171875, 'Y': 0.4833333194255829}]}},
  {'DetectedText': 'Sweets',
   'Type': 'WORD',
   'Id': 2,
   'ParentId': 0,
   'Confidence': 89.78119659423828,
   'Geometry': {'BoundingBox': {'Width': 0.2661473751068115,
     'Height': 0.2224198877811432,
     'Left': 0.14374999701976776,
     'Top': 0.0833333358168602},
    'Polygon': [{'X': 0.14374999701976776, 'Y': 0.0833333358168602},
     {'X': 0.40937501192092896, 'Y': 0.10000000149011612},
     {'X': 0.4000000059604645, 'Y': 0.3222222328186035},
     {'X': 0.13750000298023224, 'Y': 0.30000001192092896}]}},
  {'DetectedText': 'How',
   'Type': 'WORD',
   'Id': 3,
   'ParentId': 1,
   'Confidence': 77.16109466552734,
   'Geometry': {'BoundingBox': {'Width': 0.23749999701976776,
     'Height': 0.20000000298023224,
     'Left': 0.171875,
     'Top': 0.28333333134651184},
    'Polygon': [{'X': 0.171875, 'Y': 0.28333333134651184},
     {'X': 0.40937501192092896, 'Y': 0.28333333134651184},
     {'X': 0.40937501192092896, 'Y': 0.4833333194255829},
     {'X': 0.171875, 'Y': 0.4833333194255829}]}}],
 'TextModelVersion': '3.0',
 'ResponseMetadata': {'RequestId': 'b6fcf07f-c952-420b-bb91-89b86f0da84a',
  'HTTPStatusCode': 200,
  'HTTPHeaders': {'content-type': 'application/x-amz-json-1.1',
   'date': 'Wed, 26 May 2021 10:19:36 GMT',
   'x-amzn-requestid': 'b6fcf07f-c952-420b-bb91-89b86f0da84a',
   'content-length': '1702',
   'connection': 'keep-alive'},
  'RetryAttempts': 0}}
```

이렇게 불러온 값들을 dataframe에 저장 하면 아래 사진의 thumbnail_text column 처럼 저장됩니다.
![결과 저장 예시](https://media.vlpt.us/images/recoder/post/3a2eac44-b7b4-47bb-95bc-8356ab9745f4/image.png)


이 내용을 그대로 CSV 파일로 저장합니다.
```
data_original = pd.read_csv("../../data/english_data_including_thumbnailtext.csv")
```







