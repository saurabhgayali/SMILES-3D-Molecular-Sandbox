# SMILES 3D Molecular Sandbox

An interactive, client-side 3D molecular visualization tool built as a single HTML file. Enter any SMILES string to fetch and render a fully relaxed 3D conformer, then export it in multiple formats.

## Features

- **SMILES input** — Paste any valid SMILES string and generate an interactive 3D model
- **Preset compounds** — One-click loading for Water, Ethanol, Benzene, Aspirin, Caffeine, Glucose, Menthol, Capsaicin, and TNT
- **4 visualization styles**
  - Ball & Stick
  - Spacefill (CPK)
  - Glass Surface
  - Sticks
- **Hydrogen toggle** — Show or hide hydrogen atoms
- **Auto-rotate** — Continuous orbit animation with toggle
- **CPK atom color legend** — Dynamic legend showing elements present in the current molecule
- **Compound data panel** — Displays common name, molecular formula, weight, PubChem CID, and IUPAC name
- **File import** — Drag & drop or browse to load `.SDF` or `.PDB` coordinate files
- **Export formats**
  - `.GLB` — Binary glTF 3D model
  - `.PDB` — Protein Data Bank coordinate format
  - `.SDF` — Structure Data File format

## How It Works

1. A SMILES string is submitted to the **PubChem PUG-REST API** to fetch molecular properties and a pre-computed 3D conformer (SDF format).
2. If PubChem fails, a fallback request is made to the **NIH Chemical Identifier Resolver (CIR/Cactus)**.
3. The SDF or PDB data is parsed client-side to extract 3D atomic coordinates and bond records.
4. If no bond records exist, bonds are inferred using covalent radius distance heuristics.
5. **Three.js (r128)** renders the molecule using `MeshPhysicalMaterial` with shadow mapping, orbit controls, and ambient/directional lighting.

## Tech Stack

| Library | Version | Purpose |
|---|---|---|
| [Three.js](https://threejs.org/) | r128 | 3D WebGL rendering |
| Three.js OrbitControls | r128 | Mouse/touch orbit, zoom, pan |
| Three.js GLTFExporter | r128 | GLB export |
| [Tailwind CSS](https://tailwindcss.com/) | CDN | UI styling |
| [Font Awesome](https://fontawesome.com/) | 6.4.0 | Icons |
| [Inter](https://fonts.google.com/specimen/Inter) | Google Fonts | Typography |
| PubChem PUG-REST | — | 3D conformer & property data |
| NIH CIR (Cactus) | — | Fallback conformer resolver |

## Usage

No build step or server required. Open `index.html` directly in any modern browser.

```
open index.html
```

Requires an internet connection for:
- CDN-hosted libraries (Three.js, Tailwind, Font Awesome)
- PubChem / NIH API calls to fetch 3D conformer data

## Supported Elements

CPK color scheme with covalent and van der Waals radii defined for: H, C, N, O, F, Cl, Br, I, P, S, Fe, Na, K, and a generic fallback for all other elements.

## Export Notes

- **GLB**: Materials are converted to `MeshStandardMaterial` for maximum compatibility with external 3D tools (Blender, Unity, etc.)
- **PDB**: Exports `HETATM` records with `CONECT` bond entries
- **SDF**: Re-exports the original SDF text fetched from PubChem, or generates one from local atom/bond data for uploaded files
