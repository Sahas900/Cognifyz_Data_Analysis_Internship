# Restaurant analysis | Cognifyz Technologies

**Data Analysis Intern · November–December 2026 · 8 tasks**

I used Python to explore 9,551 restaurant listings. My main question was whether restaurants offering online delivery also had higher ratings. Among rated listings, the average was **3.38 with delivery** and **3.47 without**. The 0.09-point gap alone cannot establish whether delivery affects ratings. A useful next step would be to compare restaurants within the same city and price range.

## Explore the notebooks

[Level 1 · Restaurant offerings](Cognifyz_Level_1.ipynb) uses pandas and Matplotlib to compare cuisines, cities, prices and delivery.

| Task | Finding |
| --- | --- |
| Top cuisines | 3,960 restaurants served North Indian food (41.46%). Each restaurant can count toward several cuisines. |
| City analysis | New Delhi had 5,473 listings. City averages can be sensitive to small sample sizes. |
| Price ranges | 7,557 restaurants fell in the two lowest price bands, about 79% of listings. |
| Online delivery | 2,451 restaurants offered delivery (25.66%). |

[Level 2 · Ratings and locations](Cognifyz_Level_2.ipynb) explores ratings, cuisine combinations, geographic clusters and likely chains.

| Task | Finding |
| --- | --- |
| Ratings | 4,388 restaurants scored above 3 and up to 4 out of 5. |
| Cuisine combinations | Chinese and North Indian was the most frequent exact combination, with 616 listings after standardizing the order. |
| Geography | Of 9,054 mapped listings, 5,240 were in New Delhi. The map excludes 497 coordinate pairs at (0, 0). |
| Chains | Cafe Coffee Day had 83 distinct locations. Repeated names suggest a chain but do not confirm common ownership. |

I excluded 2,148 unrated listings from rating comparisons. The geographic concentration of the sample limits how far these findings generalize.

## Run locally

Use Python 3 and an authorized copy of the original internship dataset. The CSV and assignment PDF are excluded from this repository.

1. Place `Dataset.csv` beside the two notebooks.
2. Open a terminal in this folder and run the commands below.
3. Open either notebook in JupyterLab and run its cells in order. Run Level 2 to generate the interactive Folium map. Map tiles require internet access.

```bash
python -m pip install -r requirements.txt
python -m jupyterlab
```

The notebooks include saved charts and summaries. Raw data previews and the interactive map are generated locally.
