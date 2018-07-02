# API

MQtt 메시지 폼
| msg.topic | msg.qos | msg.payload |

## Pan/Tilt Module

- ":deviceId/ptz/reset"
 Center Point로 이동.

- ":deviceId/ptz/x"
 현재pixel값 + 움직일 pixel값 (=10) X값 변화

- ":deviceId/ptz/y"
 현재pixel값 + 움직일 pixel값 (=10) Y값 변화

- ":deviceId/ptz/delta"
 
- ":deviceId/ptz/bboxes"
 바운딩 박스 정보
 payload: json{
  *{x,y,w,h, class}
 }

- ":deviceId/obj/class"
 bounding box의 name값. (ex. dog,cat,person)
 payload : (string)

- ":deviceId/obj/prior"
 동일 클래스의 물체가 여러가지일 경우 우선순위를 결정
 bounding box의 우선순위값. (ex. 0 or 1)
 payload : (int)
 0 이면 큰 것
 1 이면 작은 것