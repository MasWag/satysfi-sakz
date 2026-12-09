SakZ
====

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

SakZ is a vector drawing library for SATySFi.

Core Concepts
-------------

- `Point`: utility helpers for shifting points in the shared coordinate space.
- `Anchor`: named positions of nodes and bounding boxes (compass, direction, relative, named).
- `Content`: typeset, measured content (one or more lines) for content-sized nodes.
- `Node`: style-free geometry: rectangles, rounded rectangles, circles, ellipses, text blocks,
  content-sized nodes (`Node.fit`), and custom shapes (`Node.custom`, `Node.with-outline`); `Node.outline`
  exposes the outline paths.
- `Callout`: speech bubbles: content-sized bodies with a pointer towards a point source, as one contour.
- `Shadow`: opaque hard shadows of closed paths and node outlines (callouts included), as drawables.
- `PointSource`: symbolic positions (points, node anchors, shifts) resolved to coordinates.
- `Edge`: connectors built from point sources, including lines, arrows, double lines, and double arrows.
- `Bounds`: possibly empty axis-aligned bounding boxes.
- `Drawable`: a styled node, edge, path, raw SATySFi graphics, attachment, or group placed in a shared
  coordinate space, with bounds and compositional positioning (`at`, `align`, `next-to`).
- `Scene`: the whole 2D drawing, represented as a list of drawables rendered together from one origin.
- `Arrowhead`: arrowhead shapes (`vee`, `triangle`) used by `Edge.arrow-with` and `Edge.double-arrow-with`.
- `Shape`: general-purpose closed shapes returned as SATySFi `path` values, such as `Shape.block-arrow`.

Quick start
-----------

A complete document (compile it from the repository root; after `satyrographos install`,
the `@import`s can be replaced by `@require: sakz/...`):

```
@require: base/path
@require: gr
@require: stdja

@import: ../src/anchor
@import: ../src/arrowhead
@import: ../src/style
@import: ../src/node
@import: ../src/edge
@import: ../src/shape
@import: ../src/drawable
@import: ../src/scene

let-inline ctx \figure =
    let a = Node.rectangle (1cm, 1cm) 1.6cm 0.8cm in
    let b = Node.circle (5cm, 1cm) 0.5cm in
    let wave =
        Path.start (0cm, 0cm)
            |> Path.bezier-to (0.5cm, 0.6cm) (1cm, 0.6cm) (1.5cm, 0cm)
            |> Path.terminate in
    let drawables = [
        Drawable.of-node Style.default a;
        Drawable.of-node Style.default b;
        Drawable.of-edge Style.default
            (Edge.arrow-with (Arrowhead.triangle 2.5mm 2mm) [Edge.anchor a Anchor.east; Edge.anchor b Anchor.west]);
        Drawable.of-path (Style.stroke-only 1pt Color.black) wave
            |> Drawable.attach a Anchor.south (0cm -' 0.75cm, 0cm -' 0.75cm);
        Drawable.of-path (Style.fill-only (Color.gray 0.6)) (Shape.block-arrow 2mm 4mm 3mm (6cm, 1cm) (7.5cm, 1cm));
    ] in
    inline-graphics 8cm 2cm 0pt (Scene.render ctx drawables)
in

StdJa.document (| title = {SakZ}; author = {}; show-title = false; show-toc = false; |) '<
    +p { \figure; }
>
```

Coordinate convention
---------------------

All geometry (nodes, edges, paths, shapes) is given in SakZ *local* coordinates.
`Scene.render ctx drawables origin` (and `Drawable.render`) receives the absolute
position of the local point (0, 0) and translates everything by it.
`Drawable.attach` and `Drawable.shift` move a drawable within the local coordinate space.

Nodes, anchors, and positioning
-------------------------------

A complete document using content-sized nodes, custom geometry, anchors, point sources, and
positioning (compile it from the repository root):

