You can create different shapes and images in the game world, but they won't interact with the world without being turned into a GameObject. You can call the draw method on a sprite to render it on screen.

# Image
```js
// Create image data
const sprite = Image(url, position, scale);

// Draw the sprite
sprite.draw();
```

***

All empty shape sprites have the following methods and properties:
- `rotate(angle)`
- `outline = true | false`

# Box
```js
// Create box data
const sprite = Box(position, scale, color);

// Draw the sprite
sprite.draw();
```

# Circle
```js
// Create circle data
const sprite = Circle(position, radius, color, startAngle?);

// Draw the sprite
sprite.draw();
```

# Triangle
```js
// Create triangle data
const sprite = Triangle(position, [coord1, coord2, coord3], color);
// Or don't include the array of triangle points to generate a default equilateral triangle.
const sprite = Triangle(position, color);

// Draw the sprite
sprite.draw();
```

# Line
```js
// Create line data
const sprite = Line(startCoord, endCoord, thickness, color);

// Draw the sprite
sprite.draw();
```

# Polygon
```js
// Create polygon data
const sprite = Polygon([{startCoord, endCoord}, {startCoord, endCoord}, {startCoord, endCoord}], thickness, color);

// Draw the sprite
sprite.draw();
```