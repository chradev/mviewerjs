# O'Club STEAM Workshop: Participant Cheat Sheet (`CHEAT_SHEET.md`)

**Project:** Generative Penrose Impossible Triangle Logo (`penrose_config.py` & `generate_logo.py`)  
**Quick Reference:** Hexagonal Coordinates, Geometry Formulas, Transformations & AI Prompting

---

## 1. Hexagonal Grid & Coordinate System (\(60^\circ\))

Instead of standard \((x, y)\) square pixels, we build the tribar on an **equilateral triangular grid** \((u, v)\) using two basis vectors separated by \(60^\circ\):

* **Horizontal axis (\(\vec{e}_1\)):** \(\vec{e}_1 = (1, 0)\) — moves straight right (\(0^\circ\))
* **Diagonal axis (\(\vec{e}_2\)):** \(\vec{e}_2 = \left(\frac{1}{2}, \frac{\sqrt{3}}{2}\right)\) — moves up and right (\(60^\circ\))

### Converting Grid \((u, v)\) to Canvas \((x, y)\)
\[x = u + 0.5 \cdot v\]
\[y = v \cdot \frac{\sqrt{3}}{2} \approx 0.866 \cdot v\]

### ASCII Coordinate Map of the Base L-Arm (`arm1_uv`)
```text
       (0, S-w) ──── (w, S-w)         <-- Truncated Top Corner (60° cut)
          │             │
          │             │
          │         (w, 2w) ──────── (S-3w, 2w)
          │                              \
       (0, w) ────────────────────── (S-2w, w)   <-- Bottom-Left Fold
```
* **\(S\) (`9.0`):** Overall outer side length of the triangle.
* **\(w\) (`1.28`):** Width of a single ribbon/band (each side of the tribar has 2 parallel bands = \(2w\)).

---

## 2. Rotational Symmetry & Topological Fix

To generate the three interlocking arms without recalculating vertices manually, we rotate \((u, v)\) coordinates by **\(120^\circ\) counter-clockwise** inside a triangle of size \(S\):

\[(u, v) \xrightarrow{120^\circ} (S - u - v,\; u)\]

### Fixing the Bottom-Left Overlap (Chirality)
If all three arms are identical, the third arm (`arm3_uv`) extends down to \(v = w\) and overlaps the white bottom bar. We fix this by lifting only its two bottom-left vertices to \(v = 2w\):

```python
arm3_uv_fixed = [
    (u, 2*w) if (np.isclose(v, w) and u < 3*w) else (u, v)
    for (u, v) in arm3_uv
]
```

| Layer (`zorder`) | Polygon | Role in Illusion |
| :--- | :--- | :--- |
| `zorder = 1` | `poly1` (Lit face) | Sits behind at top & bottom-right; sits **in front** at bottom-left (`v = 2w` cut). |
| `zorder = 2` | `poly2` (Shadow face) | Overlaps `poly1` at bottom-right; tucked **behind** `poly3` at the top fold. |
| `zorder = 3` | `poly3` (Mid-tone face) | Overlaps `poly2` at the top fold; stops cleanly at `v = 2w` at bottom-left. |

---

## 3. Affine Transformations & 3D Text Relief

### Perspective Shear (`skew_deg`)
To make text lie flat on the angled 3D faces without tilting its horizontal baseline, we apply a **horizontal shear transformation**:

```python
transform = (
    Affine2D()
    .translate(-cx, -cy)       # 1. Center text around (0, 0) BEFORE skewing
    .skew_deg(skew_deg, 0.0)   # 2. Shear (+30° for top bar, -30° for bottom bar)
    .scale(scale, scale)       # 3. Convert font points (pt) to data units
    .translate(pos_x, pos_y)   # 4. Move to target bar position
)
```

### Three-Layer 3D Relief (`relief_strength`)
Simulates a point light source at **10 o'clock (top-left)**:

| Setting | Visual Effect | Layer Order (Bottom $\rightarrow$ Top) |
| :--- | :--- | :--- |
| `strength < 0` | **Debossed** (Engraved) | 1. Dark shadow (top-left) $\rightarrow$ 2. Bright highlight (bottom-right) $\rightarrow$ 3. Base text |
| `strength > 0` | **Embossed** (Raised) | 1. Dark drop-shadow (bottom-right) $\rightarrow$ 2. Bright highlight (top-left) $\rightarrow$ 3. Base text |
| `strength == 0` | **Flat** (Clean vector) | 1. Base text only |

---

## 4. Quick Parameter Reference (`generate_logo.py`)

| Parameter | Default | What It Controls |
| :--- | :--- | :--- |
| `palette` | `"orange"` | Color theme (`"ice-cold"`, `"orange"`, `"monochrome"`) |
| `transparent` | `True` | `True` = transparent RGBA background; `False` = solid white |
| `top_fontsize` | `48` | Font size in `pt` (`None` = auto-fits 75% of upper band height) |
| `bottom_fontsize` | `32` | Font size in `pt` (`None` = auto-fits 50% of lower band height) |
| `top_offset_x / y` | `-0.5 / -0.1` | Fine-tunes position of `"O'Club"` on the lit bar |
| `bottom_offset_x / y` | `0.0 / 0.0` | Fine-tunes position of location text on the dark bar |
| `side_gap` | `0.65` | Horizontal spacing between triangle and right-hand 2-line title |

---

## 5. Effective AI Prompting Recipes (Co-Pilot Guide)

When collaborating with an AI assistant on geometry and graphics, follow the **V-S-I Rule (Visual Check $\rightarrow$ Spatial Constraint $\rightarrow$ Isolated Change)**:

* **Fixing Geometric Overlaps:**
  > *"The top and bottom-right corners look right, but in the bottom-left fold, the light horizontal bar must pass in front of the inner left bar. Keep `poly1` and `poly2` unchanged and adjust only the bottom vertices of `poly3`."*
* **Adding Parametric Controls:**
  > *"Add `offset_x` and `offset_y` parameters for both labels, and use the sign of `relief_strength` (`< 0` debossed, `> 0` embossed, `0` flat) to control the 3D effect independently."*
* **Debugging Library Errors:**
  > *"When `bottom_text` is an empty string `""`, `matplotlib.textpath.TextPath` raises `AttributeError: 'list' object has no attribute 'flags'`. Add an early-return guard for empty or whitespace-only strings."*
* **Creating a New Color Palette:**
  > *"Add a `'forest'` palette to `PALETTES` with three harmonious emerald-to-sage gradients lit from top-left (10 o'clock), plus high-contrast base, shadow, and highlight colors for both labels."*
