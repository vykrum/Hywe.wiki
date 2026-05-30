# Interactive Boundary Editor: Contextual Background Maps

The **Interactive Boundary Editor** in HYWE allows you to define physical site boundaries, footprint constraints, and plot limits. To assist in the creation of accurate real-world layouts, HYWE offers **optional contextual background maps**.

## What is Map Context?
When sketching an irregular site boundary or setting up spatial parameters, you can toggle a background map layer. This provides a geographic underlay (like street, topographic, or satellite views) that visually guides your design footprint.

## Why Use It?
- **Real-world alignment:** Trace an existing site layout directly from a real map, ensuring your boundary closely mirrors real-world constraints.
- **Scale orientation:** Gives an immediate visual sense of scale and proportion while defining the boundary rules.
- **Zero Commitment:** The map strictly acts as a visual aid. HYWE remains fundamentally a topological engine, meaning the map provides *context*, but does not override your defined sequence logic or syntactical intent.

## How to use Contextual Maps
1. Open the **Interactive Boundary Editor**.
2. Locate the **Map Toggle** overlay and select your preferred map style (e.g., Street, Satellite).
3. Pan and zoom to your target site location.
4. Draw your boundary as usual, using the map as a trace-reference layer. 
5. When finished, the map data is safely decoupled, and only your drawn geometric constraint feeds into the **HYWE Syntax**.

> [!NOTE]
> **Maps are entirely optional.** You can always define boundaries on a blank canvas. HYWE’s core computation focuses entirely on the topological flow and the geometric limits you provide, regardless of the visual background map.
