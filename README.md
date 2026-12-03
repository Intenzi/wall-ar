# Wall Sketch

A picture placed on a real wall at real size, in AR, so it can be traced.

Built for an Android phone running Chrome. No app install, no printed markers.

---

## Using it

1. Open the link in **Chrome** on the Android phone.
2. Tap the picture box and choose your sketch.
3. Tap **Start AR**, allow the camera.
4. Aim the phone at the wall and **tap once** to place the picture.
5. Adjust with the sliders until the picture lines up with the wall.

That is the whole thing.

---

## The sliders

| Control | What it does |
|---|---|
| **Size** | How wide the picture is. `1.50 m` means 1.5 metres across on the wall. |
| **Distance** | How far in front of you it lands when placed. |
| **Turn** | Rotates the picture left or right, like straightening a frame. |
| **Up / down** | Slides it vertically. |
| **See-through** | How faint the picture is. Low values let the wall show through. |
| **White → clear** | Makes the white background of a sketch disappear, so you get lines on the wall rather than a white sheet. |
| **Place here** | Drops the picture again from wherever you are standing. |

Settings are remembered between visits, so calibration is a nudge rather than a setup.

---

## Calibrating against a wall

The picture is placed *relative to you*, not stuck onto a detected surface, so
its distance is a guess at first. The reliable way to find the right depth:

1. Set **Size** to the real width you intend to paint, for example `1.50 m`.
   That is the one number you actually know.
2. Place the picture roughly where you want it.
3. Stand at the distance you will work from, and **move the phone slowly side
   to side**. This is the part that works.
   - If the picture **slides against the wall** as you move, it is too close or
     too far. Move **Distance** and try again.
   - When the picture **stays locked to the same spot on the wall**, the depth
     is right.
4. Fine-tune with **Turn** and **Up / down**.

The side-to-side test is the honest answer to "is it on the wall or floating in
front". A flat overlay on a phone screen gives no stereo depth, so parallax is
the only real cue, and it is a very good one.

If the phone happens to detect a real surface when you tap, the picture snaps
straight onto it and the Distance slider updates to the measured value.

---

## What to know before the demo

- **Keep the screen awake.** It holds a wake lock, but do not lock the phone manually.
- **Do not reload the page** mid-session. A reload starts a new AR session and the
  placement is lost. Settings survive, so re-placing takes seconds.
- **Needs light.** AR tracking fails in the dark.
- **Ten minutes is fine.** Drift over that span is not visible. It would show up
  over a multi-hour painting session, not a demo.
- **The phone's world-tracking must stay alive.** If it fully loses tracking
  (camera covered, very dark), the picture can jump.

---

## How it works, in one paragraph

The phone starts a WebXR `immersive-ar` session, which gives ARCore control of the
camera and a fixed coordinate frame for the room. The sketch is drawn as a single
flat plane in that frame, placed two metres ahead along the view ray and rotated to
face the viewer. Because the frame is fixed, the plane stays where it was put while
the camera moves. A hit test is used only to light up the reticle when a real
surface is under the crosshair; placement itself does not depend on it, so a
featureless wall is not a problem.

Roughly 500 lines in one file, `index.html`. Three sections: image processing,
scene and placement, and the control panel.

---

## Testing without a phone

Open `index.html?debug` and use `window.__ws` in the console:

```js
__ws.setCamera([0,1.5,0],[0,0,0,1]);   // pretend to stand 1.5 m up, facing -Z
__ws.settings.dist = 200;               // 2 m ahead
__ws.placeFromCamera();
__ws.plane().position;                  // -> (0, 1.5, -2)
```

This exercises the placement maths, not the AR tracking, which needs a real device.
