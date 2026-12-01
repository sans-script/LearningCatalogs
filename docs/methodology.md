# Catalog Production Methodology

## Workflow

1. **Source acquisition** — obtain the official catalog or capture the provider's catalog page. Record its title, URL, retrieval date, and version/date if stated.
2. **Extraction** — extract text, metadata, links, and visual assets. Prefer source HTML where it preserves structured fields and assets; use PDF extraction when PDF is the source.
3. **Structured data** — convert entries into a consistent dataset while retaining provider-specific fields and source references.
4. **Normalization** — normalize titles, descriptions, categories, duration, learning format, prerequisites, and links only where the source supports those values. Do not infer missing information.
5. **Rendering** — create a print-oriented HTML/CSS layout that preserves readability and clearly distinguishes individual course entries.
6. **PDF generation** — export the catalog to a single PDF where practical.
7. **Quality review** — verify completeness, links, page breaks, clipping, card/background styling, typography, icons/assets, and metadata.

## Source and version notes

Each catalog should document the official source, the date it was accessed or captured, any source version/date, and known limitations. Provider catalogs may change over time.

## Accuracy principles

- Keep provider wording where appropriate and avoid inventing course details.
- Clearly mark missing or unavailable fields rather than guessing.
- Preserve source URLs for verification.
- Distinguish official source material from project-generated layouts and datasets.
