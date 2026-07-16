# The Latent Archive — GitHub Pages documentation

This folder is a starter website for the final project documentation.

## Included

- `index.html` — documentation page
- `styles.css` — responsive charcoal/cream visual design
- `assets/cfg-steps-grid.png` — completed CFG × steps atlas
- `assets/lora-weight-sweep.png` — completed LoRA-weight sweep
- placeholders for:
  - final interface screenshot
  - six 5×5 seed grids
  - final example generations
  - project links
  - author and semester
  - model URLs and licenses

## Edit first

Search the files for square-bracket placeholders:

- `[YOUR NAME]`
- `[SEMESTER / YEAR]`
- `[MODEL]`
- `[LORA + WEIGHT]`
- `[COLAB NOTEBOOK URL]`
- `[GITHUB REPOSITORY URL]`
- `[LIVE GRADIO URL]`
- `[PDF URL]`

## Add images

Place final images in the `assets` folder.

Suggested filenames:

```text
assets/
├── interface-final.png
├── cfg-steps-grid.png
├── lora-weight-sweep.png
├── sd15-without-lora.png
├── sd15-pomegranate-05.png
├── sd15-pomegranate-10.png
├── dreamshaper-without-lora.png
├── dreamshaper-pomegranate-05.png
├── dreamshaper-pomegranate-10.png
├── example-pomegranate.png
├── example-ocean.png
└── example-checkpoint-comparison.png
```

After adding the images, replace the corresponding placeholder `<div>` elements
inside `index.html` with `<img>` elements.

## Publish with GitHub Pages

1. Create a public GitHub repository.
2. Upload `index.html`, `styles.css` and the `assets` folder to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`.
6. Save and wait for the public URL to appear.

## PDF export

Open the published page in a browser and use **Print → Save as PDF**.
The CSS includes a print layout.

## Final checks

- Fresh Colab runtime installs, loads and launches from top to bottom.
- Safety checker is enabled in the public app.

- Delete README
- Model and LoRA credits include creators, links and licenses.
- Every example image includes complete settings.
- The six seed grids and written observations are added.
- Live demo links are tested before the presentation.
