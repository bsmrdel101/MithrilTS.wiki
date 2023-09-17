You can turn any sprite into a GameObject, which will give it physics and more methods/properties.
Most of the sprite's methods are able to be called on the GameObject, such as rotate.

```js
const playerSprite = Image(url, position, scale);

const player = GameObject(playerSprite);
```
or the shorthand version
```js
const player = GameObject(Image(url, position, scale));
```

# GameObject Properties

