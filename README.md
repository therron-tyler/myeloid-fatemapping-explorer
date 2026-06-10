# Myeloid Fate-Mapping Reporter Explorer

**An interactive R Shiny app for exploring fluorescent reporter levels and gene
expression across myeloid populations in genetic fate-mapping mouse models.**

This app turns a set of pre-rendered single-cell figures (violin plots, model
schematics, color keys) into a point-and-click browser. A user picks a mouse
fate-mapping model and a cell compartment (monocytes/macrophages, macrophage
subsets, or peripheral blood) and the app lays out the matching reporter-level
and gene-expression panels with schematics, arrows, legends, and citations.

---

## App structure

```mermaid
flowchart LR
    U[User] --> S[Select mouse model<br/>selectInput]
    S --> R{Reactive render}
    R --> T1[Tab: Monocytes / Macrophages]
    R --> T2[Tab: Macrophage Subsets]
    R --> T3[Tab: Peripheral Blood]
    T1 --> P[Schematic + reporter violins<br/>+ gene-expression panels<br/>+ color keys + arrows]
    T2 --> P
    T3 --> P
    P --> C[Citations]
```

- **UI** (`fluidPage`): title bar, a model selector, and a `tabsetPanel` with three
  cell-compartment tabs. Custom CSS locks font sizes and makes images scale
  responsively (`clamp()`), so the layout holds up across screen sizes.
- **Server**: renders the model schematic, stitches together the relevant image
  panels per tab (`renderUI` / `renderImage`), and places directional arrows,
  violin-plot legends, blood panels, and citation blocks reactively based on the
  selected model.

## Repository layout

```
FateMapping_Macrophages_v1/
├── app.R              # the full Shiny app (UI + server)
├── myeloid_models/    # per-model schematic images (A.png … T.png)
├── genes/             # per-gene expression panel images
├── Color_Keys/        # reporter / population color-key images
├── horz_arrow/        # horizontal flow-arrow assets
├── vert_arrow/        # vertical flow-arrow assets
├── www/               # static web assets served by Shiny
└── rsconnect/         # shinyapps.io / Connect deployment metadata
```

## Running locally

```r
# from inside FateMapping_Macrophages_v1/
shiny::runApp("app.R")
```

The app accepts uploads up to 1 GB (`options(shiny.maxRequestSize = 1000 * 1024^2)`)
and uses `future` for non-blocking work and `webshot` for static image export.

### Dependencies

```r
install.packages(c("shiny", "shiny.fluent", "dplyr", "tidyr", "ggplot2",
                   "plotly", "readr", "htmlwidgets", "webshot", "future", "DT"))
webshot::install_phantomjs()   # required by webshot for image export
```

## Deployment

`rsconnect/` holds deployment metadata for shinyapps.io / Posit Connect. Deploy with:

```r
rsconnect::deployApp(appDir = ".", appName = "myeloid-fate-mapping")
```

## Notes

- This is a **figure-presentation** app: the heavy single-cell analysis happens
  upstream, and the images in `myeloid_models/`, `genes/`, and `Color_Keys/` are
  the rendered outputs it displays. To add a model, drop its assets into those
  folders and extend the model list / tab logic in `app.R`.
