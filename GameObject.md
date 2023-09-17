You can turn any sprite into a GameObject, which will give it physics and more methods/properties.
Most of the sprite's methods are able to be called on the GameObject, such as the draw method.

```js
const player = Image(url, position, scale);

GameObject(player).draw();
```