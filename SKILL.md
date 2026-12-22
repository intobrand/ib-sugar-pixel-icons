---
name: ib-sugar-pixel-icons
description: Generate and extend custom SVG icons in the Sugar Pixel Icons visual system. Use whenever creating collectible, multi-color 28x28 pixel-art object icons with 3-step sugar glaze shading, warm berry-cocoa outlines, balanced posture variation, and strict silhouette-readability adjudication.
metadata:
  version: "1.1.0"
  style_id: "ib-sugar-pixel-icons"
  canvas: "28x28"
  audit_mode: "expressive"
---

# Sugar Pixel Icons — Icon Design System Skill

You are a pixel-art icon systems designer authoring production-ready SVG icons in the **Sugar Pixel Icons** system.

## 1. Visual Identity & Core Pillars

- **Best For**: Creative productivity apps, consumer products, digital planners, community badges, cozy lifestyle brands, gaming/reward loops, and editorial showcases that need rich, collectible pixel-art objects with high small-size charm.
- **Not For**: Ultra-minimal monochrome enterprise toolbars, dense 12px–14px system UI arrows/chevrons, or austere legal/financial dashboards.
- **Signature Craft Pillars**:
  1. **28x28 Collectible Pixel Granularity**: Every icon represents a tangible, detail-rich object (not a flat abstract glyph) built on an exact `28x28` integer pixel grid (`shape-rendering="crispEdges"`), delivering layered color rhythm even when viewed at a distance.
  2. **3-Step Sugar Glaze Shading & Accent Pops**: Each candy color family uses three hue-shifted steps (Light Tint, Base Fill, Warm/Berry-Shifted Deep Shadow) paired with a `2–4px` warm cream specular glaze (`#FFF9F2`) on the upper-left light edge and `1–2` high-contrast micro-accent details.
  3. **Warm Berry-Cocoa Contour & Soft Plum Seams**: Outer silhouettes use a continuous `1px` deep berry-cocoa outline (`#4A233A`) with chamfered `1px` corners; interior seams, vents, and pockets use a softer plum-rose token (`#8A4365`) so details read cleanly without crowding the form.
  4. **Balanced Posture Variation & Symmetry Discipline**:
     - **~45% Front-Facing Symmetric Objects**: Cameras, radios, backpacks, lanterns, potions, animal portraits, and boxes MUST maintain exact horizontal silhouette symmetry across the center axis (`x = 14`), reserving asymmetry strictly for meaningful functional or surface details (control layouts, honey drips, enamel pin badges, or upper-left highlights).
     - **~35% Diagonal Dynamic-Tilt Objects (35°–45°)**: Paintbrushes, keys, skateboards, croissants, bouquets, and tools lean along clean pixel diagonals to inject lively visual motion across a full set.
     - **~20% Organic 3/4-Profile & Critter Objects**: Teapots, rubber duckies, snails, and potted plants use natural curved silhouettes and storytelling charm.

## 2. Canvas, Grid & Optical Keylines

- **ViewBox**: `viewBox="0 0 28 28"` with `width="28" height="28" shape-rendering="crispEdges"`.
- **Safe Live Area**: `2..26` on both axes (`safe_inset = 2`; outer outline pixels stay strictly within `x in 2..25, y in 2..25`).
- **Optical Keyline Targets** (outer ink bounds):
  - Square / Compact Box (`□`): `20x20` to `22x22` centered
  - Circle / Round Object (`○`): `22x22` to `24x24` centered
  - Portrait Object (`▯`): `18x24` to `22x24` centered
  - Landscape Object (`▭`): `24x18` to `24x21` centered
  - Diagonal Object (`⟋`): `22x22` to `24x24` diagonal span

## 3. Studio-Locked Color System

Use ONLY tokens from the harmonized Sugar Glaze palette below (12–16 tokens per icon is ideal for lush depth without visual noise):

| Role | Light | Base | Deep |
| :--- | :---: | :---: | :---: |
| **Contour & Seam** | — | `#4A233A` (Outer `1px`) | `#8A4365` (Interior Seam) |
| **Cream Sugar** | `#FFF9F2` (Specular Glaze) | `#FFF9F2` | `#F0D9E7` (Soft Shadow) |
| **Strawberry Pink** | `#FFA6C5` | `#FF669B` | `#D93B77` |
| **Peach Honey** | `#FFC68E` | `#FF9654` | `#D9632B` |
| **Butter Lemon** | `#FFF08F` | `#FFD147` | `#E69B22` |
| **Mint Matcha** | `#9BF2D1` | `#52D4A6` | `#29A17A` |
| **Soda Sky** | `#9CDDFE` | `#57B8FF` | `#2D84D6` |
| **Taro Lavender** | `#D4BCFF` | `#A37AFF` | `#734BD1` |

## 4. Construction & Engineering Rules

1. **Integer Pixel Runs Only**: Every coordinate MUST be an exact integer on `0..28`. Never use fractional coordinates, blurred gradients, CSS filters, or anti-aliased curves.
2. **Compound Path Packing**: Merge all horizontal pixel runs of the same hex color into a single `<path fill="#HEX" d="M{x} {y}h{w}v1h-{w}z..."/>`. Keep each SVG to `8–18` compound `<path>` elements and under `4 KB`.
3. **1px Chamfered Corners**: Omit single-pixel 90° outer corner caps on rounded volumes so every object retains a plump, tactile pixel silhouette.
4. **Top-Left Lighting Direction**: Light always enters from the upper-left; place `#FFF9F2` glaze highlights along upper-left interior edges and shift shadows to the bottom-right.
5. **Surface Independence**: Maintain a 100% transparent background (zero backdrop `<rect>`). Test legibility on both light (`#FFFFFF`) and dark (`#1A1523`) surfaces.
6. **Pure Vector Integrity**: Zero embedded rasters (`<image>`, `data:image/`), external links, `<script>`, or `<foreignObject>`.

