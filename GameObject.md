You can turn any sprite into a GameObject, which will give it physics and more methods/properties.
Most of the sprite's methods are able to be called on the GameObject, such as draw or rotate.

```js
// Draw the GameObject
render(() => {
  player.draw();
};

const playerSprite = Image(url, position, scale);

const player = GameObject(playerSprite);
```
GameObject initialization shorthand
```js
const player = GameObject(Image(url, position, scale));
```

# GameObject Properties
- `sprite` *Sprite*
- `hasGravity` *boolean*
- `canCollide` *boolean*
- `canTrigger` *boolean* (overrides canCollide)
- `weight` *number*
- `velocity` *Coord*
- `collider` *ColliderBox* | *ColliderCir* | *ColliderPoly*

# GameObject Methods
- `draw()`
- `destroy()`
- `onClick()`
- `onCollision(GameObject)`
- `onTrigger(GameObject)`