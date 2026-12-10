# Gilgit-Baltistan Physics Playground

A 3D physics playground set in a Gilgit-Baltistan mountain village. It runs in a mobile browser, on a desktop and on a Meta Quest (VR and AR).

Built with three.js 0.160, cannon-es and nipplejs. There are no build tools, and everything lives in `index.html`.

## Files

| File | Purpose |
|------|---------|
| `index.html` | The complete playground |
| `model.glb` | **Your own model** (add it yourself; Draco-compressed is fine) |
| `.nojekyll` | Tells GitHub Pages to serve files as-is |
| `README.md` | This file |

If `model.glb` is missing, the page still works and shows a placeholder crystal on the pedestal.

## Publish on GitHub Pages

1. Create a new **public** repository on GitHub (for example `gb-playground`).
2. Upload `index.html`, `.nojekyll`, `README.md` and your `model.glb` to the root of the repository.
   - Tip: `.nojekyll` is a hidden file. If the web uploader skips it, use **Add file → Create new file**, name it `.nojekyll` and leave it empty.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose **main** and **/ (root)**, then click **Save**.
5. Wait 1–2 minutes. Your site will be live at:
   `https://<your-username>.github.io/<repository-name>/`

HTTPS is required for WebXR, and GitHub Pages provides it automatically.

## Controls

**Phone**
- Joystick (bottom-left): walk
- Drag on the right side: rotate the camera
- Jump / Throw buttons
- Landslide button: drops boulders down the slope

**Computer**
- WASD or arrow keys: walk
- Mouse drag: look; mouse wheel: zoom
- Space: jump, F: throw, R: landslide

**VR (Meta Quest)**
- Left thumbstick: walk in the direction you are looking
- Right thumbstick: 30° snap turn
- Trigger: throw a ball from the controller
- A button: jump

**AR**
- The sky, fog, ground and scenery are hidden; physics objects stand on your real floor.
- Quest: pull the trigger to throw.
- Android phone: tap the screen to throw.

Exiting VR or AR returns to normal phone mode.

## Settings

The constants at the top of the script in `index.html` can be changed:

| Constant | Default | Meaning |
|----------|---------|---------|
| `MODEL_URL` | `model.glb` | Path to your model |
| `MODEL_HEIGHT` | `1.2` | Model height in metres |
| `MAX_BALLS` | `15` | Thrown balls kept at once |
| `PHONE_SPEED` | `5.0` | Walking speed on phone/desktop (m/s) |
| `VR_SPEED` | `1.8` | Walking speed in VR (m/s) |

## Testing locally

Opening the file directly (`file://`) will not load the model, and the VR/AR buttons will not appear. Run a local server instead:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`. WebXR on a headset still needs HTTPS, so use GitHub Pages for VR/AR testing.
