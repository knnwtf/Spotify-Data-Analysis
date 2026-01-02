# Exploring Spotify Data

**Author:** Khoi-Nguyen Nguyen  
**Date:** August 2025

## Project Overview

This project involves an Exploratory Data Analysis (EDA) of top Spotify songs. The primary motivation behind this analysis was to **identify the key characteristics of a "hit" song** to inform the production of a new music album.

By analyzing technical audio features (like BPM, danceability, and energy) of chart-topping tracks, this project aims to answer the question: **"What should I include in my songs to make them trendy and reachable?"**

## The Dataset

The project utilizes the `spotify_top_music.csv` dataset, which contains statistics for top songs. Key features analyzed include:

-   **bpm:** Beats per minute (Tempo).
-   **nrgy:** Energy (The intensity and activity of the track).
-   **dnce:** Danceability (How suitable the track is for dancing).
-   **val:** Valence (The musical positiveness/mood).
-   **dur:** Duration of the song.
-   **pop:** Popularity score.

## Technologies Used

-   **Language:** R
-   **IDE:** RStudio
-   **Key Libraries:**
    -   `tidyverse` (dplyr, ggplot2, tidyr) for data manipulation and visualization.
    -   `reshape2` for correlation heatmaps.
    -   `gridExtra` for arranging multiple plots.

## Key Findings & Album Recommendations

Based on the correlation analysis and data visualizations:

1.  **Danceability is Critical:** There is a consistent positive correlation between `dnce` scores and popularity. Songs that are "groovier" tend to perform better.
2.  **Tempo is Flexible:** The analysis showed negligible correlation between BPM and popularity. A hit song can be written at any tempo, provided it maintains a good groove.
3.  **Energy $\neq$ Popularity:** High energy does not guarantee a hit. The data suggests that lower-energy tracks can be just as successful.
4.  **Duration:** Extremely short songs are less common among top hits; standard radio duration is preferred.

## How to Run

1.  Clone this repository.
2.  Open `exploringSpotifyData.Rmd` in RStudio.
3.  Ensure the `spotify_top_music.csv` file is in the same directory.
4.  Click **"Knit"** to generate the full HTML report with plots and analysis.

## Future Developments

-   Expand the dataset to include more recent years (2020-2025) to capture modern streaming trends.
-   Perform text analysis on song lyrics to identify catchy keywords or themes.
-   Build a predictive model to score new demos before release.
