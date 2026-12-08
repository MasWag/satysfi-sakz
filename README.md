SakZ
====

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

SakZ is a vector drawing library for SATySFi.

Core Concepts
-------------

- `Point`: utility helpers for shifting points in the shared coordinate space.
- `Node`: geometric primitives such as rectangles, circles, and text blocks.
- `Edge`: connectors built from points or node anchors, including lines, arrows, double lines, and double arrows.
- `Drawable`: a styled node, edge, path, raw SATySFi graphics, attachment, or group placed in a shared coordinate space.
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
- Arrowheads are drawn only at the end of an edge. Paths and shapes have no anchors.
- Edges ignore the fill component of their style.
- Compatibility: existing APIs are unchanged. The default open arrowhead is drawn as one joined stroke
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
Note that SATySFi 0.0.6 rejects `(` and `)` inside math; use `\paren{...}` instead.

Examples
--------

See `examples/`. Compile one with `satysfi examples/path-demo.saty`.
