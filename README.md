# Arid Zone Monitoring — Interactive Web Application

<!-- badges: start -->
<!-- badges: end -->

The **Arid Zone Monitoring** project brought together decades of track-based wildlife survey data collected by Indigenous ranger groups, land councils, researchers, NGOs, and government agencies across Australia's arid and semi-arid zones as part of the National Environmental Science Programme (NESP) Threatened Species Recovery Hub (Project 3.2.5). It .

This website is designed to communicate project outputs in plain language with visual summaries, interactive maps, and photography for a broad audience.

> **Live website:** [aridzonemonitoring.org.au](aridzonemonitoring.org.au)
> **Project page:** [NESP Threatened Species Recovery Hub — Arid Zone Monitoring](https://www.nespthreatenedspecies.edu.au/projects/arid-zone-monitoring-surveys-for-vertebrates-across-arid-and-semi-arid-zones)

---

## Repository Structure

```text
.
├── app.R                      # Main Shiny app (UI and server)
├── 1_functions.R              # Custom helper functions
├── 2_setup_and_data.R         # Package loading and dataset preparation
├── 3_optional_edits.R         # Optional text that may change in the future
├── 4_objects_and_code.R       # Static map objects, palettes, and shared objects
├── 5_text.R                   # Plain-language narrative text blocks
├── 6_plots_and_aesthetics.R   # Static plots and custom CSS styling
└── www/
    ├── data/                  # The AZM dataset, not publically available and not on github
    ├── images/                # Banners, landscape/portrait photos, figures, and partner logos
    └── species/               # Species-specific factsheet assets
        └── {Common Name}/
            ├── main_image/
            ├── detection/
            ├── SDM/
            ├── signs/
            ├── similar_species/
            └── factsheet/
```

---

## Data & Image Permissions

The images, species records, and Indigenous language names presented in this application were shared with permission by data providers, Indigenous ranger groups, photographers, and partner organisations. Do not use photographs or underlying data without permission.

---

## Citation

If you use outputs from the Arid Zone Monitoring project or this website, please cite [Legge et al. (2024)](https://doi.org/10.1071/WR24070) and/or relevant species profiles available on the [NESP TSR Hub project page](https://www.nespthreatenedspecies.edu.au/projects/arid-zone-monitoring-surveys-for-vertebrates-across-arid-and-semi-arid-zones).