```
@require: base/context
@require: gr
@require: stdja

@import: ../src/anchor
@import: ../src/style
@import: ../src/content
@import: ../src/node
@import: ../src/point-source
@import: ../src/edge
@import: ../src/drawable
@import: ../src/scene

let-inline ctx \pipeline =
    let pad = Node.padding 2mm 1mm in
    let style = Style.make (Some(0.5pt, Color.black)) (Some(Color.gray 0.92)) in
    let parse = Node.fit Node.rectangle pad (Content.of-lines ctx {| Parse | ${x \mapsto y} |}) (1.5cm, 1.2cm) in
    let check = Node.fit (Node.rounded 2mm) pad (Content.of-inline ctx {検査}) (4.5cm, 1.2cm) in
    %% Positioned at the node level, so its anchors follow the new position.
    let report = Node.fit Node.rectangle pad (Content.of-inline ctx {Report}) (0cm, 0cm)
        |> Node.next-to Anchor.east 8mm check in
    let mark =
        Drawable.of-path (Style.fill-only Color.red) (Gr.circle (0cm, 0cm) 0.6mm)
            |> Drawable.at (PointSource.anchor check Anchor.north-east) in
    let drawables = [
        Drawable.of-node style parse;
        Drawable.of-node style check;
        Drawable.of-node style report;
        mark;
        Drawable.of-edge Style.default (Edge.arrow [Edge.anchor parse Anchor.east; Edge.anchor check Anchor.west]);
        Drawable.of-edge Style.default (Edge.arrow [Edge.anchor check Anchor.east; Edge.anchor report Anchor.west]);
    ] in
    inline-graphics 9cm 2.4cm 0pt (Scene.render ctx drawables)
in

StdJa.document (| title = {SakZ}; author = {}; show-title = false; show-toc = false; |) '<
    +p { \pipeline; }
>
```

### Content-sized nodes

`Content` holds typeset lines measured with SATySFi's own metrics (`read-inline`,
`get-natural-metrics`): `Content.of-inline ctx it`, `Content.of-lines ctx {| ... | ... |}`, or
`Content.of-boxes` for already typeset `inline-boxes`. Each line occupies its height above and its
depth below the baseline; lines are separated by a gap (`Content.with-line-gap`, default 0.75mm)
and aligned with `Content.align-left`, `align-center` (default), or `align-right`. Width and height
used for layout are exactly those used for rendering.

`Node.fit shape options content center` sizes a node to its content:

```
Node.fit Node.rectangle (Node.padding 2mm 1mm) content (3cm, 2cm)
Node.fit (Node.rounded 2mm) (Node.padding 2mm 1mm |> Node.with-min-size 2cm 1cm) content (3cm, 2cm)
```

The outer size is `max(content size + 2 · padding, minimum size)`; the content is centered in the
frame and drawn on top of the outline, unaffected by the style. Negative padding is treated as 0.
A *shape* is any function `point -> length -> length -> Node.t` receiving the center and the outer
size, so a shape can depend on the measured content (e.g. a diamond `fun c w h -> diamond c (w *' 2.) (h *' 2.)`).

### Custom node geometries

```
Node.custom center (corner1, corner2) [outline-path; ...]   %% reference point, bounding box, outline
    |> Node.with-border (fun deg -> ...)                    %% boundary point in direction deg (optional)
    |> Node.with-anchor `tip` tip-point                     %% named anchors (optional)
```

The outline paths are painted with the style like any other node. Without `with-border` the
bounding box serves as the boundary. SakZ never intersects arbitrary Bézier paths; shapes provide
their own boundary function where it matters (see `examples/custom-node-demo.saty`).

### Anchors

| Anchor | Where it lies |
| --- | --- |
| `Anchor.center` | the node's reference point (the bounding-box center for built-in shapes) |
| `north`, `south`, `east`, `west`, `north-east`, ... | on the **boundary**, along the ray from the center towards the corresponding side midpoint or corner of the bounding box |
| `Anchor.direction deg` | on the **boundary**, along the ray at `deg` degrees (counter-clockwise from east) |
| `Anchor.relative fx fy` | on the **bounding box**: `(0, 0)` is its south-west and `(1, 1)` its north-east corner |
| `Anchor.named name` | a point defined with `Node.with-anchor`; an unknown name aborts with an error |

For rectangles the compass anchors are the side midpoints and corners; for a circle `north-east`
lies on the circle at 45°, whereas `Anchor.relative 1. 1.` is the corner of its bounding box.

### Point sources

`PointSource.point`, `PointSource.anchor node anchor`, and `PointSource.shift dx dy` describe
positions symbolically. `PointSource.resolve` returns *local* coordinates and
`PointSource.resolve-at origin` the *absolute* position (`origin + local`); rendering code translates
exactly once. Edges take point sources (`Edge.point`, `Edge.anchor`, `Edge.shift-point-source` are
aliases), and `Drawable.at source d` moves a drawable's local origin to a point source.

