# Chess: The Infinity preview reference

[Live preview](https://www.kieramoon.com/projects/chessinfinity/?preview=true) · [Preview project](https://github.com/KRMRGold/KMwebsite/blob/main/src/content/projects/chess-preview.md) · [Inspector component source](https://github.com/KRMRGold/KMwebsite/blob/main/src/components/DetailPagePreview.astro)

The website's Chess detail page provides an application-specific design playground with granular layout controls, live preview, reset and settings copy. It edits the surrounding website layout, not chess game state.

| Property group | Examples |
|---|---|
| Page and document | Width, gaps, padding, typography and line height |
| Previous and next cards | Dimensions, padding, corner radius and placement mode |
| Interactive version | Embedded panel width, height, padding and spacing |

Study how the existing controls could be represented as reusable property descriptors, including numeric ranges, units, enum choices, reset and export. Compare with the Library preview before generalizing the inspector contract.

Source inspected; live runtime not tested. This is a reference example, not an implemented UniAppInspector adapter. No external code copied.
