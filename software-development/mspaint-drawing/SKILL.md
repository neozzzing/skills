---
name: mspaint-drawing
description: Draw in MS Paint via Python — open Paint, select tools, set brush size, and draw shapes using dot-stamping mouse technique.
triggers:
  - draw in paint
  - control paint with python
  - automate ms paint drawing
---

# MS Paint Drawing via Python

## Key Lesson: Why pyautogui drag/mouseDown FAILS in Paint

MS Paint is a Windows GDI application. It responds to **Win32 window messages** (WM_MOUSEMOVE, WM_LBUTTONDOWN), NOT hardware-level input events.

- `pyautogui.mouseDown/mouseUp/drag` — uses SendInput, Paint IGNORES it
- `pydirectinput` — uses DirectInput (for games), Paint IGNORES it
- `win32api.mouse_event` — old API, Paint does respond, BUT drag still unreliable
- **BEST: stamp individual dots** — click+release at each point, no drag needed

## Correct Drawing Technique: Dot Stamping

Instead of click-hold-drag (unreliable), stamp individual dots along the path:

```python
import win32api, win32con, time

def dot(x, y):
    win32api.SetCursorPos((x, y))
    time.sleep(0.02)
    win32api.mouse_event(win32con.MOUSEEVENTF_LEFTDOWN, x, y, 0, 0)
    time.sleep(0.02)
    win32api.mouse_event(win32con.MOUSEEVENTF_LEFTUP, x, y, 0, 0)
    time.sleep(0.01)

def dot_line(x1, y1, x2, y2, steps=60):
    for i in range(steps + 1):
        t = i / steps
        dot(int(x1 + (x2-x1)*t), int(y1 + (y2-y1)*t))

def dot_arc(ocx, ocy, rx, ry, a0_deg, a1_deg, steps=80):
    import math
    for i in range(steps + 1):
        a = math.radians(a0_deg + (a1_deg - a0_deg) * i / steps)
        dot(int(ocx + rx * math.cos(a)), int(ocy - ry * math.sin(a)))
```

## Full Setup Sequence (always follow this order)

```python
import subprocess, win32gui, win32api, win32con, ctypes, time, os
import comtypes, comtypes.client
from comtypes.gen.UIAutomationClient import *
import pyautogui

user32 = ctypes.windll.user32

# 1. Close and reopen Paint fresh every run
os.system('cmd /c "taskkill /f /im mspaint.exe" >nul 2>&1')
time.sleep(2)
subprocess.Popen(['mspaint'])

# Wait until window appears
for _ in range(20):
    hwnd = win32gui.FindWindow(None, 'Untitled - Paint')
    if hwnd: break
    time.sleep(0.5)

user32.SetForegroundWindow(hwnd)
user32.BringWindowToTop(hwnd)
time.sleep(1.5)

# 2. UIA setup
uia = comtypes.client.CreateObject(CUIAutomation._reg_clsid_, interface=IUIAutomation)
el = uia.ElementFromHandle(hwnd)
cond = uia.CreateTrueCondition()

def find_named(name):
    all_el = el.FindAll(TreeScope_Descendants, cond)
    for i in range(all_el.Length):
        c = all_el.GetElement(i)
        try:
            if c.CurrentName == name:
                return c
        except: pass
    return None

# 3. Select Brush tool (default tool is "Select" — must change before drawing)
r = find_named('Brushes').CurrentBoundingRectangle
pyautogui.click((r.left+r.right)//2, (r.top+r.bottom)//2)
time.sleep(0.8)
r2 = find_named('Brush').CurrentBoundingRectangle
pyautogui.click((r2.left+r2.right)//2, (r2.top+r2.bottom)//2)
time.sleep(0.5)

# 4. Verify tool active
canvas_el = find_named('Using Brush tool on Canvas')
assert canvas_el is not None, "Brush not active!"

# 5. Get canvas bounds from UIA (NEVER hardcode)
cr = canvas_el.CurrentBoundingRectangle
cx = (cr.left + cr.right) // 2
cy = (cr.top + cr.bottom) // 2

# 6. Set brush size via UIA RangeValue (slider range 0-90, value = px size)
all_el = el.FindAll(TreeScope_Descendants, cond)
for i in range(all_el.Length):
    c = all_el.GetElement(i)
    try:
        if c.CurrentName == 'Size' and c.CurrentControlType == 50015:
            rv = c.GetCurrentPattern(10003).QueryInterface(IUIAutomationRangeValuePattern)
            rv.SetValue(20)  # 20px brush
            time.sleep(0.3)
            break
    except: pass

# 7. Click canvas to give it focus, then re-focus Paint
pyautogui.click(cx, cy)
time.sleep(0.5)
user32.SetForegroundWindow(hwnd)
time.sleep(0.5)
```

## Newly discovered controllable UIA elements in modern Paint (Windows 11)

