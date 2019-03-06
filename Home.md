# Sanic Chat Web Project

* Main
* Room
    * 방 입장
    * 메세지 전송
        * 전체 유저에게 메세지 전송
        * 특정 유저에게 메세지 전송
    * 방 나가기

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
Query String Parameter : `id`  

### 메세지 전송
#### Request
##### Context
| key     | value    | description | required|
|:--------|:--------:|:------------| :-------|
| sender_id | sender id | 보낸 유저 id  | True|
| receiver_id | receiver id |  받는 유저 id | True|
| room_no | room no | 방 번호 | True|
| seq   | *random string*| 순서보장을 위한 random string | True |
| method   | *style string*| method | True |
| message| *style string*| 메세지 | True |

* type
    * ALL : 전체 메세지 전송
    * CS : Client > Server 메세지 전송
    * SC : Server > Client 메세지 전송
    * WIS : 귓속말 전송
    * REQ : 연결 요청
    * CLO : 연결 종료

### 방 나가기
Method : `GET`  
URL : `/leave`  
Query String : `id`  

#### Request
##### Context
| key     | value    | description | required|
|:--------|:--------:|:------------| :-------|
| sender_id | sender id | 보낸 유저 id  | True|
| receiver_id | receiver id |  받는 유저 id | False|
| room_no | room no | 방 번호 | True|
| seq   | *random string*| 순서보장을 위한 random string | False |
| method   | *style string*| method | True |
| message| *style string*| 메세지 | False |


