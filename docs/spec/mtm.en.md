# <i class="bi bi-emoji-smile-fill"></i> Manga Toon Mouth <span class="new-label">NEW</span> {data-toc-label="Manga Toon Mouth"}

<figure class="ms-page-hero"><img src="../../assets/img/hero/hero_mtm.webp" alt="A render using Manga Toon Mouth"></figure>

<p style="font-family:var(--md-code-font);font-size:.62rem;color:var(--ms-guide-ink);letter-spacing:.06em">MTM · Material › Manga Toon Mouth › MTS Mouth Paint</p>

The mouth is <strong>a single mouth mesh</strong>. The teeth, tongue and throat are drawn on it by the shader. There are no extra meshes behind it, so the shape of the mouth is the mask and the teeth and tongue never stick out of it.

## <i class="bi bi-layers-fill"></i> Layer stack

Drawn from back to front. Each position is calculated from the view direction, so the mouth looks deep when the camera moves.

<div class="ms-stack" id="stack-mtm"></div>

## <i class="bi bi-diagram-2-fill"></i> Node tree

<div class="ms-graph"><div class="flow"><div class="col"><div class="ms-node"><div class="hd h-geo">Mouth mesh</div><div class="bd">Subdivide → Shrinkwrap<i>Sticks to the face surface</i></div></div></div><div class="wire"></div><div class="col"><div class="ms-node big sel"><div class="hd h-group">Manga Toon Mouth [material]</div><div class="bd">MTS Mouth Paint<i>One node group draws the teeth, tongue, throat and shadows</i></div></div></div><div class="wire"></div><div class="ms-node"><div class="hd h-out">Render</div><div class="bd">Drawn in the shape of the mesh<i>Nothing appears outside the mouth</i></div></div></div></div>

<div class="ms-pipe"><div><em>Coords</em><b>Coordinates</b><span>Finds the center, width and up direction from the shape of the mouth mesh</span></div><div><em>Warp</em><b>Teeth row</b><span>Warps the whole row as one rectangle with arch, slant and bend</span></div><div><em>Depth</em><b>Depth</b><span>Finds where the line of sight meets the curved teeth, the rounded tongue and the back of the mouth</span></div><div><em>Shade</em><b>Shading</b><span>Adds colors, teeth thickness, shadows and light shading</span></div></div>

## <i class="bi bi-box-seam-fill"></i> Switching from the previous (geometry) mouth

Mouths made with the previous method, with a Geometry Nodes interior, still open as they are. Select the mouth and click **Switch to Shader Mouth** in the material panel to convert it.

- The **colors** of the teeth, tongue and interior are kept
- The meshes behind the mouth, the hole in the face, the teeth shape settings and the rig links of the teeth and tongue are **removed**. Set the shape again with the settings on this page
- The shader mouth has no Teeth Style (round, jagged) or fang. If a mouth needs them, keep it as it is

## <i class="bi bi-sliders2"></i> Inputs

Each row shows **the value changing from left to right**. The values are written under each image. The yellow cell is the setting's default; all other settings stay at their defaults. You can add keyframes and drivers to the values.