### Bounds and positioning

`Drawable.bounds d origin` returns absolute bounds (`Drawable.local-bounds d` for origin (0, 0)):

- nodes: **layout bounds**, the node's bounding box including content and padding, independent of the style;
- edges, paths, raw graphics: **geometric bounds** of what is drawn (`get-graphics-bbox`); text uses its typeset box;
- groups: the union of the members; empty groups and invisible drawables have empty bounds;
- stroke thickness is **never** included, so these are not painted bounds (`Bounds.inflate` can over-approximate them);
- raw graphics are measured by rendering them at the origin in question, so the function need not be
  translation-invariant; `Drawable.of-graphics-with-bounds` and `Drawable.with-bounds` supply bounds explicitly.

Positioning comes at two levels with the same semantics (both use `Bounds.align-offset` and
`Bounds.next-to-offset`):

- **Nodes:** `Node.shift dx dy n`, `Node.align anchor point n`, and `Node.next-to anchor gap reference n`
  return *translated nodes*: outline, content, reference point, bounds, border, and named anchors
  move together. Edges and point sources built from the result follow the new position, so use these
  whenever something must connect to the positioned node:

  ```
  let a = Node.rectangle (0cm, 0cm) 2cm 1cm in
  let b = Node.rectangle (0cm, 0cm) 2cm 1cm |> Node.next-to Anchor.east 1cm a in
  Edge.arrow [Edge.anchor a Anchor.east; Edge.anchor b Anchor.west]   %% connects the moved b
  ```

- **Drawables:** `Drawable.align` and `Drawable.next-to` position arbitrary drawables (groups, paths,
  raw graphics) by their bounds. They move only the rendering; a node wrapped in a drawable keeps
  its original anchors, so position nodes with the `Node` functions before wrapping them.

Callouts
--------

`Callout` draws speech bubbles: a content-sized rectangular or rounded body with a triangular pointer
towards a target, as **one closed contour** (no inner border where the pointer meets the body). A
completed callout is an ordinary `Node.t`. A complete document (compile it from the repository root):

```
@require: base/context
@require: gr
@require: stdja

@import: ../src/anchor
@import: ../src/style
@import: ../src/content
@import: ../src/node
@import: ../src/point-source
@import: ../src/callout
@import: ../src/edge
@import: ../src/drawable
@import: ../src/scene

let-inline ctx \annotated =
    let pad = Node.padding 2mm 1mm in
    let frame = Style.make (Some(0.5pt, Color.black)) (Some(Color.gray 0.92)) in
    let learner = Node.fit Node.rectangle pad (Content.of-inline ctx {Learner}) (1.2cm, 0.8cm) in
    %% A compositionally positioned node: its anchors follow it.
    let teacher = Node.fit Node.rectangle pad (Content.of-inline ctx {Teacher}) (0cm, 0cm)
        |> Node.next-to Anchor.east 2cm learner in
    %% 1. measure the content and build the body; 2. position the body;
    %% 3. resolve the target and build the unified outline.
    let note =
        Node.fit Node.rectangle pad (Content.of-inline (set-text-color Color.white ctx) {counterexample}) (0cm, 0cm)
            |> Node.next-to Anchor.north-east 6mm teacher
            |> Callout.make (Callout.rounded 1.5mm 3mm) (PointSource.anchor teacher Anchor.north-east |> PointSource.shift-y 0.5mm) in
    let drawables = [
        Drawable.of-node frame learner;
        Drawable.of-node frame teacher;
        Drawable.of-edge Style.default (Edge.arrow [Edge.anchor learner Anchor.east; Edge.anchor teacher Anchor.west]);
        Drawable.of-node (Style.make None (Some(Color.rgb 0.12 0.2 0.45))) note;
    ] in
    inline-graphics 9cm 2.2cm 0pt (Scene.render ctx drawables)
in

StdJa.document (| title = {SakZ}; author = {}; show-title = false; show-toc = false; |) '<
    +p { \annotated; }
>
```

### Construction order

A callout has two independent positions: its body and its target. Build it in this order:

1. measure the content and build the body as an ordinary node (`Node.fit Node.rectangle pad content c`);
2. position the body with `Node.shift`, `Node.align`, or `Node.next-to` (e.g. relative to the node it
   will point at);
3. `Callout.make shape target body` resolves the target (any `PointSource.t`: a point, an anchor of
   another, possibly positioned, node, or a shifted source) and replaces the body's outline by the
   body-and-pointer contour.

