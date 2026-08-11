SakZ
====

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

SakZ is a vector drawing library for SATySFi.

Core Concepts
-------------

- `Point`: utility helpers for shifting points in the shared coordinate space.
- `Node`: geometric primitives such as rectangles, circles, and text blocks.
- `Edge`: connectors built from points or node anchors, including lines, arrows, double lines, and double arrows.
- `Drawable`: a styled node, edge, attachment, or group placed in a shared coordinate space.
- `Scene`: the whole 2D drawing, represented as a list of drawables rendered together from one origin.
