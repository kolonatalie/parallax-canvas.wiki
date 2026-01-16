To ensure a smooth "cinematic" feel, I use **GSAP (GreenSock)** for all motion interpolations.

### GSAP Integration
- **Intro Animation:** When the "Start Experience" button is clicked, you trigger a "Zoom-in" effect by animating the `scale` and `opacity` of each layer.
- **Inertia:** When the mouse stops moving, GSAP handles the easing back to the initial position using the `back.out` easing function.

### Monitoring Performance
The **Stats.js** is used to monitor the rendering pipeline.
```
//in the engine.js

import Stats from 'https://cdnjs.cloudflare.com/ajax/libs/stats.js/17/Stats.js';
```

- Goal is to maintain a stable **60 FPS**.
- **Observation:** If FPS drops, check the resolution of the source images. Large 4K PNGs can increase the memory footprint of the Canvas.