# Structure

Flat root layout. No subdirectories for assets.

```
Project-Website-Ririn/
├── index.html                    # entire site, single file
├── Character Illustration.png
├── Human Illustration.png
├── Birthday Illustration.png
├── Lomba Character Design.png
├── SPILL Pin Design.png
├── Illustrasi Tugas Poster.png
├── README.md
└── .kiro/
    └── steering/
```

## Rules

- All images sit at root, same level as `index.html`
- `<img src="Filename.png">` — no path prefix needed
- New images go to root, not subfolders, unless structure is intentionally refactored
- Content order in `index.html` follows section list: Who's Ririn → Biodata → Content Focus → Original Characters → Mini Gallery