`Callout.fit shape padding content center target` does steps 1 and 3 at once for a body at a fixed
point. Only the bounding box and the content of the body are used; the corner radius comes from the
shape.

**Precondition:** the body's reference point (`Node.center`) must be the center of its bounding box
(within 0.001pt); `Callout.make` aborts with an error otherwise. This holds for the built-in shapes and
for `Node.fit` with `Node.rectangle` or `Node.rounded r` (the usual bodies), but not necessarily for
`Node.custom` nodes or custom `fit` shapes. Targets are resolved in the same local coordinates as the body, and the scene origin is
applied once, at rendering.

Translating a *completed* callout (`Node.shift`, `Node.align`, `Node.next-to`, or `Drawable` moves)
translates its whole geometry, pointer tip included. To keep the tip on its target, position the
body and call `Callout.make` afterwards.

### Shapes and pointer placement

```
Callout.rectangle base-width                      %% sharp corners
Callout.rounded radius base-width                 %% rounded corners
    |> Callout.on-side Callout.south              %% explicit side (default: automatic)
    |> Callout.at 0.3                             %% base midpoint at 30% of the side (default: automatic)
    |> Callout.with-separation 1mm                %% stop the tip 1mm short of the target
```

- **Automatic side:** the side through which the ray from the body center towards the target leaves
  the body box (ties go to north/south); if that side cannot carry the pointer (no straight part, or
  the target is not beyond it), the adjacent side towards the target on the other axis is used.
  An explicit side is never replaced. **Automatic position:** where the ray from the body center
  towards the target crosses the chosen side.
- **Explicit position** `at f`: the fraction `f` of the side, measured from its west end (north and
  south sides) or its south end (east and west sides). Combine with `on-side` for full control;
  pointers towards targets that are not in front of the base are oblique.
- The base lies on the **straight part** of the side, between the corner arcs. A base wider than that
  part is narrowed to it; then the base is moved along the side so that it does not overlap a corner.
- The tip is the target, or with `with-separation d` the point `d` short of it on the segment from
  the base midpoint (negative separations count as 0).

The pointer triangle lies strictly beyond its side line and the body on or behind it, so the contour
never intersects itself and contains no doubled-back or zero-length edges. **No pointer** is drawn,
and the outline is the plain body (identical to `Gr.rectangle` or `Gr.rectangle-round`), when:

- no side can carry the pointer: the target is not more than 0.001pt beyond the line of the explicit
  side or of both automatic candidates (in particular when it lies inside or on the body box, also in
  the corner squares outside a rounded corner), or the explicit side has no straight part (the round
  end of a pill);
- the base width after narrowing is at most 0.001pt (e.g. 0 or negative);
- the separation is not smaller than the distance from the base midpoint to the target, or leaves the
  tip at most 0.001pt beyond the side line;
- the body has zero width or height.

In these cases the pointer anchors below all denote the point of the body boundary towards the
target. Targets very close to the body give a flat pointer.

### Anchors and bounds

| Anchor | Meaning on a completed callout |
| --- | --- |
| `Anchor.center` | the body's reference point (the body center) |
| compass, `Anchor.direction` | on the **complete outline**; a ray from the center may cross a concave outline several times, and the **outermost** crossing is used. Compass anchors aim at the complete bounding box, so with a pointer reaching beyond the body's extent they can be oblique |
| `Anchor.relative` | on the complete bounding box |
| `Callout.tip`, `Callout.base` | the pointer tip and the midpoint of its base |
| `Callout.base-start`, `Callout.base-end` | the base ends, ordered like `Callout.at` |
| `Callout.body-center`, `Callout.body-north`, ..., `Callout.body-south-west` | the body alone, ignoring the pointer (on the rounded body boundary) |

The callout's bounding box (`Node.bounds`, and its layout bounds as a drawable) is the union of the
body box and the tip, which contains the whole outline; `Callout.body-bounds node` gives the body box
alone. Both follow translations. As elsewhere, stroke thickness is not included.

`Node.outline node` returns the outline paths of any node (for a callout, its single unified contour),
e.g. to draw the same contour again as a shadow or highlight without reconstructing the geometry, and
`Node.with-outline` replaces the outline and bounding box of a node while keeping its content.

Callouts support rectangular and rounded-rectangular bodies only.

Shadows
-------

