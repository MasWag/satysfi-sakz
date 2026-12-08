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
The shaft is shortened so that it ends inside a filled head (or meets the arms of a vee for double
arrows), which avoids artifacts at the junction for thick lines.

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

- An arrowhead points away from the last point that differs from the tip; if all points of an arrow
  coincide, no head is drawn. If the last segment is shorter than the shaft retreat, the shaft ends at
  the previous point and the head keeps its full size.
- Negative arrowhead or block-arrow dimensions are clamped to 0; a head with zero length or width is not drawn.
- `Shape.block-arrow` widens a head narrower than the shaft to the shaft width, shortens a head longer
  than the arrow to the arrow length, and yields an invisible degenerate path for coincident endpoints.
- A path consisting of a single point (e.g. `Gr.poly-line p []`) draws nothing visible.
- Filling an open path closes it implicitly (PDF semantics).
- Arrowheads are drawn only at the end of an edge. Paths and shapes have no anchors.
- Edges ignore the fill component of their style.
- Compatibility: existing APIs are unchanged. The default open arrowhead is now drawn as a single
  joined stroke instead of two separate lines, so its tip is slightly sharper for thick lines.

Examples
--------

See `examples/`. Compile one with `satysfi examples/path-demo.saty`.
