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

Triggers will invoke the `onTrigger()` callback when triggered.