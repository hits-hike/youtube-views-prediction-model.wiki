API를 사용하기 위해서 우선적으로 구글에 API키를 요청해 받아야합니다.

먼저, 사용할 구글 계정으로 로그인합니다. 

그 다음, 구글 클라우드 플랫폼 > API 및 서비스에 들어갑니다. (https://console.cloud.google.com/apis)

프로젝트가 없다면 프로젝트 만들기를 눌러 프로젝트를 생성해주세요.

프로젝트 이름은 아무거나 하셔도 상관 없습니다. 저는 그냥 My Project로 했습니다. 프로젝트를 만들고 나면 아래와 같은 화면이 뜹니다.

위의 검색창을 활용해 youtube api를 검색합니다. 여기서 YouTube Data API를 선택해줍니다.

사용 버튼을 클릭해줍니다.

사용자 인증 정보 만들기를 선택해주세요. 혹시 이미 사용자 인증 정보가 있는 경우인데 API key를 새로 발급 받고 싶으면 왼쪽 사이드바의 사용자 인증 정보(Credentials)를 클릭해주세요.

API key를 발급 받을 수 있습니다. 키를 복사해서 사용하시면 됩니다.

유튜브 API 사용법은 [공식 문서](https://developers.google.com/youtube/v3/getting-started?hl=ko)를 확인하시면 됩니다.

[API 공식문서 바로가기](https://developers.google.com/youtube/v3/docs/?apix=true) 

딥러닝 모델 학습에 사용하기 위해 목표 데이터(영상) 개수를 10만개 이상으로 잡았습니다. 

처음 생각은 search.list API를 활용해 어떤 검색어를 입력했을 때 나오는 결과를 몇십만개를 저장하자는 것이었습니다. 그렇게 하니 최대 몇백개의 데이터 밖에 수집할 수 없었습니다. 그래서 아래와 같이 방식을 바꿨습니다.

1.  검색어를 넣어 검색된 결과 영상들의 채널 목록을 가져온다
2.  채널 목록에 있는 채널들의 플레이리스트 아이디를 가져온다
3.  플레이리스트 목록에 있는모든 영상 목록을 가져온다
4.  영상 목록의 조회수를 찾아 추가한다

위 방식으로 하니 십만개 넘는 데이터를 수집할 수 있었습니다.

아래 링크에 가시면 본 설명의 코드를 확인하실 수 있습니다.

[https://github.com/hits-hike/youtube-views-prediction-model/blob/main/data/collect\_data\_using\_youtube\_api.ipynb](https://github.com/hits-hike/youtube-views-prediction-model/blob/main/data/collect_data_using_youtube_api.ipynb)

먼저 유튜브 API를 이용하기 위해 아래와 같이 초기 설정 코드를 입력해줍니다.

```
import pandas as pd
from googleapiclient.discovery import build
import config

youtube = build('youtube', 'v3', developerKey = config.API_KEY)
```

깃허브에 코드를 업로드할 때 API key 노출을 주의해야합니다. 저는 같은 폴더에 config 파일을 만들고 해당 파일에 API key를 저장해두었습니다. 이후 .gitignore에 config파일을 넣어주었습니다. 로컬에서만 작업하신다면 developerKey = '위에서 발급 받은 키'로 해두셔도 무방합니다.

저처럼 따로 작성하실 분은 이렇게 해주세요.
```
# ./config.py
API_KEY = '위에서 발급 받은 키를 여기 붙여넣으시면 됩니다'
```

## 1. 검색어를 넣어 검색된 결과 영상들의 채널 목록을 가져온다 (channelId)
```
channel_list = []
In [ ]:
def get_youtube_channel_search_list(keyword):
    page_token = ''
    
    while (True):
        search_response = youtube.search().list(
            q = keyword,
            part = 'snippet',
            maxResults = 50,
            pageToken = page_token, 
        ).execute()
        
        for item in search_response['items']:
            if (item['id']['kind']=='youtube#video'):
                channel_list.append(item['snippet']['channelId'])
            elif (item['id']['kind']=='youtube#channel'):
                channel_list.append(item['id']['channelId'])
                
        if ('nextPageToken' in search_response):
            page_token = search_response['nextPageToken']
        else:
            break


get_youtube_channel_search_list('브이로그')
channel_list = pd.DataFrame(channel_list, columns = ['channel_id'])
print('data num: ' + str(len(channel_list)))
channel_list.head(10)


channel_list = channel_list.drop_duplicates()
print('unique data num: ' + str(len(channel_list)))
channel_list = channel_list.reset_index().drop('index', 1)
```

search.list API를 사용해서 검색어를 '브이로그'로 설정했을 때 나오는 결과의 채널 아이디를 저장했습니다. 

get_youtube_channel_search_list(keyword)는 인자로 검색어를 받아 해당 검색어로 검색된 결과의 채널 아이디를 channel_list에 추가하는 함수입니다. 

검색 결과의 유형이 영상일 때는 해당 영상을 올린 채널 아이디를, 채널일 때는 그 채널 아이디를 추가해주었습니다.

몇개의 채널 아이디를 수집했는지 궁금해서 print('data num: ' + str(len(channel_list)))를 통해 확인했습니다.

중복된 채널을 수집했을 수 있으니 중복된 채널 아이디는 하나만 저장하도록 channel_list = channel_list.drop_duplicates() 해주었습니다.


## 2. 채널 목록에 있는 채널들의 플레이리스트 아이디를 가져온다
```
playlist_ids_of_channel = []

for channel_id in channel_list['channel_id']:
    content = youtube.channels().list(id = channel_id, 
                                      part = 'contentDetails').execute()
    playlist_id = content['items'][0]['contentDetails']['relatedPlaylists']['uploads']
    playlist_ids_of_channel.append(playlist_id)
    
print('data num: ' + str(len(playlist_ids_of_channel))) # should be same as len(channel_list)

channel_list['playlist_id'] = playlist_ids_of_channel
channel_list
```

## 3. 플레이리스트 목록에 있는모든 영상 목록을 가져온다
```
df = pd.DataFrame(
        columns = ['title', 'video_id', 'channel_name', 'channel_id', 'publish_time'])

def get_youtube_video_data(playlist_id):
    page_token = ''
    
    while (True):
        response = youtube.playlistItems().list(
            playlistId = playlist_id,
            part = 'snippet',
            maxResults = 50,
            pageToken = page_token
        ).execute()
        
        for item in response['items']:
            title = item['snippet']['title']
            video_id = item['snippet']['resourceId']['videoId']
            channel_name = item['snippet']['channelTitle']
            channel_id = item['snippet']['channelId']
            publish_time = item['snippet']['publishedAt']
            global df
            df = df.append(
                {'title': title, 'video_id': video_id, 'channel_name': channel_name, 
                 'channel_id': channel_id, 'publish_time': publish_time},
                ignore_index=True)

        if ('nextPageToken' in response):
            page_token = response['nextPageToken']
        else:
            break

for playlist_id in channel_list['playlist_id']:
    get_youtube_video_data(playlist_id)

print('data num: ' + str(len(df)))
df.head(10)
```

위에서 수집한 채널 아이디로 해당 채널에서 업로드한 모든 영상 정보를 가져오고자 했습니다. 위와 같이 두 단계로 나눠 진행했습니다. 두 단계로 나눠 진행한 이유는 search.list api가 잘 동작하지 않았기 때문입니다. 그래서 channels.list api를 활용해 수집된 채널들의 모든 플레이리스트 아이디를 받아왔습니다.

3번에서 플레이리스트 목록의 모든 영상 정보를 가져왔습니다.

search.list API 응답 리소스 구조는 아래와 같습니다.

```
{
  "kind": "youtube#searchResult",
  "etag": etag,
  "id": {
    "kind": string,
    "videoId": string,
    "channelId": string,
    "playlistId": string
  },
  "snippet": {
    "publishedAt": datetime,
    "channelId": string,
    "title": string,
    "description": string,
    "thumbnails": {
      (key): {
        "url": string,
        "width": unsigned integer,
        "height": unsigned integer
      }
    },
    "channelTitle": string
  }
}
```
저희는 모델에 활용할 정보로 제목, 업로드 시각을 활용할 것이라 해당 정보를 저장했습니다. 추후에도 해당 영상을 구분해주기 위해 영상 아이디, 채널명, 채널 아이디를 추가로 저장해주었습니다.

(위 데이터 수집 코드를 작성할 시기엔 우선적으로 제목에 대한 조회수 예측만 하고자 했기 때문에 썸네일을 따로 저장해주지 않았습니다. 이후에 썸네일만 따로 수집하는 모듈을 만들었습니다.)



위 search.list API로는 조회수가 같이 응답으로 오지 않기 때문에 영상마다 조회수를 찾아 추가하기 위해 videos.list API를 사용했습니다.

## 4. 영상 목록의 조회수를 찾아 추가한다
```
df['views'] = -1

for index in range(0, len(df)):
    response = youtube.videos().list(
        part = 'statistics', id = df.loc[index, 'video_id']).execute()
    if len(response['items']) > 0:
        df.loc[index, 'views'] = response['items'][0]['statistics'].get('viewCount')

print('data num: ' + str(len(df)))
df.head(10)

df = df.dropna(axis=0)
indexNames = df[ (df['views'] == -1) | (df['views'] is None) ].index
df.drop(indexNames , inplace=True)
print('data num: ' + str(len(df)))

df.to_csv('vlog_data.csv', index = False)
```

조회수(views)를 함께 저장했습니다. 

dropna를 통해 결측값을 제거했고, 조회수가 제대로 수집되지 않은 영상들을 제거해주었습니다.

이후 to_csv 함수를 통해 수집한 데이터를 csv형태로 저장했습니다.