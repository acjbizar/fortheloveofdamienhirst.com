# [For The Love of Damien Hirst](https://fortheloveofdamienhirst.com/)

Animated Internet artwork from 2013.

![Screenshot.](https://netplasticism.com/images/screenshot-1024x768-315.jpg)

## Implementation

The production artwork uses the original bundled Three.js r58 renderer. The original 559 × 496 spot texture, 5 × 5 initial arrangement, rounded RGB selection, geometry, material order, lighting, background and ballerina texture are retained. The rotation rates are 0.5 and 1 radian per second around the x and y axes respectively. Spot updates retain the original 20% chance per nominal 60 Hz step rather than depending on display refresh rate. Click/tap or press Enter/Space to pause and resume. Hidden tabs suspend animation, reduced-motion visitors begin with a still frame, and the renderer and camera are resized together. WebGL/context loss and missing textures produce an error message instead of a runaway loop. The original test files and unused experimental assets are retained.
