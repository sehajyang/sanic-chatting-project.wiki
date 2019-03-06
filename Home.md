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
Room List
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
| seq   | *random string*| 순서보장을 위한 random string | False|
| type   | *style string*| 메세지 타입 | False|
| message| *style string*| 메세지 | False|

    
### 방 나가기



