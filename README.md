# Wall Sketch

A picture placed on a real wall at real size, in AR, so it can be traced.

Built for an Android phone running Chrome. No app install, no printed markers.

---

## Using it

1. Open the link in **Chrome** on the Android phone.
2. Tap the picture box and choose your sketch.
3. Tap **Start AR**, allow the camera.
4. **Tap the wall once**, where you want the picture.
5. **Take a step to the side and tap the same spot again.**
6. It appears on the wall. Adjust **Size**, **Turn** and **Up / down**.

That is the whole thing. The two taps are what measure how far away the wall is.

---

## Why two taps

One tap only gives a direction, not a distance, so the picture would float in
front of you with no way to tell how far. Two taps from two positions give two
sight lines, and those lines cross at the wall. The crossing point is a real
position in the room.

That is how your eyes work out depth, and it is why this works on a plain
painted wall with no markers and no surface detection.

Tap from roughly symmetric positions, one step either side of the spot, for the
most accurate result.

---

## The sliders

| Control | What it does |
|---|---|
| **Size** | How wide the picture is on the wall, in real metres. |
| **Closer / further** | Nudges it a few cm out of the wall, or into it. |
| **Turn** | Rotates it like straightening a frame. |
| **Up / down** | Slides it vertically. |
| **See-through** | How faint it is. Low values let the wall show through. |
| **White background: clear** | Turns the white background of a sketch into transparency, so you get lines on the wall rather than a white sheet. |
| **Re-place** | Starts over if you want it somewhere else. |

**Closer / further is a fine adjustment, not something you keep changing.** Set
it once, if it is not quite sitting on the wall. The measured position is
already correct; the slider is for minute corrections only.

Settings are remembered between visits.

---

## What to know before the demo

- **Keep the screen awake.** It holds a wake lock, but do not lock the phone manually.
- **Do not reload the page** mid-session. A reload starts a new AR session and the
  placement is lost. Re-placing takes two taps.
- **Needs light.** AR tracking fails in the dark.
- **The picture is pinned to the room, not to you.** Walking around changes your
  view of it, not where it is. That is the point.
- **If it drifts or jumps:** the phone lost tracking. Tap **Re-place** and do the
  two taps again. Takes about ten seconds.
- **Ten minutes is fine.** Tracking drift over a demo is not visible.

---

## How it works

The phone starts a WebXR `immersive-ar` session, which gives ARCore control of
the camera and a fixed coordinate frame for the room. Each tap records a sight
line: where the camera is, and which way it is pointing. The second sight line
is intersected with the first, and the closest point between the two is where
the wall is. That point becomes the picture's home.

The picture is one flat plane in that frame, rotated to face out of the wall.
Because the frame is fixed, it stays where it was put. If the phone offers
anchors, the pose is handed to the device to hold even more firmly, but nothing
depends on that working.

Roughly 700 lines in one file, `index.html`. Three sections: image processing,
depth and placement, and the control panel.

---

## Testing without a phone

Open `index.html?debug` and use `window.__ws` in the console:

```js
const T = __ws.THREE;
const aim = (pos, target) => {                 // stand at pos, look at target
  const c = new T.PerspectiveCamera();
  c.position.set(...pos); c.lookAt(new T.Vector3(...target)); c.updateMatrixWorld(true);
  __ws.setCamera([c.position.x,c.position.y,c.position.z],
                 [c.quaternion.x,c.quaternion.y,c.quaternion.z,c.quaternion.w]);
};

aim([-0.5, 1.5, 0], [0, 1.5, -2]); __ws.handleTap(null);   // first sight line
aim([ 0.5, 1.5, 0], [0, 1.5, -2]); __ws.handleTap(null);   // second, from the side

__ws.wallPoint;    // -> (0, 1.5, -2)
__ws.wallNormal;   // -> (0, 0, 1)
```

This exercises the depth maths, not the AR tracking, which needs a real device.
