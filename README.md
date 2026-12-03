# TSL Interactive 3D Visualization

An interactive 3D visualization built with the Three.js WebGPU renderer and [TSL](https://github.com/mrdoob/three.js/wiki/Three.js-Shading-Language#learning-tsl) (Three.js Shading Language). The model deforms in response to the cursor, over a background of shader-based halftone and glitch effects with real-time parameter controls.

Originally prototyped as a client concept.

**Live demo:** https://tsl-fbo.pages.dev/

![Demo](./demo.gif)

## Tech

- Three.js (WebGPU renderer) and TSL
- Render targets (FBO) for post-processing
- Vite + TypeScript