??? info "All settings"

    | Panel | Setting | Default |
    |---|---|---|
    | Upper / Lower Teeth | [Upper Height](#mtm-upper-height) | 0.32 |
    | Upper / Lower Teeth | [Upper Arch](#mtm-upper-arch) | −0.1 |
    | Upper / Lower Teeth | [Upper Slant](#mtm-upper-slant) | 0 |
    | Upper / Lower Teeth | [Upper Bend](#mtm-upper-bend) | 0 |
    | Upper / Lower Teeth | [Upper X](#mtm-upper-x) | 0 |
    | Upper / Lower Teeth | [Upper Forward](#mtm-upper-forward) | 0 |
    | Teeth Shape | [Teeth Width](#mtm-teeth-width) | 1.12 |
    | Teeth Shape | [Teeth Curve](#mtm-teeth-curve) | 0.3 |
    | Teeth Shape | [Teeth Count](#mtm-teeth-count) | 8 |
    | Teeth Shape | [Gap Width](#mtm-gap-width) | 0.018 |
    | Teeth Shape | Teeth Depth | 0.16 |
    | Teeth Shape | Line Width | 0.012 |
    | Teeth Thickness | [Thickness](#mtm-thickness) | 0.16 |
    | Teeth Thickness | Thickness Down | 0.015 |
    | Drop Shadow | [Lip Shadow](#mtm-lip-shadow) | 0.6 |
    | Drop Shadow | [Shadow Distance](#mtm-shadow-distance) | 0.45 |
    | Drop Shadow | Lip Shadow Size | 0.12 |
    | Drop Shadow | Teeth Shadow | 0.5 |
    | Drop Shadow | Camera Follow | 0.7 |
    | Drop Shadow | Shadow Softness | 0 |
    | Tongue | [Tongue Up Down](#mtm-tongue-updown) | −0.35 |
    | Tongue | [Tongue Back](#mtm-tongue-back) | 0.95 |
    | Tongue | [Tongue Width](#mtm-tongue-width) | 0.58 |
    | Tongue | Tongue Thickness | 0.25 |
    | Tongue | Tongue Length | 0.5 |
    | Inside | [Inside Depth](#mtm-inside-depth) | 1.3 |
    | Inside | Throat Size | 0.45 |
    | Inside | Throat Up Down | 0.05 |
    | Shading | Brightness | 1 |
    | Shading | Light Shading | Off |
    | Shading | Flip Vertical / Horizontal | Off |

    Each part also has its own color: teeth, gaps, lines, thickness, shadow, tongue, interior and throat. The lower teeth default to a height of 0.2; the rest match the upper teeth.

### Upper / Lower Teeth

<p style="font-size:.66rem;color:var(--ms-ink-2)">Compared on the upper teeth. The lower teeth have the same settings. Each row can be turned on or off.</p>

<div class="ms-prop" id="mtm-upper-height"><div class="ph"><strong>Upper Height</strong><code>Upper Height</code><span class="chips"><span class="chip p">Default 0.32</span><span class="chip">Compared 0.1 → 0.6</span></span></div><p class="desc">Height of the row from root to tip. Half the mouth width = 1.</p><img loading="lazy" src="../../assets/img/spec/mtm_upper_height.webp" alt="Upper Height compared at 0.1, 0.2, 0.32, 0.45 and 0.6"><div class="ms-vals" style="--n:5"><span>0.1</span><span>0.2</span><span class="def">0.32</span><span>0.45</span><span>0.6</span></div></div>

<div class="ms-prop" id="mtm-upper-arch"><div class="ph"><strong>Upper Arch</strong><code>Upper Arch</code><span class="chips"><span class="chip p">Default −0.1</span><span class="chip">Compared −0.4 → 0.3</span></span></div><p class="desc">Bows the edge of the teeth. Negative lowers the center, positive raises it.</p><img loading="lazy" src="../../assets/img/spec/mtm_upper_arch.webp" alt="Upper Arch compared at −0.4, −0.25, −0.1, 0.1 and 0.3"><div class="ms-vals" style="--n:5"><span>−0.4</span><span>−0.25</span><span class="def">−0.1</span><span>0.1</span><span>0.3</span></div></div>

<div class="ms-prop" id="mtm-upper-slant"><div class="ph"><strong>Upper Slant</strong><code>Upper Slant</code><span class="chips"><span class="chip p">Default 0</span><span class="chip">Compared −0.3 → 0.3</span></span></div><p class="desc">Tilts the edge of the teeth to one side. Good for a one-sided smirk.</p><img loading="lazy" src="../../assets/img/spec/mtm_upper_slant.webp" alt="Upper Slant compared at −0.3, −0.15, 0, 0.15 and 0.3"><div class="ms-vals" style="--n:5"><span>−0.3</span><span>−0.15</span><span class="def">0</span><span>0.15</span><span>0.3</span></div></div>

<div class="ms-prop" id="mtm-upper-bend"><div class="ph"><strong>Upper Bend</strong><code>Upper Bend</code><span class="chips"><span class="chip p">Default 0</span><span class="chip">Compared −1.2 → 1.2</span></span></div><p class="desc">Curls the row forward or back toward the tips. Seen at an angle, the lines between the teeth curve.</p><img loading="lazy" src="../../assets/img/spec/mtm_upper_bend.webp" alt="Upper Bend compared at −1.2, −0.6, 0, 0.6 and 1.2"><div class="ms-vals" style="--n:5"><span>−1.2</span><span>−0.6</span><span class="def">0</span><span>0.6</span><span>1.2</span></div></div>

<div class="ms-prop" id="mtm-upper-x"><div class="ph"><strong>Upper X</strong><code>Upper X</code><span class="chips"><span class="chip p">Default 0</span><span class="chip">Compared −0.4 → 0.4</span></span></div><p class="desc">Moves the row sideways. Shot with Teeth Width at 0.7 so the move is easy to see.</p><img loading="lazy" src="../../assets/img/spec/mtm_upper_x.webp" alt="Upper X compared at −0.4, −0.2, 0, 0.2 and 0.4"><div class="ms-vals" style="--n:5"><span>−0.4</span><span>−0.2</span><span class="def">0</span><span>0.2</span><span>0.4</span></div></div>

<div class="ms-prop" id="mtm-upper-forward"><div class="ph"><strong>Upper Forward</strong><code>Upper Forward</code><span class="chips"><span class="chip p">Default 0</span><span class="chip">Compared −0.6 → 0.15</span></span></div><p class="desc">Moves the row forward or back. Negative = deeper, positive = closer. Teeth in front of the mouth mesh are not drawn, so keep positive values small.</p><img loading="lazy" src="../../assets/img/spec/mtm_upper_forward.webp" alt="Upper Forward compared at −0.6, −0.3, −0.15, 0 and 0.15"><div class="ms-vals" style="--n:5"><span>−0.6</span><span>−0.3</span><span>−0.15</span><span class="def">0</span><span>0.15</span></div></div>

### Teeth Shape

<div class="ms-prop" id="mtm-teeth-width"><div class="ph"><strong>Teeth Width</strong><code>Teeth Width</code><span class="chips"><span class="chip p">Default 1.12</span><span class="chip">Compared 0.5 → 1.8</span></span></div><p class="desc">Width of both rows (mouth width = 1). The number of teeth stays the same; the whole row stretches.</p><img loading="lazy" src="../../assets/img/spec/mtm_teeth_width.webp" alt="Teeth Width compared at 0.5, 0.8, 1.12, 1.4 and 1.8"><div class="ms-vals" style="--n:5"><span>0.5</span><span>0.8</span><span class="def">1.12</span><span>1.4</span><span>1.8</span></div></div>

<div class="ms-prop" id="mtm-teeth-curve"><div class="ph"><strong>Teeth Curve</strong><code>Teeth Curve</code><span class="chips"><span class="chip p">Default 0.3</span><span class="chip">Compared 0 → 1</span></span></div><p class="desc">Bends the row back toward the mouth corners. Seen at an angle, the part that turns away is hidden.</p><img loading="lazy" src="../../assets/img/spec/mtm_teeth_curve.webp" alt="Teeth Curve compared at 0, 0.15, 0.3, 0.6 and 1"><div class="ms-vals" style="--n:5"><span>0</span><span>0.15</span><span class="def">0.3</span><span>0.6</span><span>1</span></div></div>

<div class="ms-prop" id="mtm-teeth-count"><div class="ph"><strong>Teeth Count</strong><code>Teeth Count</code><span class="chips"><span class="chip p">Default 8</span><span class="chip">Compared 4 → 16</span></span></div><p class="desc">Number of teeth in the row.</p><img loading="lazy" src="../../assets/img/spec/mtm_teeth_count.webp" alt="Teeth Count compared at 4, 6, 8, 12 and 16"><div class="ms-vals" style="--n:5"><span>4</span><span>6</span><span class="def">8</span><span>12</span><span>16</span></div></div>

<div class="ms-prop" id="mtm-gap-width"><div class="ph"><strong>Gap Width</strong><code>Gap Width</code><span class="chips"><span class="chip p">Default 0.018</span><span class="chip">Compared 0 → 0.08</span></span></div><p class="desc">Width of the lines between the teeth. 0 gives one solid strip.</p><img loading="lazy" src="../../assets/img/spec/mtm_gap_width.webp" alt="Gap Width compared at 0, 0.01, 0.018, 0.04 and 0.08"><div class="ms-vals" style="--n:5"><span>0</span><span>0.01</span><span class="def">0.018</span><span>0.04</span><span>0.08</span></div></div>

### Teeth Thickness

<div class="ms-prop" id="mtm-thickness"><div class="ph"><strong>Thickness</strong><code>Thickness</code><span class="chips"><span class="chip p">Default 0.16</span><span class="chip">Compared 0 → 0.4</span></span></div><p class="desc">Draws the edge face of the teeth as their thickness. It shows best from below for the upper teeth and from above for the lower teeth.</p><img loading="lazy" src="../../assets/img/spec/mtm_thickness.webp" alt="Thickness compared at 0, 0.08, 0.16, 0.28 and 0.4"><div class="ms-vals" style="--n:5"><span>0</span><span>0.08</span><span class="def">0.16</span><span>0.28</span><span>0.4</span></div></div>

### Drop Shadow

<div class="ms-prop" id="mtm-lip-shadow"><div class="ph"><strong>Lip Shadow</strong><code>Lip Shadow</code><span class="chips"><span class="chip p">Default 0.6</span><span class="chip">Compared 0 → 1</span></span></div><p class="desc">Strength of the shadow the lip casts at the root of the teeth. Lip Shadow Size sets how wide it is.</p><img loading="lazy" src="../../assets/img/spec/mtm_lip_shadow.webp" alt="Lip Shadow compared at 0, 0.3, 0.6, 0.8 and 1"><div class="ms-vals" style="--n:5"><span>0</span><span>0.3</span><span class="def">0.6</span><span>0.8</span><span>1</span></div></div>

<div class="ms-prop" id="mtm-shadow-distance"><div class="ph"><strong>Shadow Distance</strong><code>Shadow Distance</code><span class="chips"><span class="chip p">Default 0.45</span><span class="chip">Compared 0 → 1.2</span></span></div><p class="desc">How far the shadow of the teeth falls on the tongue and the back of the mouth. Raise Camera Follow to turn the shadow with the camera.</p><img loading="lazy" src="../../assets/img/spec/mtm_shadow_distance.webp" alt="Shadow Distance compared at 0, 0.2, 0.45, 0.8 and 1.2"><div class="ms-vals" style="--n:5"><span>0</span><span>0.2</span><span class="def">0.45</span><span>0.8</span><span>1.2</span></div></div>

### Tongue

<div class="ms-prop" id="mtm-tongue-updown"><div class="ph"><strong>Tongue Up Down</strong><code>Tongue Up Down</code><span class="chips"><span class="chip p">Default −0.35</span><span class="chip">Compared −0.7 → 0</span></span></div><p class="desc">Height of the tongue. It is calculated as a rounded solid, so its shape and what hides it change with the view.</p><img loading="lazy" src="../../assets/img/spec/mtm_tongue_updown.webp" alt="Tongue Up Down compared at −0.7, −0.5, −0.35, −0.2 and 0"><div class="ms-vals" style="--n:5"><span>−0.7</span><span>−0.5</span><span class="def">−0.35</span><span>−0.2</span><span>0</span></div></div>

<div class="ms-prop" id="mtm-tongue-back"><div class="ph"><strong>Tongue Back</strong><code>Tongue Back</code><span class="chips"><span class="chip p">Default 0.95</span><span class="chip">Compared 0.4 → 1.8</span></span></div><p class="desc">How far back the tongue sits. Smaller values bring it closer.</p><img loading="lazy" src="../../assets/img/spec/mtm_tongue_back.webp" alt="Tongue Back compared at 0.4, 0.7, 0.95, 1.3 and 1.8"><div class="ms-vals" style="--n:5"><span>0.4</span><span>0.7</span><span class="def">0.95</span><span>1.3</span><span>1.8</span></div></div>

<div class="ms-prop" id="mtm-tongue-width"><div class="ph"><strong>Tongue Width</strong><code>Tongue Width</code><span class="chips"><span class="chip p">Default 0.58</span><span class="chip">Compared 0.3 → 0.95</span></span></div><p class="desc">Width of the tongue. Use Tongue Thickness and Tongue Length for the other two directions.</p><img loading="lazy" src="../../assets/img/spec/mtm_tongue_width.webp" alt="Tongue Width compared at 0.3, 0.45, 0.58, 0.75 and 0.95"><div class="ms-vals" style="--n:5"><span>0.3</span><span>0.45</span><span class="def">0.58</span><span>0.75</span><span>0.95</span></div></div>

### Inside

<div class="ms-prop" id="mtm-inside-depth"><div class="ph"><strong>Inside Depth</strong><code>Inside Depth</code><span class="chips"><span class="chip p">Default 1.3</span><span class="chip">Compared 0.5 → 3</span></span></div><p class="desc">Depth to the back of the mouth. The deeper it is, the more the throat shifts when seen at an angle. Shot with the tongue off.</p><img loading="lazy" src="../../assets/img/spec/mtm_inside_depth.webp" alt="Inside Depth compared at 0.5, 0.9, 1.3, 2 and 3"><div class="ms-vals" style="--n:5"><span>0.5</span><span>0.9</span><span class="def">1.3</span><span>2</span><span>3</span></div></div>
