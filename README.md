# Learning Catalogs

A collection of curated, structured training catalogs from technology providers. The project aims to make official learning resources easier to browse, compare, organize, and archive as PDF catalogs.

## Providers

| Provider | Official source | Project status |
|---|---|---|
| [Google Skills](<Google Skills/>) | [Google Skills](https://www.skills.google/) | Catalog extraction and PDF-rendering workflow under development |
| [NVIDIA Deep Learning Institute](<NVIDIA Deep Learning Institute/>) | [NVIDIA Training](https://www.nvidia.com/en-us/training/) | Official catalog source acquired; processing pending |
| [Microsoft Learn](<Microsoft Learn/>) | [Microsoft Learn](https://learn.microsoft.com/en-us/training/) and [AI Skills Navigator](https://aiskillsnavigator.microsoft.com/) | Research pending |

## Project goals

- Collect and preserve provider-published catalog sources.
- Extract training information into structured data.
- Normalize titles, descriptions, formats, duration, and categories where available.
- Recreate provider catalog layouts in HTML/CSS for readable PDF output.
- Review generated PDFs for content completeness, layout, readability, and pagination.
- Keep the process repeatable and document source links and limitations.

## Catalog production pipeline

```text
Official Source
    -> Extraction
    -> Structured Dataset
    -> Normalization & Classification
    -> HTML/CSS Rendering
    -> PDF Generation
    -> Quality Review
```

## Repository structure

```text
LearningCatalogs/
├── Google Skills/
│   ├── sources/       # Source material and source notes
│   └── pdf/           # Reviewed PDF catalogs
├── Microsoft Learn/
│   ├── sources/
│   └── pdf/
├── NVIDIA Deep Learning Institute/
│   ├── sources/
│   └── pdf/
├── assets/            # Shared visual assets
├── docs/              # Methodology and project documentation
├── scripts/           # Extraction and rendering utilities
└── README.md
```

Each provider has its own folder, named after the provider. To add a new one, create a folder with its official name containing a `README.md`, `sources/` and `pdf/`, then add it to the table above.

## Status

- [x] Repository initialized
- [x] Google Skills source and initial extraction/rendering workflow explored
- [x] NVIDIA DLI official catalog source obtained (October 2026, 23 pages)
- [ ] Finalize and publish Google Skills catalog
- [ ] Process and publish NVIDIA DLI catalog
- [ ] Research and catalog Microsoft Learn resources
- [ ] Develop reusable extraction and PDF-generation scripts
- [ ] Document methodology and quality checks

## Sources and disclaimer

Catalogs are based on information published by their respective providers. Training availability, duration, format, prerequisites, and pricing can change; always verify details on the official provider website.

This is an independent project and is not affiliated with, endorsed by, or sponsored by Google, NVIDIA, Microsoft, or other providers. All trademarks and brand assets belong to their respective owners.
