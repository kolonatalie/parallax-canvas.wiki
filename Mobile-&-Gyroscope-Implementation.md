## Mobile Experience: DeviceOrientation API

The project features a dedicated `Gyro.js` module to handle parallax on mobile devices using physical motion.

### iOS Safari Challenges
Modern browsers require a **User Gesture** (like a button click) to request permission for motion sensors. 
- I implemented a `static async requestPermission()` method in the `Gyro` class.
- The experience only initializes once `DeviceOrientationEvent.requestPermission()` returns `'granted'`.

### Orientation Logic
The engine accounts for device rotation:
- **Portrait:** Gamma and Beta mapped to X and Y.
- **Landscape:** Coordinates are flipped to ensure the parallax direction remains intuitive.