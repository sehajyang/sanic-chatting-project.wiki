# Sanic Chat Web Project

* Main
* Room
    * 방 입장
    * 방 생성
    * 메세지 전송
        * 전체 유저에게 메세지 전송
        * 특정 유저에게 메세지 전송
    * 방 나가기
    * 방 삭제
    * 방 상태 정보

## Main
Method : `GET`  
URL : `/`  

## Room
#### Room List  
Method: `GET`  
URL : `/room`  

### 방 입장
Method: `GET`  
URL : `/room/{room_no}`  
Query String Params : `id`  

#### request
| key     | value    | description | required|
|:--------|:--------:|:------------| :-------|
| sender_id | sender id | 보낸 유저 id  | True|
| room_no | room no | 방 번호 | True|
| method   | *style string*| method | True |

### 방 생성
Method: `POST`  
URL : `/room/{room_no}`

#### Request
| key     | value    | description | required|
|:--------|:--------:|:------------| :-------|
| sender_id | sender id | 보낸 유저 id  | True |
| room_no | room no | 방 번호 | True |
| method   | *style string*| method | True |

### 메세지 전송
#### request
| key     | value    | description | required|
|:--------|:--------:|:------------| :-------|
| sender_id | sender id | 보낸 유저 id  | True|
| receiver_id | receiver id |  받는 유저 id | True|
| room_no | room no | 방 번호 | True|
| seq   | *random string*| 순서보장을 위한 random string | True |
| method   | *style string*| method | True |
| message| *style string*| 메세지 | True |

* method
    * ALL : 전체 메세지 전송
    * CS : Client > Server 메세지 전송
    * SC : Server > Client 메세지 전송
    * WIS : 귓속말 전송
    * REQ : 방 연결 요청
    * CLO : 방 연결 종료

#### response
| key     | value    | description | required|
|:--------|:--------:|:------------| :-------|
| sender_id | sender id | 보낸 유저 id  | True|
| receiver_id | receiver id |  받는 유저 id | True|
| room_no | room no | 방 번호 | True|
| room_status| *style string*| 방 상태 | True | 
| seq   | *random string*| 순서보장을 위한 random string | True |
| method   | *style string*| method | True |
| message| *style string*| 메세지 | True |

* room_status 
    * CREATE : 방 생성
    * ALIVE : 200
    * REMOVE : 방 삭제
    * ERROR : 방 에러

### 방 나가기
Method : `GET`  
URL : `/leave`  
Query String Params : `id`  

#### Request
| key     | value    | description | required|
|:--------|:--------:|:------------| :-------|
| sender_id | sender id | 보낸 유저 id  | True |
| room_no | room no | 방 번호 | True |
| method   | *style string*| method | True |

### 방 삭제
Method : `DELETE`  
URL : `/room/{room_no}`  
Query String Params : `id`  

#### request
| key     | value    | description | required|
|:--------|:--------:|:------------| :-------|
| sender_id | sender id | 보낸 유저 id  | True|
| room_no | room no | 방 번호 | True|
| room_status| *style string*| 방 상태 | True | 

### 상태 정보
Method : `GET`
URL : ``
Query String Params:

#### request
| key     | value    | description | required|
|:--------|:--------:|:------------| :-------|
| sender_id | sender id | 보낸 유저 id  | True|
| room_no | room no | 방 번호 | True|
| room_status| *style string*| 방 상태 | True | 
