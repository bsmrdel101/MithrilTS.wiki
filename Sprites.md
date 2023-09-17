You can create different shapes and images in the game world, but they won't interact with the world without being turned into a GameObject. You can call the draw method on a sprite inside the render function, to render it on screen.

# Image
```js
// Draw the sprite
render(() => {
  sprite.draw();
};

// Create image data
// The url can be a image address or a path to an image in the public directory
const sprite = Image(url, position, scale);
```

***

All empty shape sprites have the following methods and properties:
- `rotate(angle)`
- `scale(number)`
- `filled` *boolean*
- `border` *Border*

# Box
```js
// Draw the sprite
render(() => {
  sprite.draw();
};

// Create box data
const sprite = Box(position, scale, color);
```

# Circle
```js
// Draw the sprite
render(() => {
  sprite.draw();
};

// Create circle data
const sprite = Circle(position, radius, color, startAngle?);
```

# Triangle
```js
// Draw the sprite
render(() => {
  sprite.draw();
};

// Create triangle data
const sprite = Triangle(position, [coord1, coord2, coord3], color);
// Or don't include the array of triangle points to generate a default equilateral triangle.
const sprite = Triangle(position, color);
```

# Line
```js
// Draw the sprite
render(() => {
  sprite.draw();
};

// Create line data
const sprite = Line(startCoord, endCoord, thickness, color);
```

# Polygon
```js
// Draw the sprite
render(() => {
  sprite.draw();
};

// Create polygon data
const sprite = Polygon([{startCoord, endCoord}, {startCoord, endCoord}, {startCoord, endCoord}], thickness, color);
```