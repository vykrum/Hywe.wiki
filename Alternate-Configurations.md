# Sequence and Orientation

> [!NOTE]
> **Status:** IMPLEMENTED

HYWE supports directional sequencing systems that influence how relational structures propagate spatially.

These sequencing modes affect:

- adjacency order
- organizational flow
- directional growth
- branching logic

---

## Example Modes

### VRCWEE

- Vertical Orientation
- Clockwise Sequencing
- Starting Direction: East

---

### HRCCSS

- Horizontal Orientation
- Counter-Clockwise Sequencing
- Starting Direction: South

---

## Sequence Philosophy

The sequence system allows the same relational hierarchy to generate alternate organizational outcomes through deterministic directional interpretation.

Rather than producing randomness, sequence variation explores structured organizational alternatives.

---

## Reference Table

Sequence | Description
--- | ---
VRCWEE | Orientation: Vertical Sequence: Clockwise Start: East
VRCWSE | Orientation: Vertical Sequence: Clockwise Start: South-East
VRCWSW | Orientation: Vertical Sequence: Clockwise Start: South-West
VRCWWW | Orientation: Vertical Sequence: Clockwise Start: West
VRCWNW | Orientation: Vertical Sequence: Clockwise Start: North-West
VRCWNE | Orientation: Vertical Sequence: Clockwise Start: North-East
HRCWNN | Orientation: Horizontal Sequence: Clockwise Start: North
HRCWNE | Orientation: Horizontal Sequence: Clockwise Start: North-East
HRCWSE | Orientation: Horizontal Sequence: Clockwise Start: South-East
HRCWSS | Orientation: Horizontal Sequence: Clockwise Start: South
HRCWSW | Orientation: Horizontal Sequence: Clockwise Start: South-West
HRCWNW | Orientation: Horizontal Sequence: Clockwise Start: North-West
VRCCEE | Orientation: Vertical Sequence: Counter-Clockwise Start: East
VRCCSE | Orientation: Vertical Sequence: Counter-Clockwise Start: South-East
VRCCSW | Orientation: Vertical Sequence: Counter-Clockwise Start: South-West
VRCCWW | Orientation: Vertical Sequence: Counter-Clockwise Start: West
VRCCNW | Orientation: Vertical Sequence: Counter-Clockwise Start: North-West
VRCCNE | Orientation: Vertical Sequence: Counter-Clockwise Start: North-East
HRCCNN | Orientation: Horizontal Sequence: Counter-Clockwise Start: North
HRCCNE | Orientation: Horizontal Sequence: Counter-Clockwise Start: North-East
HRCCSE | Orientation: Horizontal Sequence: Counter-Clockwise Start: South-East
HRCCSS | Orientation: Horizontal Sequence: Counter-Clockwise Start: South
HRCCSW | Orientation: Horizontal Sequence: Counter-Clockwise Start: South-West
HRCCNW | Orientation: Horizontal Sequence: Counter-Clockwise Start: North-West

Index | Start Zone | Description
--- | --- | ---
0 | NW | Top-Left
1 | NN | Top-Middle
2 | NE | Top-Right
3 | EE | Right-Middle
4 | SE | Bottom-Right
5 | SS | Bottom-Middle
6 | SW | Bottom-Left
7 | WW | Left-Middle

# Alternate Configurations

> [!NOTE]
> **Status:** IMPLEMENTED

HYWE does not use randomized algorithms or stochastic solvers to generate variations of a floorplan. Instead, the engine relies on a strict topological permutation sweep consisting of **24 Sequence Operators**.

By passing the exact same architectural program (Lexel tree) through each of the 24 operators, the engine computes **up to 24 distinct** deterministic topological configurations, depending on the complexity of the input program.

> [!NOTE]
> The performance and behavioral characteristics of these operators (such as expected Compactness and Adjacency Satisfaction against canonical topologies) are continuously evaluated and tracked by the `BenchmarkTests` suite.

## The Formal Operator Set ($S$)

A Sequence Operator ($Q$) defines how adjacent spaces (Hexels and Coxels) wrap and cluster around their parent base point.

The complete finite set of sequence operators ($S$) is defined as a Cartesian product of three discrete parameters:

$$S = O \times R \times D$$

Where:
- **$O$ (Orientation)** $= \{V, H\}$ (Vertical or Horizontal grid alignment)
- **$R$ (Rotation)** $= \{CW, CCW\}$ (Clockwise or Counter-Clockwise wrapping)
- **$D$ (Directional Start)** $= \{D_1, D_2, D_3, D_4, D_5, D_6\}$ (The six available docking faces on the base Hexagon)

*Symmetry Note*: There are eight possible starting zones globally (`NW, NN, NE, EE, SE, SS, SW, WW`). However, the system relies on two orientation-specific subsets to define the six available docking faces ($D$) for a given orientation. Vertical orientations use `{EE, SE, SW, WW, NW, NE}`, while Horizontal orientations use `{NN, NE, SE, SS, SW, NW}`.

Therefore, the total cardinality of the operator space is:
$$|S| = 2 \times 2 \times 6 = 24$$

Any valid sequence operator $Q \in S$ is represented in the syntax by a 6-character code (e.g., `VRCWEE`), strictly enforcing one of these 24 possible topological routing behaviors.

### Operator Semantics

