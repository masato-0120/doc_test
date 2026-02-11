# Projects Folder Structure

This directory contains individual training development projects. Each project follows a standardized folder structure corresponding to the production workflow defined in `workflows/production_flow.md`.

## Standard Folder Structure

For each project, the following subdirectories are used:

- `01_planning/`: Planning documents, including background, objectives, and target audience.
- `02_pre_design/`: High-level design, including chapter structure and learning goals (ADDIE/ARCS).
- `03_detailed_design/`: Detailed outlines at the section and slide level. (File per chapter: `chXX_outlines.md`)
- `04_text_content/`: Actual text content for slides (bullet points, summary lines). (File per chapter: `chXX_texts.md`)
- `05_layout_spec/`: Visual layout specifications and diagram designs. (File per chapter: `chXX_specs.md`)
- `06_svg/`: Generated SVG files ready for PowerPoint integration. (File per slide: `chXX_sYY.svg`)

## Design Constraints
- **Volume**: Each chapter should consist of 10 to 20 slides.
- **Granularity**:
    - Step 04 and 05: One file per chapter.
    - Step 06: One file per slide (SVG).

## How to use

1. Create a new directory under `projects/` with a descriptive name (e.g., `2023_ai_literacy_basics`).
2. Initialize the standard subdirectories.
3. Follow the production workflow step-by-step, storing outputs in the respective folders.
