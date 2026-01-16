## Layer System Overview

Parallax effect is achieved by manipulating multiple 2D layers relative to the user's input. Each layer is an instance of the `Layer` class.

### How Depth Works
The perception of depth is controlled by the `z_index` property in `src/config/layersData.js`:
- **Positive z-index (e.g., 2.0 to 5.0):** Layers appear closer to the viewer and move faster.
- **Zero z-index (0):** The focal point. This layer stays static relative to the center.
- **Negative z-index (e.g., -1.0 to -3.0):** Background layers that move slower and in the opposite direction, creating a sense of vast distance.

### How to define a Layer
Each object in `layersData.js` supports the following properties:

| Property | Required | Description |
| :--- | :--- | :--- |
| `src` | Yes | Path to the image file. |
| `z_index` | Yes | Depth factor (negative for back, positive for front). |
| `opacity` | No | Layer transparency (0 to 1). Defaults to `1`. |
| `blend` | No | Canvas blend mode (e.g., 'screen', 'multiply'). Defaults to `'normal'`. |

**Example of a specialized layer:**
```javascript
{ 
  src: './src/assets/image.png', 
  z_index: -1.5, 
  opacity: 0.5, 
  blend: 'screen' 
}
