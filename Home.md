# Sanic Chat Web Project

## Main
Method : `GET`  
URL : `/`  

## Lobby
### Room List(HTTP)
Method: `GET`  
URL : `/lobby`  

### Create Room(HTTP)
#### room_create
Method: `POST`  
URL : `/room/{room_no}`

### Delete Room(HTTP)
#### room_del
Method : `DELETE`  
URL : `/room/{room_no}`

### Enter Room(WS)
#### room_join 
URL : `/room/{room_no}`

* [Get user participating in server (WS)](https://github.com/sehajyang/sanic-toy-project/wiki#%EB%B0%A9-%EC%95%88%EC%9D%98-%EC%9C%A0%EC%A0%80-%EC%A1%B0%ED%9A%8Cws)

### Get user participating in room(WS)
### room_user_list
#### request (client > server)
| key     | value    | description | required|
|:--------|:--------:|:------------| :-------|
| seq   | *random string*| random string for message classification | True |
| query   | query | get all users query | True |

### Sending message to room(WS)
#### send
URL : `/room/{room_no}`

#### request (client > server)
| key     | value    | description | required|
|:--------|:--------:|:------------| :-------|
| seq   | *random string*| random string for message classification | True |
| message| string | message | True |

#### response (server > client)
| key     | value    | description | required|
|:--------|:--------:|:------------| :-------|
| seq   | *random string*| random string for message classification | True |
| message| string | message| True |

### Sending message to user(whisper)(WS)
#### send
URL : `/user/{room_no}`

#### request (client > server)
| key     | value    | description | required|
|:--------|:--------:|:------------| :-------|
| seq   | *random string*| random string for message classification | True |
| message| string | message | True |

#### response (server > client)
| key     | value    | description | required|
|:--------|:--------:|:------------| :-------|
| seq   | *random string*| random string for message classification | True |
| message| string | message | True |


### User participating when room was deleted(WS)
#### send_room_del
#### request (server > client)
| key     | value    | description | required|
|:--------|:--------:|:------------| :-------|
| room_no | room no | room no | True|
| room_status| DEL | room status | True | 
| alert | alert_message | message | True | 
| redirect | url | lobby url | True |

* room_status 
    * DEL : delete room 

### When an error occurs in the room(WS)
#### send_room_error
#### request (server > client)
| key     | value    | description | required|
|:--------|:--------:|:------------| :-------|
| room_no | room no | room no | True|
| room_status| ERROR | room status | True | 
| alert | alert_message | message | True | 
| redirect | url | lobby url | True |

* room_status 
    * ERROR : room occured error 
