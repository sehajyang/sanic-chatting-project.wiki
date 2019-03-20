# Sanic Chat Web Project

## Main
Method : `GET`  
URL : `/`  

## Lobby
### Room List(HTTP)
Method: `GET`  
URL : `/lobby`  

### 방 생성(HTTP)
#### Room_create
Method: `POST`  
URL : `/room/{room_no}`

### 방 주인이 방 삭제(HTTP)
#### Room_del
Method : `DELETE`  
URL : `/room/{room_no}`

### 방 입장(WS)
#### Room_join 
URL : `/room/{room_no}`

* [방에 참가중인 회원 목록 조회(WS)](https://github.com/sehajyang/sanic-toy-project/wiki#%EB%B0%A9-%EC%95%88%EC%9D%98-%EC%9C%A0%EC%A0%80-%EC%A1%B0%ED%9A%8Cws)
* 최근까지 발생했던 누락된 메세지들 조회 (option)

### 방 안의 유저 조회(WS)
### Room_user_list
#### request (client > server)
| key     | value    | description | required|
|:--------|:--------:|:------------| :-------|
| seq   | *random string*| 구분을 위한 random string | True |
| query   | query | 전체 유저 조회 query | True |

### 방에 메세지 전송(WS)
#### Send
URL : `/room/{room_no}`

#### request (client > server)
| key     | value    | description | required|
|:--------|:--------:|:------------| :-------|
| seq   | *random string*| 구분을 위한 random string | True |
| message| string | 메세지 | True |

#### response (server > client)
| key     | value    | description | required|
|:--------|:--------:|:------------| :-------|
| seq   | *random string*| 구분을 위한 random string | True |
| message| string | 메세지 | True |

### 유저에게 메세지 전송(귓속말)(WS)
#### Send
URL : `/user/{room_no}`

#### request (client > server)
| key     | value    | description | required|
|:--------|:--------:|:------------| :-------|
| seq   | *random string*| 구분을 위한 random string | True |
| message| string | 메세지 | True |

#### response (server > client)
| key     | value    | description | required|
|:--------|:--------:|:------------| :-------|
| seq   | *random string*| 구분을 위한 random string | True |
| message| string | 메세지 | True |


### 삭제된 방에 연결되어있던 유저(WS)
#### Send_room_del
#### request (server > client)
| key     | value    | description | required|
|:--------|:--------:|:------------| :-------|
| room_no | room no | 방 번호 | True|
| room_status| DEL | 방 상태 | True | 
| alert | alert_message | 알림 메세지 | True | 
| redirect | url | 방 선택화면 url | True |

* room_status 
    * DEL : 방 삭제 

### 방 오류일 경우(WS)
#### Send_room_error
#### request (server > client)
| key     | value    | description | required|
|:--------|:--------:|:------------| :-------|
| room_no | room no | 방 번호 | True|
| room_status| ERROR | 방 상태 | True | 
| alert | alert_message | 알림 메세지 | True | 
| redirect | url | 방 선택화면 url | True |

* room_status 
    * ERROR : 방 오류 
