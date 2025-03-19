# Colliders

## BoxCol

### Properties
| Name | Type |
| -------- | ------- |
| pos | [Vec](https://github.com/bsmrdel101/MithrilTS/wiki/Types#vec) |
| rot | [Vec](https://github.com/bsmrdel101/MithrilTS/wiki/Types#vec) |
| scale | [Vec](https://github.com/bsmrdel101/MithrilTS/wiki/Types#vec) |
| isActive | boolean |
| isTrigger | boolean |
| parent | [GameObject](https://github.com/bsmrdel101/MithrilTS/wiki/GameObject) |
| setActive() | (value: boolean) => void |
| onCollisionEnter() | (col: [CollisionEvent](https://github.com/bsmrdel101/MithrilTS/wiki/Types#collisionevent)) => void |
| onCollisionExit() | (col: [CollisionEvent](https://github.com/bsmrdel101/MithrilTS/wiki/Types#collisionevent)) => void |


## CircleCol

### Properties
| Name | Type |
| -------- | ------- |
| pos | [Vec](https://github.com/bsmrdel101/MithrilTS/wiki/Types#vec) |
| radius | number |
| isActive | boolean |
| isTrigger | boolean |
| parent | [GameObject](https://github.com/bsmrdel101/MithrilTS/wiki/GameObject) |
| setActive() | (value: boolean) => void |
| onCollisionEnter() | (col: [CollisionEvent](https://github.com/bsmrdel101/MithrilTS/wiki/Types#collisionevent)) => void |
| onCollisionExit() | (col: [CollisionEvent](https://github.com/bsmrdel101/MithrilTS/wiki/Types#collisionevent)) => void |


## PolyCol

### Properties
| Name | Type |
| -------- | ------- |
...