`Shadow` draws hard shadows: an opaque copy of a closed region, translated by a fixed offset and
filled with one color. A shadow is an ordinary `Drawable.t`, drawn before the object that casts it.
A complete document (compile it from the repository root):

```
@require: base/context
@require: gr
@require: stdja

@import: ../src/anchor
@import: ../src/style
@import: ../src/content
@import: ../src/node
@import: ../src/point-source
@import: ../src/callout
@import: ../src/edge
@import: ../src/drawable
@import: ../src/shadow
@import: ../src/scene

let-inline ctx \annotated =
    let navy = Color.rgb 0.12 0.2 0.45 in
    let pad = Node.padding 2mm 1mm in
    let frame = Style.make (Some(0.5pt, navy)) (Some(Color.rgb 0.92 0.95 1.0)) in
    %% 1 mm to the right and 1 mm down, light gray.
    let shadow = Shadow.make 1mm (0pt -' 1mm) (Color.gray 0.7) in
    let model = Node.fit (Node.rounded 1mm) pad (Content.of-inline ctx {model}) (1.2cm, 0.8cm) in
    let system = Node.fit (Node.rounded 1mm) pad (Content.of-inline ctx {system}) (0cm, 0cm)
        |> Node.next-to Anchor.east 2cm model in
    let note =
        Node.fit Node.rectangle pad (Content.of-inline (set-text-color Color.white ctx) {checked against the system}) (0cm, 0cm)
            |> Node.next-to Anchor.north 6mm system
            |> Callout.make (Callout.rounded 1.5mm 3mm) (PointSource.anchor system Anchor.north) in
    let drawables = [
        Shadow.behind shadow frame model;
        Shadow.behind shadow frame system;
        Drawable.of-edge Style.default (Edge.arrow [Edge.anchor model Anchor.east; Edge.anchor system Anchor.west]);
        %% The shadow follows the complete contour of the callout, pointer included.
        Shadow.behind shadow (Style.make None (Some navy)) note;
    ] in
    inline-graphics 10cm 2.4cm 0pt (Scene.render ctx drawables)
in

StdJa.document (| title = {SakZ}; author = {}; show-title = false; show-toc = false; |) '<
    +p { \annotated; }
>
```

### API

```
Shadow.make dx dy color          %% offset in SakZ coordinates: +x right, +y up
Shadow.of-path shadow path       %% a closed path, in local coordinates
Shadow.of-node shadow node       %% every path of Node.outline node
Shadow.behind shadow style node  %% = Drawable.group [of-node shadow node; Drawable.of-node style node]
Shadow.offset shadow, Shadow.color shadow
```

- **Paths:** `of-path` translates the path with SATySFi's native path translation and fills it. It
  never reconstructs or expands the geometry, so concave and Bézier contours keep their exact shape,
  and compound paths (e.g. built with `Path.unite`) keep their fill semantics, holes included.
- **Nodes:** `of-node` reuses `Node.outline`, so the same code handles every shape: built-in nodes,
  custom nodes, and callouts (whose single contour includes the pointer). A node with several outline
  paths casts the shadow of each, filled path by path as in `Node.render`. Text and other content
  graphics cast no shadow, and the node's style is irrelevant. A node without outline paths (such as
  `Node.text-block`) casts an empty shadow: nothing is drawn and the bounds are empty.
- **Closed regions only:** shadows are fills. Open paths are closed implicitly (PDF semantics), and
  stroked edges, open curves, and text are not meant to cast shadows. The shadow covers the fill
  region of the outline; the foreground stroke is not included in it.

### Rendering order and composition

`Shadow.behind` is the common case: the shadow, then the node on top. Use `of-node` / `of-path`
separately to control the order, e.g. to draw all shadows of a scene first so that no shadow covers an
edge or a neighboring node:

```
List.concat [
    List.map (Shadow.of-node shadow) nodes;
    edges;
    List.map (Drawable.of-node style) nodes;
]
```

Shadows work with every `Drawable` operation (`group`, `shift`, `at`, `attach`, `align`, `next-to`)
and with `Scene.render`; the rendering origin and the shadow offset are each applied exactly once, so
moving a shadowed group keeps the shadow at its offset from the object.

### Bounds and anchors

- Shadows never change the node: `Node.bounds` and all anchors (including `Callout.tip`) stay those of
  the node itself.
