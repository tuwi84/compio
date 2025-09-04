# compio
**Greenscreen compositing toolkit for Unreal Engine 5 Composure (non-LED stages).**
<img width="2556" height="774" alt="image" src="https://github.com/user-attachments/assets/7f725021-4e00-4c5c-965e-65f3acd948f2" />

Compio pairs a flicker-stable Lumen CG capture with a clean Composure setup
for camera-tracked greenscreen shoots. It’s built for greenscreen stages where
you’re not using LED volumes and still need Composure.

## What you get
- Stable Lumen plate capture (TSR, persistent ViewState, exposure lock)
- Drop-in Composure graph (CG Layer + Keying + optional BG plate)
- Works in Editor and PIE (ticks in editor for live preview)

## Quick start
1. Enable **Composure** plugin in UE5.
2. Create a **Render Target** asset (e.g. `RT_ChromaComposure_1080p`, RGBA16f).
3. Add **Clean Lumen Capture Component** to your **CineCameraActor** (or set `Source Camera Actor`).
4. Set the component’s **Output** to your RT asset.
5. In Composure: create a Composite → add **CG Layer** → set input to your RT asset.
6. Add a **Keyer** (Chroma) layer above your plate; tune spill/threshold.
7. Preview the composite or route it via **Composure Compositing Target**.

## Why (non-LED)?
LED stages rarely need Composure—background is “in-camera.” For **greenscreen**, you still
need **keying + CG plates**: that’s where Compio fits.

## License
MIT
