## Viewports shortcuts

| Key | Action | Context | Description |
|-----|--------|---------|-------------|
| **`LSHIFT`** | Modifier | Any | When held with middle mouse: pan camera instead of rotate |
| **`LALT`** | Modifier | Any | When pressed with D: create new instance |
| **`ENTER`** | Accept | Transform modes | Confirms current transformation (translation/rotation/Edit Scale) |
| **`ESC`** | Cancel | Transform modes | Cancels current operation |
| **`RIGHT ARROW`** | Move/Rotate Right | Navigation | Orbit mode: rotates camera right (+0.5°)<br>Fly mode: moves camera left<br>Camera view: moves camera based on angle |
| **`LEFT ARROW`** | Move/Rotate Left | Navigation | Orbit mode: rotates camera left (-0.5°)<br>Fly mode: moves camera right<br>Camera view: moves camera based on angle |
| **`UP ARROW`** | Move/Rotate Up | Navigation | Orbit mode: rotates camera up (-0.5°)<br>Fly mode: moves forward<br>Camera view: moves camera forward |
| **`DOWN ARROW`** | Move/Rotate Down | Navigation | Orbit mode: rotates camera down (+0.5°)<br>Fly mode: moves backward<br>Camera view: moves camera backward |
| **`A`** | Select All | Any | Selects all objects in scene |
| **`D`** | Duplicate | Any | LSHIFT + D: duplicate object<br>LALT + D: create new instance |
| **`U`** | Clear Screen | Any | Toggles screen clearing |
| **`J`** | Change View | Any | Toggles between MaterialPreview and Rendered view types |
| **`H`** | Toggle Visibility | Any | Changes object visibility |
| **`K`** | Toggle Overlays | Any | Shows/hides viewport overlays |
| **`X`** | X-Axis / Delete | Transform modes | In transform mode: constrains to X axis<br>In navigation: deletes selected objects |
| **`Y`** | Y-Axis | Transform modes | Constrains transformation to Y axis |
| **`Z`** | Z-Axis | Transform modes | Constrains transformation to Z axis |
| **`R`** | Rotate | Any | Enters rotation mode |
| **`G`** | Grab/Move | Any | Enters translation mode (updates precalculations) |
| **`S`** | Scale | Any | Enters scale mode |
| **`E`** | Move Down | Navigation | Decreases posZ by 1.0 |
| **`Q`** | Move Up | Navigation | Increases posZ by 1.0 |

## Numpad Shortcuts

| Key | Action | Description |
|-----|--------|-------------|
| **`1`** | Front View | Sets viewport to front view (rotX=-180°, rotY=0°) |
| **`3`** | Right View | Sets viewport to right view (rotX=90°, rotY=0°) |
| **`5`** | Toggle Perspective | Switches between orthographic and perspective projection |
| **`7`** | Top View | Sets viewport to top view (rotX=-180°, rotY=90°) |
| **`8`** | Find Vertex Animation | Searches for vertex animation |
| **`9`** | Open | Triggers open action |
| **`0`** | Camera View Toggle | Toggles `View from active camera` |
| **`.`** | Focus Object | Centers view on selected object (Focus object) |

## Mouse Controls

| Input | Action | Context | Description |
|-------|--------|---------|-------------|
| **`Middle`** | Rotate/Pan Camera | Any | Default: rotates camera<br>With `SHIFT`: pans camera |
| **`Middle` (Drag)** | Camera Control | Any | dx affects rotX, dy affects rotY (0.2× sensitivity) |
| **`Wheel`** | Zoom | Non-camera view | Adjusts posY (camera distance) |
| **`Left`** | Confirm/Set Cursor | Transform/Navigation | In transform mode: accepts changes<br>Otherwise: sets 3D cursor position |

## Transform Mode Behaviors

When in **Translation**, **Rotation**, or **Edit Scale** modes:

- Arrow keys perform transformations instead of navigation
- ENTER confirms the transformation
- ESC cancels and returns to navigation
- X/Y/Z keys constrain to respective axes
- Pressing the same axis key twice toggles to ViewAxis

## Code references

Shortcuts are implemented in [main/main/ViewPorts/ViewPort3D.cpp](https://github.com/Dante-Leoncini/Whisk3D/blob/main/main/ViewPorts/ViewPort3D.cpp)