- Shadows are purely graphical, so they have geometric bounds: the bounds of the translated paths
  (for `Shadow.of-node`, the union over the outline paths). For callouts and the built-in shapes this
  is the node's bounding box translated by the offset; for a custom node it follows the outline paths,
  not the declared bounding box. Geometric bounds rely on SATySFi's native bounding-box computation,
  which may underestimate the extent of certain Bézier curves (see Limitations; `Drawable.with-bounds`
  supplies exact ones).
- A group containing a node and its shadow (e.g. `Shadow.behind`) has the union of both as bounds, so
  `Drawable.align` and `Drawable.next-to` applied to it take the shadow into account. To position by
  the node alone, position the node first (`Node.next-to`, `Node.align`, ...) and add the shadow
  afterwards.

### Limitations

Shadows are opaque: no transparency, blur, or spread. A shadow covers whatever was drawn before it,
including other shadows, and the color is used as is (no blending with the background).

A shadow is drawn behind the node, not cut out of it: with a foreground style without fill (e.g.
`Style.stroke-only` or `Style.default`), the shadow shows through the node's interior. Give the node a
fill (e.g. white) to hide it.

Paths
-----

SakZ uses SATySFi's native `path` type directly, so paths are built with the
standard library (`gr`) and `satysfi-base` (`base/path`) and rendered with a `Style`:

```
let curve =
    Path.start (0cm, 0cm)
        |> Path.line-to (1cm, 0cm)
        |> Path.bezier-to (1.5cm, 1cm) (2.5cm, 1cm) (3cm, 0cm)
        |> Path.close-with-line in
[
    Drawable.of-path (Style.make (Some(1pt, Color.black)) (Some(Color.gray 0.9))) curve;
    Drawable.of-path Style.default (Gr.poly-line (0cm, 2cm) [(1cm, 3cm); (2cm, 2cm)]);
    Drawable.of-path (Style.fill-only Color.red) (Gr.polygon (4cm, 0cm) [(5cm, 0cm); (4.5cm, 1cm)]);
]
```

`Drawable.of-path` fills first (if the style has a fill) and then strokes (if it has a stroke).
Paths can be transformed before rendering with `Path.shift`, `Gr.rotate-path` (degrees),
`Gr.scale-path`, and `unite-path`; whole drawables can be moved with `Drawable.shift dx dy`.

Arrows
------

`Edge.arrow` and `Edge.double-arrow` keep their default open arrowhead
(`Arrowhead.default`, arms 3mm long at ±30°). Use the `-with` variants to choose a head:

```
Drawable.of-edge (Style.stroke-only 1pt Color.black)
    (Edge.arrow-with (Arrowhead.triangle 3mm 2mm) [Edge.anchor a Anchor.east; Edge.anchor b Anchor.west])

Drawable.of-edge Style.default
    (Edge.double-arrow-with (Arrowhead.vee 3mm 5mm) 0.6mm [Edge.point (0cm, 0cm); Edge.point (4cm, 0cm)])
```

`Arrowhead.vee length width` is an open V; `Arrowhead.triangle length width` is a filled triangle.
`length` is measured along the shaft and `width` across the base (a half-angle α corresponds to
`width = 2 · length · tan α`). The head takes its color and thickness from the edge's stroke style.

Before drawing, an edge adapts its head with `Arrowhead.fit`:

- the width is raised to at least `2 · |gap| + thickness` (`thickness` for an ordinary arrow), so that
  the shaft, including both lines of a double arrow, always ends inside the head;
- the head's full extent along the shaft (for a vee, including the mitre pull-back) is limited to
  the last segment, and the length is limited further if necessary so that the shaft keeps at
  least half of the last segment. The shaft's centre line therefore always ends on the last segment,
  oriented like the head. (For double arrows the offset lines can still overshoot at a bend next to
  a segment shorter than the gap; see *Edge cases and limitations*.)

The shaft stops inside a filled head, or where it meets the arms of a vee, so thick lines produce no
artifacts at the junction. A vee is pulled back so that the outer point of its mitred tip lands
exactly on the end point.

Block arrows
------------

A block arrow is a closed shape, not an edge:

```
%% shaft width, head width, head length, start, tip
Drawable.of-path (Style.make (Some(0.5pt, Color.black)) (Some(Color.gray 0.8)))
    (Shape.block-arrow 4mm 9mm 6mm (0cm, 0cm) (3cm, 1cm))
```

Fill and the optional outline come from the `Style`. Any orientation is supported.

Arbitrary SATySFi graphics
--------------------------

