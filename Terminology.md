> [!NOTE]
> **Status:** IMPLEMENTED

This page provides brief definitions for evolving terminology within HYWE.

---

## Hygrid

The discrete spatial computational substrate of HYWE: a higher-level spatial abstraction defined around an underlying integer lattice with relational semantics, occupancy states, directional sequence operators, and parity constraints to instantiate pre-geometric architectural configurations. (Distinct from the raw coordinate representation). See [[Hygrid]] for a detailed explanation.

---

## Lexel

The parsing layer responsible for interpreting relational syntax and architectural programming structures.

---

## Hexel

The fundamental, indivisible atomic spatial unit of the HYWE universe, anchoring the system to an integer grid.

---

## Coxel

A formal aggregation of connected Hexels logically grouped around a root Base Hexel, constructed sequentially by a fixed topological operator.

---

## Goxel

The geometry layer responsible for generating **Hygrid-specific geometry**, deterministic boundary evaluation, island resolution, and polygon processing for planar configuration.

---

## Xyxel

The planar spatial configuration layer responsible for 2D organizational interpretation.

---

## Nexel

The nesting layer responsible for resolving internal spatial recursion and sub-configurations (*a Xyxel within a Xyxel*).

---

## Zaxel

The volumetric stacking layer responsible for vertical spatial aggregation and massing (*a Xyxel above a Xyxel*).

---

## Hynteract

The data ingestion and dataset structuring framework supporting the capture, pairing, and organization of architectural intent, HYWE Syntax, and deterministic spatial configurations.

---

## Relational Types

To accurately reason about spatial architecture, HYWE formally distinguishes between different types of relationships:

* **Adjacency ($A \sim B$)**: A physically neighboring relationship between two discrete units (e.g., shared boundaries).
* **Connectivity ($A \leftrightarrow B$)**: A traversable relationship between spaces (e.g., doors, corridors). Adjacency does not imply connectivity.
* **Flow ($A \xrightarrow{w} B$)**: A directed or weighted movement relationship (e.g., expected circulation patterns).
* **Visibility ($A \rightleftharpoons B$)**: A perceptual relationship (e.g., lines of sight between rooms).
* **Containment ($A \subset B$)**: A parent/child spatial relationship (handled via Nexel).
* **Hierarchy ($A < B$)**: A programmatic or organizational relationship (handled via Lexel).
