# Engineering Tolerances Guide

## What Is a Tolerance?

A tolerance is the allowed variation from a nominal dimension.

Example:

| Dimension | Meaning |
|---|---|
| `50.00 ±0.10 mm` | Part can be between `49.90 mm` and `50.10 mm`. |
| `Ø10.00 +0.05 / -0.00 mm` | Hole or shaft can be between `10.00 mm` and `10.05 mm`. |
| `100.0 ±0.5 mm` | Part can be between `99.5 mm` and `100.5 mm`. |

Tolerances should be based on **function**, not just what looks neat on a drawing.

---

## Why Tolerances Matter

| Reason | Description |
|---|---|
| Fit | Controls whether parts slide, press, locate, or clamp together. |
| Assembly | Prevents parts from binding or being too loose. |
| Manufacturing cost | Tighter tolerances usually cost more. |
| Repeatability | Ensures replacement parts still fit. |
| Performance | Affects alignment, sealing, motion, and wear. |
| Inspection | Defines what is acceptable or rejected. |

---

## Basic Tolerance Types

| Type | Example | Description |
|---|---|---|
| Bilateral tolerance | `50.00 ±0.10` | Variation is allowed equally above and below nominal. |
| Unilateral tolerance | `50.00 +0.10 / -0.00` | Variation is allowed in one direction only. |
| Limit dimension | `49.90 / 50.10` | Upper and lower limits are shown directly. |
| General tolerance | `Unless stated: ±0.2 mm` | Default tolerance applied to dimensions without specific tolerances. |
| Geometric tolerance | Flatness, position, parallelism | Controls form, orientation, and location, not just size. |

---

## General Tolerance Table

Use general tolerances for non-critical dimensions.

| Dimension Type | Typical General Tolerance | Notes |
|---|---:|---|
| Machined part, non-critical | `±0.1 to ±0.2 mm` | Common for general CNC machined parts. |
| Machined part, critical feature | `±0.01 to ±0.05 mm` | Use only where function requires it. |
| Laser cut / waterjet profile | `±0.1 to ±0.5 mm` | Depends on material thickness and process. |
| Sheet metal folded part | `±0.5 to ±1.0 mm` | Bend accuracy depends on tooling and material. |
| Welded fabrication | `±1 to ±3 mm` | Welding distortion often dominates. |
| 3D printed FDM part | `±0.2 to ±0.5 mm` | Depends on printer, material, and orientation. |
| 3D printed resin part | `±0.05 to ±0.2 mm` | Better detail, but shrinkage still matters. |
| Structural frame / aluminium profile | `±0.5 to ±2 mm` | Depends on cutting and assembly method. |

---

## Rule of Thumb

| Situation | Suggested Approach |
|---|---|
| Feature does not affect function | Use general tolerance. |
| Part needs to locate accurately | Use tighter tolerance on locating features only. |
| Part needs clearance | Tolerance both parts so worst-case clearance still works. |
| Part needs press fit | Control hole and shaft carefully. |
| Part is welded | Avoid tight tolerances across welded geometry. |
| Part is adjustable | Use slots, shims, or adjustment screws instead of tight fabrication tolerances. |

---

## Common Fits

| Fit Type | Description | Example Use |
|---|---|---|
| Clearance fit | Parts always have a gap. | Shaft sliding through a hole. |
| Transition fit | Parts may have slight clearance or slight interference. | Accurate location with light assembly force. |
| Interference fit | Parts always overlap. | Press-fit bearing, dowel, or bush. |
| Running fit | Controlled clearance for motion. | Rotating shaft in a bush. |
| Locational fit | Accurate position with minimal movement. | Dowel pin locating plates. |

---

## Clearance Fit Calculation

Clearance fit means the smallest hole is still larger than the largest shaft.

```text
Minimum clearance = Minimum hole size - Maximum shaft size