```
%% The function receives the absolute position of the local origin and must translate its output.
Drawable.of-graphics (fun origin -> [
    dashed-stroke 1pt (3pt, 2pt, 0pt) Color.black (Path.shift origin (Gr.circle (1cm, 1cm) 1cm));
])

%% Graphics already in local coordinates are translated for you.
Drawable.of-local-graphics [fill Color.red (Gr.circle (0cm, 0cm) 2mm)]
```

Both work with `Drawable.group`, `Drawable.attach`, and `Drawable.shift`.

Edge cases and limitations
--------------------------

- Edges remove consecutive duplicate points before computing any geometry. With fewer than two
  distinct points nothing is drawn.
- Negative arrowhead or block-arrow dimensions are clamped to 0; a head with zero length or width is
  not drawn. If the last segment is shorter than about the stroke thickness, the head shrinks to
  nothing. The sign of a double line's gap is irrelevant.
- `Shape.block-arrow` never produces zero-length or doubled-back outline edges: a head narrower than
  the shaft is widened to the shaft width (no shoulders), a head longer than the arrow leaves only the
  head, a zero head length gives a rectangle, a zero shaft width gives only the head, and coincident
  endpoints give an invisible single-point path.
- A path consisting of a single point (e.g. `Gr.poly-line p []`) draws nothing visible.
- Filling an open path closes it implicitly (PDF semantics).
- PDF viewers bevel mitre joins sharper than about 11.5° (vee heads with `width < length / 5`);
  such heads end slightly short of the end point.
- Double lines and double arrows join offset lines with mitred corners that are not clipped.
  If a segment next to a bend is shorter than about the gap (for a right angle; longer for sharper
  bends), the inner line doubles back past the end of that segment, and at the last segment of a
  double arrow it can extend past the tip. For example, `[(0, -10mm); (0, 0); (1mm, 0)]` with a 2mm
  gap puts the inner corner at x = 2mm. Keep segments next to bends longer than the gap.
  A robust offset-polyline construction is left for future work.
- Arrowheads are drawn only at the end of an edge. Paths and shapes have no anchors (wrap them in
  `Node.custom` to give them anchors).
- Geometric bounds rely on SATySFi's native bounding-box computation, which may underestimate the
  extent of certain Bézier curves (e.g. some curves whose extremes lie between their end points).
  Nodes (declared bounds), straight segments, text, circles, ellipses, and rounded rectangles are exact.
  Use `Drawable.with-bounds` to supply exact bounds for such curves.
- Positioning (`align`, `next-to`) is exact for translation-invariant drawables (all built-in ones);
  for a raw-graphics function that is not, the bounds measured at the current origin are used.
- Edges ignore the fill component of their style.
- Compatibility (node and positioning layer): existing functions keep their signatures. Edges now take
  `PointSource.t` values; the type name `Edge.point-source` no longer exists (SATySFi signatures cannot
  declare type aliases), which only affects explicit type annotations. `Node.text-block` renders exactly
  as before, but its anchors now come from the rendered text: its bounding box is the smallest box
  centered at the given point that contains the text (including depth), so edges attached to its
  north/south/east/west anchors end at the text's actual extent. `Anchor.fold` is deprecated; it
  only distinguishes the five original anchors.
- Compatibility (callouts): additions only: the `Callout` module, `Node.outline`, and `Node.with-outline`.
- Compatibility (shadows): additions only: the `Shadow` module.
- Compatibility (arrows): existing APIs are unchanged. The default open arrowhead is drawn as one joined stroke
  whose tip lands exactly on the end point; previously its mitre overshot the end point by the stroke
  thickness (0.5pt with `Style.default`). Repeated points in edges are now ignored instead of producing
  misplaced offset lines.

Tests
-----

`tests/geometry-test.saty` checks edge, arrowhead, block-arrow, and drawable geometry through bounding
boxes. Compiling it evaluates every check; a failure aborts with `geometry test failed: <name>`:

```
satysfi tests/geometry-test.saty
```

`tests/installed-package-test.saty` loads SakZ the way downstream documents do (`@require: sakz/...`),
so it needs the package to be installed first:

```
opam pin add "file://${PWD}"
satyrographos install -l sakz
satysfi tests/installed-package-test.saty
```

CI runs the tests and compiles every example with SATySFi 0.0.6 (the minimum supported version) and 0.0.11.

Examples
--------

See `examples/`. Compile one with `satysfi examples/path-demo.saty`.
