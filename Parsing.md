# Parsing

> [!NOTE]
> **Status:** IMPLEMENTED

Parsing is the first stage of the HYWE compilation pipeline. It is responsible for reading the human-readable (or computationally generated) spatial string and converting it into a structured, machine-evaluable format. 

In the HYWE architecture, this parsing step is handled entirely by the **Lexel** (Lexical Element) module.

## The Role of the Lexel

The Lexel acts as the strict gateway to the permutation engine. It enforces the rules defined in the [[Grammar]] document.

When a syntax string like `(Q=VRCWEE/L=0) (1/100/Main) (1.1/30/SubRoom/3.0/B=1)` is submitted to the engine, the Lexel performs the following operations:

### 1. Tokenization
The Lexel breaks the continuous string into discrete parenthetical nodes, stripping away whitespace or commas. It then splits each node by the `/` delimiter into raw string [[Tokens]] (ID, Area, Label, etc.).

### 2. Validation and Type Casting
The Lexel checks the raw tokens against the expected types:
- **ID:** Must be a valid hierarchical dotted notation (e.g., `1.1`).
- **Area Weight:** Must be castable to a numeric float or integer.
- **Label:** Read as a string.
- **Sequence Operator ($Q$):** Must exactly match one of the 24 configurations defined in [[Hygrid]].

If any node is malformed (e.g., missing a required parameter), the Lexel throws a compilation error, halting the engine before any spatial logic is executed.

### 3. AST (Relational Tree) Construction
Once validated, the Lexel constructs an Abstract Syntax Tree (AST). It maps the flat array of nodes into a strict relational hierarchy based on the IDs.

For the example string above, the Lexel builds the following internal structure:
```text
Tree:
1 (ReqAreaWeight: 100, Extrusion: None)
â””â”€â”€ 1.1 (ReqAreaWeight: 30, Extrusion: 3.0)
Context: Q = VRCWEE, L = 0
```

## Handoff to the Next Layer

The resulting rooted relational tree produced by the parsing phase contains absolutely no geometric or coordinate data. It is a pure data structure representing *programmatic intent* and *relational constraints*.

Once the Lexel has successfully built this tree, it passes it down the pipeline to the Xyxel/Nexel constraint mapping modules, which begin the process of resolving this intent into physical space.




