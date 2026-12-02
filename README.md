# Learning Catalogs

Curated, structured training catalogs from Google Skills, Microsoft Learn, and NVIDIA Deep Learning Institute, built to make official learning resources easier to browse, compare, organize, and archive as PDFs.

## Providers

| Provider | Official source | Status |
|---|---|---|
| [Google Skills](<Google Skills/>) | [skills.google](https://www.skills.google/) | Extraction and PDF-rendering workflow under development |
| [Microsoft Learn](<Microsoft Learn/>) | [Microsoft Learn](https://learn.microsoft.com/en-us/training/), [AI Skills Navigator](https://aiskillsnavigator.microsoft.com/) | Research pending |
| [NVIDIA Deep Learning Institute](<NVIDIA Deep Learning Institute/>) | [NVIDIA Training](https://www.nvidia.com/en-us/training/) | Official catalog source acquired, processing pending |

## Repository structure

```text
LearningCatalogs/
├── Google Skills/
├── Microsoft Learn/
├── NVIDIA Deep Learning Institute/
│   ├── README.md      # Official source, status and notes
│   ├── sources/       # Original source material
│   └── pdf/           # Reviewed PDF catalogs
├── assets/            # Shared visual assets
├── docs/              # Methodology and project documentation
└── scripts/           # Extraction and rendering utilities
```

All provider folders follow the layout shown for NVIDIA Deep Learning Institute.

## How catalogs are produced

```text
Official Source -> Extraction -> Structured Dataset -> Normalization & Classification
    -> HTML/CSS Rendering -> PDF Generation -> Quality Review
```

- Preserve provider-published sources and document their links and limitations.
- Extract and normalize titles, descriptions, formats, duration, and categories where available.
- Recreate catalog layouts in HTML/CSS for readable PDF output.
- Review every PDF for completeness, layout, readability, and pagination.
- Keep the process repeatable.

See [docs/methodology.md](docs/methodology.md) for the full workflow.

## Roadmap

- [x] Initialize the repository
- [x] Explore the Google Skills source and initial extraction/rendering workflow
- [x] Obtain the official NVIDIA DLI catalog (October 2026, 23 pages)
- [ ] Finalize and publish the Google Skills catalog
- [ ] Process and publish the NVIDIA DLI catalog
- [ ] Research and catalog Microsoft Learn resources
- [ ] Develop reusable extraction and PDF-generation scripts
- [ ] Complete the methodology and quality check documentation

## Adding a provider

1. Create a folder using the provider's official name.
2. Add a `README.md`, `sources/`, and `pdf/` inside it.
3. List it in the [Providers](#providers) table.

## Disclaimer

Catalogs are based on information published by their respective providers. Training availability, duration, format, prerequisites, and pricing can change, so always verify details on the official provider website.

This is an independent project, not affiliated with, endorsed by, or sponsored by Google, NVIDIA, Microsoft, or other providers. All trademarks and brand assets belong to their respective owners.