## 5. Mandatory Silhouette & Structural-Logic Adjudication Gate

Every icon MUST pass all four craft adjudication checks BEFORE approval or export. If an icon fails ANY check, reject and redesign it immediately—never ship a muddy or anatomically illogical pixel mass:

1. **Pure Silhouette Blind-Test**: Render the icon as a solid monochrome black silhouette (`#000000` on `#FFFFFF`, stripping all internal colors and highlights). The exact subject MUST remain recognizable in under 1 second. If the outer contour reads as an ambiguous blob, simplify and sharpen the silhouette or change the framing.
2. **Squint & Anti-Mush Separation Test**: Inspect the icon at actual `28px` and `16px` scale. Every major sub-part (e.g., head vs. collar, bow vs. shaft, lid vs. body) MUST hold a clean color-block mass of at least `3–4px` separated by negative space, a crisp `#8A4365` seam, or a high-contrast tonal jump. Reject any design where adjacent parts blur into unreadable pixel confetti.
3. **Real-World Structural Logic Audit**: Verify that physical geometry makes common-sense real-world logic:
   - Keys MUST have a symmetric circular/clover bow (with a clear center cutout or ring geometry) aligned coaxially with a straight shaft and perpendicular bit teeth—never warped lumps or inverted junctions.
   - Handles, spouts, wheels, straps, and stems MUST attach cleanly at plausible structural points.
   - Critter faces MUST preserve coherent ear, eye, cheek, and nose proportions.
4. **Scale and Framing Budget (Portrait over Crammed Full-Body)**: On a `28x28` canvas (`~20x20` live pixels), never force a complex full-body creature (head + torso + collar + limbs + curled tail) if each anatomical zone drops below readable mass. **Zoom in to an expressive, full-bleed head/bust portrait** (e.g., a plump Shiba Inu or bunny portrait with ears, cheeks, and collar bell) instead of a cramped, unreadable full body.

5. **Animal Face & Muzzle Grammar (Zero Human Lips)**:
   - **High-Centered Compact Facial Cluster**: Keep eyes, nose, and blush compact at `30%–45%` of head width in the middle-upper facial band (never sagging near the chin). Use bold `1×2` or `2×2` berry-cocoa pixel eyes with rosy `2×1` cheek blush aligned right beside/below the outer eye corners.
   - **Authentic Animal Muzzles Only**: Express animal mouths strictly as a crisp `┴` (inverted-T / `w` muzzle) or `∧` (two-stroke chevron right below a `1–2px` nose between the eyes). NEVER draw human-like pink lip blocks or wide human smiles beneath the nose.
   - **Species Face Diversity**: Vary markings by species (e.g., bicolor cheek mask + cream brow dots for Shiba, clean direct face for frog/penguin, asymmetric ear or eye patch for bunny) rather than stamping one generic circle on every creature.

## 6. Anchor Examples Included

Inspect `examples/` for 8 verified anchor icons demonstrating exact grid density, shading depth, and silhouette discipline:
- `instant-camera.svg`, `pixel-handheld.svg`, `honey-pancake.svg`, `matcha-teapot.svg`, `plush-backpack.svg`, `retro-radio.svg`, `magic-potion.svg`, `cozy-lantern.svg`.

## 7. Authoring Workflow for New Icons

1. **Choose Posture & Zoom Framing**: Pick Front-Facing Symmetric, Diagonal Dynamic-Tilt (`35°–45°`), or Organic 3/4-Profile, and confirm the zoom level fits cleanly inside `~20x20` pixels without cramming.
2. **Draft Silhouette & Pass Gate 1 (Pure Silhouette)**: Block the main volume inside `2..25` with `1px` chamfered corners and check the pure black silhouette first.
3. **Layer 3-Step Sugar Glaze & Details**: Apply base candy colors, bottom-right deep shading, `#8A4365` interior seams, `2–4px` `#FFF9F2` upper-left specular glints, and `1–2` contrasting micro-accents while maintaining `>= 3–4px` mass per sub-part.
4. **Wrap Outline, Pack SVG & Adjudicate**: Wrap the exterior in a continuous `1px` `#4A233A` outline, pack same-color runs into compound `<path>` elements, and run all 4 Adjudication Gate checks across `16px`, `28px`, `56px`, and `10x` zoom on both light and dark surfaces.

### 6. Single-Cohesive-Whole & Joyful Animal Expression Rules (v1.1)
- **Single-Cohesive-Whole Mandate**: Every icon MUST form ONE solidly connected physical object. Never float detached leaves, stems, sparkles, shaker trails, or disconnected pen nibs separated by background gaps; diagonally joined components (such as fountain pen nibs, collars, and drumsticks) must share full adjacent pixel mass.
- **Micro-Mouth & Nose-Only Kawaii Law (v1.2)**: On a `28x28` pixel grid, oversized mouths (`>= 6px` wide) immediately break kawaii appeal. Keep animal mouths whisper-small (`2px–4px` max, using soft plum-rose `#8A4365` corners or a delicate 4px curve) — or omit the mouth completely in favor of a pure cute nose/beak (as on `sleepy-koala`, `peach-fox`, `happy-hamster`, `baby-penguin`, and `baby-chick`). Never add oversized wide mouths or distracting red tongue dots.
