[README.md](https://github.com/user-attachments/files/27425973/README.md)
# 🟠 BlenderDroid

> A Blender-inspired 3D editor for Android — built with React, Three.js, and Capacitor — with full **Samsung DeX** support.

![Platform](https://img.shields.io/badge/Platform-Android-3ddc84?logo=android)
![DeX](https://img.shields.io/badge/Samsung-DeX%20Ready-1428a0?logo=samsung)
![Three.js](https://img.shields.io/badge/Three.js-r128-black?logo=threedotjs)
![React](https://img.shields.io/badge/React-18-61dafb?logo=react)
![License](https://img.shields.io/badge/License-MIT-yellow)

---

## 📸 Preview

| Viewport | Properties | Extensions |
|----------|------------|------------|
| Real-time 3D WebGL scene | Transform, material controls | Blender extension library |

---

## ✨ Features

### 🎮 3D Viewport
- Real-time WebGL rendering via **Three.js r128**
- Orbit, Pan, and Zoom camera controls
- Click-to-select with orange outline highlight
- **Wireframe / Solid / Material** shading modes
- Directional shadows with PCFSoft shadow maps
- Live **FPS counter**

### 🧰 Toolbar
| Tool | Shortcut | Description |
|------|----------|-------------|
| Select | `Esc` | Click-to-select objects |
| Move | `G` | Translate selected object |
| Rotate | `R` | Rotate selected object |
| Scale | `S` | Scale selected object |
| Delete | `Del` / `X` | Remove selected object |

### 🔷 Mesh Primitives
Cube · Sphere · Cylinder · Torus · Cone · Plane · Icosphere · Torus Knot

### 📋 Right Panel Tabs

**⊞ Outliner**
- Full scene object list
- Per-object visibility toggle (👁)
- Vertex and face count per object

**⚙ Properties**
- Location / Rotation / Scale inputs (live-linked to viewport)
- Base color picker
- Roughness and Metalness sliders
- Mesh statistics panel

**⬡ Extensions (Blender Library)**
| Extension | Category | Version |
|-----------|----------|---------|
| LoopTools | Mesh | 4.0.1 |
| Node Wrangler | Node | 3.46 |
| Extra Mesh Objects | Add Mesh | 3.11.1 |
| Bool Tool | Object | 0.3.8 |
| glTF 2.0 I/O | Import-Export | 4.1 |
| Sun Position | Lighting | 3.1 |
| 3D Viewport Pie Menus | Interface | 1.2.7 |
| Rigify | Rigging | 0.6.9 |
| MeasureIt | 3D View | 0.20 |
| Cell Fracture | Object | 0.2 |

### 📱 Samsung DeX Support
- Freeform window resizing
- Mouse input (orbit, pan, zoom)
- ResizeObserver for dynamic canvas resizing
- DeX status indicator in header bar
- AndroidManifest patched automatically on build

---

## 📁 Project Structure

```
blenderdroid/
├── src/
│   ├── App.jsx               # Main BlenderDroid component (Three.js scene)
│   └── main.jsx              # React entry point
├── index.html                # Root HTML with DeX meta tags
├── vite.config.js            # Vite build config with Three.js code splitting
├── capacitor.config.json     # Capacitor + Android settings
├── package.json              # Dependencies
└── .github/
    └── workflows/
        └── build-apk.yml     # GitHub Actions → auto-build APK
```

---

## 🚀 Getting Started

### Option A — Run in browser (fastest)

```bash
git clone https://github.com/YOUR_USERNAME/blenderdroid.git
cd blenderdroid
npm install
npm run dev
```

Open `http://localhost:5173` in your browser.

---

### Option B — Build APK from your phone (no PC needed)

This uses **GitHub Actions** as a free cloud build server and **Appetize.io** to run the APK in a browser.

#### Step 1 — Edit code on your phone
Go to [stackblitz.com](https://stackblitz.com) → New React Vite project → paste in the source files.

#### Step 2 — Push to GitHub
Use the StackBlitz GitHub integration (bottom-left button) to push to a new repo.

#### Step 3 — GitHub Actions builds the APK
Every push to `main` automatically:
1. Installs Node 18 + Java 17 + Android SDK
2. Builds the Vite web app (`npm run build`)
3. Adds the Android Capacitor platform
4. Patches `AndroidManifest.xml` for Samsung DeX
5. Compiles `app-debug.apk` via Gradle
6. Uploads the APK as a downloadable artifact (kept 7 days)

Go to **Actions tab → latest run → Artifacts → BlenderDroid-debug-apk** to download.

#### Step 4 — Upload to Appetize.io
1. Go to [appetize.io](https://appetize.io)
2. Click **Upload your app**
3. Upload the `.apk` file
4. Get a shareable URL — runs in any browser, no install needed

---

### Option C — Local Android build (PC required)

```bash
npm install
npm run build
npx cap add android
npx cap sync android
npx cap open android        # Opens Android Studio
```

In Android Studio → **Build → Build Bundle(s)/APK(s) → Build APK(s)**

---

## ⌨️ Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `G` | Move tool |
| `R` | Rotate tool |
| `S` | Scale tool |
| `Esc` | Select tool |
| `Del` or `X` | Delete selected object |
| `Alt + Drag` | Orbit camera |
| `Shift + Alt + Drag` | Pan camera |
| `Scroll` | Zoom in / out |

---

## 🛠 Tech Stack

| Layer | Technology |
|-------|-----------|
| UI Framework | React 18 |
| 3D Engine | Three.js r128 |
| Build Tool | Vite 4 |
| Native Wrapper | Capacitor 5 |
| CI/CD | GitHub Actions |
| Preview / Share | Appetize.io |
| Target Platform | Android 10+ |

---

## 📦 Dependencies

```json
{
  "react": "^18.2.0",
  "react-dom": "^18.2.0",
  "three": "^0.128.0",
  "@capacitor/core": "^5.7.0",
  "@capacitor/android": "^5.7.0"
}
```

---

## 🗺 Roadmap

- [ ] Touch gesture support (pinch to zoom, two-finger pan)
- [ ] Edit Mode (vertex / edge / face selection)
- [ ] Sculpt Mode with brush tools
- [ ] glTF import / export (via glTF 2.0 I/O extension)
- [ ] Node-based material editor
- [ ] Timeline and keyframe animation
- [ ] Blender Python (bpy) ARM64 integration via NDK
- [ ] EEVEE-style post-processing (bloom, ambient occlusion)
- [ ] Multi-object selection
- [ ] Undo / Redo history

---

## 📄 Samsung DeX Notes

To enable DeX freeform window mode, the following is injected into `AndroidManifest.xml` automatically by the GitHub Actions build:

```xml
<meta-data
  android:name="com.samsung.android.sdk.multiwindow.enable_multi_window"
  android:value="true" />
<meta-data
  android:name="com.samsung.android.sdk.multiwindow.multiwindow_style"
  android:value="freeform" />
```

If you build locally, add this inside the `<application>` tag of `android/app/src/main/AndroidManifest.xml`.

---

## 🤝 Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss what you would like to change.

1. Fork the repo
2. Create your branch: `git checkout -b feature/my-feature`
3. Commit your changes: `git commit -m 'Add my feature'`
4. Push to the branch: `git push origin feature/my-feature`
5. Open a Pull Request

---

## 📝 License

MIT © BlenderDroid Contributors

---

> **Note:** BlenderDroid is an independent open-source project and is not affiliated with the Blender Foundation or the official Blender project.
