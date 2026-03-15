# svg-threejs
This project converts 2D SVG objects into 3D objects using Three.js. It's a JavaScript library that uses the power of Three.js to bring your 2D designs to life in 3D.

## What it does
The library takes an SVG file or string as input, parses it, and generates a 3D representation of the object. It supports basic shapes, paths, and text, and can be extended to support more complex objects.

## Installation and Running
To use svg-threejs, clone this repo and install the dependencies using npm:
```bash
npm install
```
Then, you can run the example using:
```bash
npm run example
```
This will launch a basic demo that shows a 2D SVG shape being converted to 3D.

## Example Use Case
Here's a quick example of how to use the library:
```javascript
import { convertSvgTo3d } from './svg-threejs';

const svgString = '<svg>...</svg>';
const threeJsScene = convertSvgTo3d(svgString);
```
This will generate a Three.js scene that contains the 3D representation of the input SVG.

## Contributing
Contributions are welcome! If you have any ideas or issues, feel free to open a pull request or issue.