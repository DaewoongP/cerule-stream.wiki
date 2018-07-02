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
 

- ":deviceId/obj/class"
 bounding box의 name값. (ex. dog,cat,person)

- ":deviceId/obj/prior"
 bounding box의 우선순위값. (ex. 1, 2)