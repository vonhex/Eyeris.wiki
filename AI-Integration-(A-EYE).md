# AI Integration (A-EYE)

Eyeris is built to work seamlessly with [A-EYE](https://github.com/SpaceinvaderOne/a-eye).

## How it Works
1. **A-EYE** runs independently and scans your NAS.
2. It generates AI descriptions, tags, and categories.
3. It writes this data into `.xmp` sidecar files (e.g., `myphoto.jpg.xmp`).
4. **Eyeris** detects these sidecars during its regular scan and ingests the data into its database.

## Setup
No special configuration is required in Eyeris. Simply ensure that A-EYE is configured to write sidecars to the same NAS shares that Eyeris is scanning.

## Benefits
- **Semantic Search**: Find photos by describing them (e.g., "sunset over mountains").
- **Auto-Categorization**: Photos are grouped into AI-defined categories like "Portrait", "Landscape", or "Event".
- **Zero Effort**: Once A-EYE is running, your Eyeris catalog becomes "intelligent" automatically.