Functionally, each operator $Q$ acts as a pure transformation dictating the ordered traversal of adjacent discrete nodes. 
Conceptually:
$$Q: (BaseCoordinate, OccupiedSet, Orientation) \rightarrow OrderedCandidates$$

When evaluating a new child space against a parent, the operator $Q$ defines:
1. **Starting coordinate**: The initial preferred docking face on the parent grid.
2. **Traversal direction**: The strict wrapping rule (CW or CCW) for iterating through available neighbors.
3. **Collision behavior**: If the candidate coordinate is in the `OccupiedSet`, $Q$ advances to the next face in the ordered sequence.

### 1. Orientation (V or H)
Determines the primary orientation of the underlying grid.
- **V (Vertical):** Hexagons are oriented with flat tops and bottoms.
- **H (Horizontal):** Hexagons are oriented with pointy tops and bottoms.

### 2. Rotation (RCW or RCC)
Determines the direction in which child spaces wrap around the parent space.
- **RCW:** Rotate Clockwise.
- **RCC:** Rotate Counter-Clockwise.

### 3. Start Point (2 characters)
Determines the first coordinate where a child space attempts to dock to the parent space.
- **Vertical Starts:** `EE` (East), `SE` (SouthEast), `SW` (SouthWest), `WW` (West), `NW` (NorthWest), `NE` (NorthEast).
- **Horizontal Starts:** `NN` (North), `NE` (NorthEast), `SE` (SouthEast), `SS` (South), `SW` (SouthWest), `NW` (NorthWest).

---

## The 24 Operators

Below are all 24 sequence operators used by the HYWE engine during a permutation sweep.

### Vertical Configurations

| Operator | Orientation | Rotation | Start Point | Expected Topological Effect |
| :--- | :--- | :--- | :--- | :--- |
| `VRCWEE` | Vertical | Clockwise | East | Starts right, wraps downwards. |
| `VRCCEE` | Vertical | Counter-Clockwise | East | Starts right, wraps upwards. |
| `VRCWSE` | Vertical | Clockwise | South-East | Starts bottom-right, wraps left. |
| `VRCCSE` | Vertical | Counter-Clockwise | South-East | Starts bottom-right, wraps up. |
| `VRCWSW` | Vertical | Clockwise | South-West | Starts bottom-left, wraps up. |
| `VRCCSW` | Vertical | Counter-Clockwise | South-West | Starts bottom-left, wraps right. |
| `VRCWWW` | Vertical | Clockwise | West | Starts left, wraps upwards. |
| `VRCCWW` | Vertical | Counter-Clockwise | West | Starts left, wraps downwards. |
| `VRCWNW` | Vertical | Clockwise | North-West | Starts top-left, wraps right. |
| `VRCCNW` | Vertical | Counter-Clockwise | North-West | Starts top-left, wraps down. |
| `VRCWNE` | Vertical | Clockwise | North-East | Starts top-right, wraps down. |
| `VRCCNE` | Vertical | Counter-Clockwise | North-East | Starts top-right, wraps left. |

### Horizontal Configurations

| Operator | Orientation | Rotation | Start Point | Expected Topological Effect |
| :--- | :--- | :--- | :--- | :--- |
| `HRCWNN` | Horizontal | Clockwise | North | Starts top, wraps right. |
| `HRCCNN` | Horizontal | Counter-Clockwise | North | Starts top, wraps left. |
| `HRCWNE` | Horizontal | Clockwise | North-East | Starts top-right, wraps down. |
| `HRCCNE` | Horizontal | Counter-Clockwise | North-East | Starts top-right, wraps up/left. |
| `HRCWSE` | Horizontal | Clockwise | South-East | Starts bottom-right, wraps left. |
| `HRCCSE` | Horizontal | Counter-Clockwise | South-East | Starts bottom-right, wraps up. |
| `HRCWSS` | Horizontal | Clockwise | South | Starts bottom, wraps left. |
| `HRCCSS` | Horizontal | Counter-Clockwise | South | Starts bottom, wraps right. |
| `HRCWSW` | Horizontal | Clockwise | South-West | Starts bottom-left, wraps up. |
| `HRCCSW` | Horizontal | Counter-Clockwise | South-West | Starts bottom-left, wraps right/down. |
| `HRCWNW` | Horizontal | Clockwise | North-West | Starts top-left, wraps right. |
| `HRCCNW` | Horizontal | Counter-Clockwise | North-West | Starts top-left, wraps down. |

---

## Example: Topological Permutation

Imagine a simple program: A central `Living Room` with two children: a `Kitchen` and a `Dining Room`.

- **Under `VRCWEE`**: The Kitchen will dock to the East (right) of the Living Room. The sequence dictates Clockwise wrapping, so the next available space (the Dining Room) will attempt to dock to the South-East or South (below the Kitchen).
- **Under `VRCCEE`**: The Kitchen still docks to the East. But the sequence is Counter-Clockwise, so the Dining Room wraps to the North-East or North (above the Kitchen).
- **Under `VRCWWW`**: The Kitchen docks to the West (left).

By instantly recalculating the layout using all 24 sequences (as seen in the [[Batch]] tab), the engine evaluates the program under all 24 deterministic sequence operators, producing up to 24 configurations; duplicate topologies are possible. This ensures a comprehensive, mathematically rigorous exploration of topological possibilities without resorting to random genetic algorithms.




