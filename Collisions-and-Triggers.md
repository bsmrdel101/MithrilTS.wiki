# Colliders

Can be attached to a GameObject to detect a collision with another collider.
By default GameObjects have a collider on them and `canCollide` is set to true. The collider dimensions are automatically set, but can be changed. Colliders will invoke the `onCollision()` callback when colliding.

```js
const player = GameObject(Box(position, scale, color));

// You can edit the collider property on a GameObject
player.collider.scale = { x: 4, y: 4 };
```

There's multiple types of colliders:
- *ColliderBox*
- *ColliderCir*
- *ColliderPoly*

# Triggers

Triggers still use the `collider` property on a GameObject, and can be edited the same way. You can turn a collider into a trigger by setting the `canTrigger` property to true, which will override the collider. They will invoke the `onTrigger()` callback when triggered. Triggers will not stop the player from colliding and instead just run the callback function.

```js
const player = GameObject(Box(position, scale, color));

// Can be edited the same way
player.collider.scale = { x: 4, y: 4 };
```
