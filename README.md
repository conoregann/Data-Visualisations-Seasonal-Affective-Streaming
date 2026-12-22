# Seasonal Affective Streaming

Does the music people stream change with the seasons? This Quarto and R report compares Spotify Top 200 tracks from 2021 to 2022 across Northern and Southern Hemisphere countries.

**[Read the report](https://conoregann.github.io/Data-Visualisations-Seasonal-Affective-Streaming/)**

The main finding: culture sets each country's baseline mood, while geography appears to shape the size and timing of its seasonal swing.

## Method

- Track data is summarised by country and week, weighted by streams.
- Christmas and New Year are removed, so holiday music doesn't distort winter.
- Mood is measured with Spotify's valence, energy and acousticness scores.
- Charts include heatmaps, an interactive time series, a summer and winter comparison, a map and a latitude regression.

## Reproduce

1. Install R and [Quarto](https://quarto.org), then the packages:

   ```r
   install.packages(c("tidyverse", "lubridate", "hexbin", "plotly", "crosstalk",
     "htmltools", "ggrepel", "sf", "rnaturalearth", "rnaturalearthdata"))
   ```

2. Add the dataset as described in [Data](Data/README.md). It is too large to commit.
3. Render the report:

   ```sh
   quarto render seasonal-affective-streaming.qmd
   ```

## Files

| File | Purpose |
| --- | --- |
| `seasonal-affective-streaming.qmd` | Analysis and text. Edit this one |
| `seasonal-affective-streaming.html` | Rendered report, committed for GitHub Pages |
| `index.html` | Redirects to the report |

[Security](SECURITY.md) · [MIT licence](LICENSE), which covers the code and text but not the Spotify data