The Paint build on this machine exposes much more through UI Automation than the original skill captured.

Directly addressable via UIA on this machine:
- Tools: `Pencil`, `Fill`, `Text`, `Eraser`, `Color picker`, `Magnifier`
- Groups: `Brushes`, `Shapes`, `Colors`, `Layers`, `Copilot`
- Sliders: `Size` and `Opacity` (both real RangeValue controls)
- Canvas: `Using Brush tool on Canvas` (canvas bounding box is readable)
- Colors by name: `Black`, `Gray`, `Red`, `Orange`, `Yellow`, `Green`, `Turquoise`, `Indigo`, `Purple`, `White`, `Light gray`, `Brown`, `Rose`, `Gold`, `Light yellow`, `Lime`, `Light turquoise`, `Blue-gray`, `Lavender`

After opening the `Shapes` gallery, the following are directly selectable by name via UIA:
- `Line`
- `Curve`
- `Oval`
- `Rectangle`
- `Rounded rectangle`
- `Polygon`
- `Triangle`
- `Right triangle`
- `Diamond`
- `Pentagon`
- `Hexagon`
- `Right arrow`
- `Left arrow`
- `Up arrow`
- `Down arrow`
- `Four-point star`
- `Five-point star`
- `Six-point star`
- `Rounded rectangular callout`
- `Oval callout`
- `Cloud callout`
- plus `Shape outline` and `Shape fill` controls

## Better strategy than "dot stamping only"

Use this priority order:

1. **UIA-select native shape tools first** for clean geometry
   - circles/ellipses -> `Oval`
   - straight segments -> `Line`
   - rectangles -> `Rectangle` / `Rounded rectangle`
   - speech bubbles -> callouts
2. **Use dot stamping for freeform contours**
   - hair, faces, car silhouettes, irregular outlines
3. **Use image-driven feature extraction** when the user wants similarity to a reference image
   - use OpenCV feature/corner detection on the actual image
   - optionally add Canny edge samples for stronger contours
   - if a face is present, try a face detector and add denser points inside the face region
   - save a local preview image showing the extracted points before or after drawing
   - then map those extracted points into the current Paint canvas bounds and stamp dots at those locations
4. **Use named color buttons via UIA** instead of coordinate-picking colors when a palette color is sufficient
5. **Use Size/Opacity sliders via UIA RangeValue** instead of hotkeys or guessed drags

This means the earlier claim that Paint control is basically limited to dot stamping was incomplete. Dot stamping is still the safest freehand technique, but native shapes and image-driven point extraction are now first-class options on this machine.

## Feature-point workflow from a reference image

When the user says things like:
- "draw as similar as you can"
- "use the reference image"
- "fetch feature point from reference image"

prefer this workflow over hand-describing the image:

1. Load the reference image locally
2. Crop away obvious blank margins if needed
3. Extract points from the real image:
   - `cv2.goodFeaturesToTrack(...)` for strong corners/features
   - `cv2.Canny(...)` for edge points / silhouette reinforcement
   - optional Haar face detection to bias more points into the face area
4. Deduplicate onto a coarse grid so Paint is not flooded with nearly identical points
5. Save a preview PNG with the extracted points overlaid on the reference crop
6. Reopen Paint fresh, select Brush, set a small size (e.g. 5)
7. Map image coordinates into a live canvas portrait box using the current UIA canvas bounds
8. Stamp dots in a stable order (e.g. whole -> edge -> face, or low-priority -> high-priority)
9. Save a verification screenshot/crop of the Paint result

Useful packages discovered here:
- `opencv-python-headless` installs and works on this machine
- built-in OpenCV Haar cascade path is available via `cv2.data.haarcascades`

Proven output files pattern:
- `*_preview.png` for the extracted feature-point overlay
- `*_paint.png` for the Paint result verification

## Pitfalls

- **Default tool is "Select"** — always switch to the intended tool before drawing
- **Never hardcode canvas coordinates** — always read from UIA `canvas_el.CurrentBoundingRectangle` after opening Paint; bounds change session to session
- **Always close/reopen Paint** at the start of every script run to avoid stale state
- **pyautogui is only for toolbar/gallery clicks when UIA invoke is inconvenient** — not for freehand drawing
- **win32api.mouse_event drag is unreliable** for continuous strokes in modern Paint — use dot stamping for freeform drawing
- **No print() during long freehand drawing loops** — terminal output can steal focus from Paint mid-draw
- **Verify the active tool via UIA** before drawing (e.g. canvas label such as `Using Brush tool on Canvas`)
- **Size slider** and **Opacity slider** are real sliders; prefer `RangeValuePattern.SetValue()`
- `Shapes` opens a gallery; after that, individual shapes can be selected by name via UIA
- Paint window title is usually `'Untitled - Paint'` when freshly opened on this machine
