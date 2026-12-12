Q/LAB — Static Quantum Computer Website

PROJECT CONTENTS
- index.html: Complete website (HTML, CSS, JavaScript)
- assets/models/quantum_computer_v4.glb: Assembled quantum computer
- assets/models/quantum_computer_v4_exploded.glb: Exploded quantum computer

RUN LOCALLY (NO NODE.JS OR NPM)
1. Extract this folder.
2. Open a terminal in the quantum-website folder.
3. Run:
   py -m http.server 8000
   (On macOS/Linux, use: python3 -m http.server 8000)
4. Open http://localhost:8000 in your browser.

NOTES
- The page loads Three.js from a CDN, so an internet connection is required.
- Keep both GLB files in assets/models/ with their exact filenames.
- Do not open index.html directly with file://; use the local HTTP server above.
