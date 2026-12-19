# out-of-axis

A head-tracked 3D illusion in the browser. The phone's front camera follows your eyes, and the scene is redrawn from your exact viewpoint (off-axis projection), so a basketball seems to float out of the screen in front of a deep box.

**Live:** https://arnondanon.github.io/out-of-axis/

## Use it
- Open the link on your phone and tap **Start with camera**.
- Hold the phone at arm's length and close one eye: the illusion works for one eye at a time.
- Tap the screen to send the ball into the box or back out.
- **Flip** if the ball moves the wrong way, **Strength** to tune the depth.
- No camera? **Drag instead** lets you move the viewpoint with a finger.

## How it works
- Face tracking: MediaPipe Face Detector (eye keypoints). The gap between your eyes gives the distance to the screen.
- Rendering: three.js. The camera sits at your eye and its projection is an asymmetric frustum through the physical screen rectangle, so the screen behaves like a window.

Everything is in `index.html`; there is no build step. GitHub Pages serves it over https, which the camera needs.
