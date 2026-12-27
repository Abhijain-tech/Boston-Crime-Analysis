# Boston Crime Analysis & Geospatial Clustering

## Project Overview
This project analyzes Boston crime incident records to identify temporal patterns, frequently reported offense descriptions, and geographical concentrations using Python and Machine Learning.

The project includes data cleaning, exploratory data analysis, time-based analysis, K-Means clustering, and interactive geographical visualization.

## Live Interactive Map

Explore the interactive Boston Crime Map, featuring five K-Means geographical clusters, incident markers, cluster centres, and a crime density heatmap.

**[View Interactive Boston Crime Map](https://abhijain-tech.github.io/Boston-Crime-Analysis/)**

## Objectives
- Analyze yearly, monthly, daily, and district-wise incident patterns.
- Identify frequently reported offense descriptions.
- Compare daytime and nighttime incident records.
- Apply K-Means clustering to geographical coordinates.
- Visualize geographical clusters using an interactive map.

## Dataset Information
The original Boston crime dataset is included in the repository.

The following processed datasets are not included because they are generated during the execution of the project notebooks:

- `cleaned_boston_crime_2023.csv`
- `boston_crime_geospatial_ready.csv`
- `boston_crime_clustered.csv`

These files are excluded to avoid storing duplicate and intermediate datasets in the repository.

**Note:** Run the notebooks sequentially to generate the required processed datasets before executing the later analysis and visualization notebooks.


## Technologies Used
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Folium
- Jupyter Notebook

## Project Structure
```text
Boston_Crime_Analysis/
├── dataset/
├── notebooks/
├── reports/
├── visualizations/
├── maps/
├── .gitignore
└── README.md
```

## Notebook Details
1. Data Understanding
2. Data Cleaning & Preprocessing
3. Exploratory Data Analysis
4. Time-Based Analysis
5. Geospatial Clustering using K-Means
6. Interactive Crime Map using Folium

## Key Results
- Total records analyzed: 319,409
- Records with valid geographical coordinates: 294,252
- Geographical clusters identified: 5
- Silhouette Score: 0.4378
- Daytime records: 186,851
- Nighttime records: 132,558

## Important Notes
- The dataset covers January 2023 through December 16, 2026.
- December 2026 is a partial month.
- Geographical clusters indicate spatial concentrations of reported records, not confirmed unsafe areas.
- Individual markers and heatmap use sampled records.
- OpenStreetMap background tiles may be unavailable due to access restrictions.

## Output
The interactive map is saved as:
`maps/boston_crime_clusters_map.html`

## Disclaimer
This project is intended for educational and analytical purposes. Findings should not be interpreted as official crime-risk assessments.