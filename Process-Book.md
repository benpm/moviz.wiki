# Process Book
Benjamin Mastripolito, Alper Sahistan

Repository: [https://github.com/benpm/moviz](https://github.com/benpm/moviz)

Live web app: [https://benpm.github.io/moviz](https://benpm.github.io/moviz)

## Overview and Motivation
> *Provide an overview of the project goals and the motivation for it. Consider that this will be read by people who did not see your project proposal.*

We like stories that individual movies tell, but we also think movies collectively tell us stories. Visualizing the movie data, such as budget, rating, release date, oscar, and genre, can show us interesting information about individual movies, trends, industry direction, and much more. We also want a practical tool that we can use to look up movies to decide what to watch that day.

We think that rather than letting user search through uninteresting visualizations, we could tell several interesting stories we pre-defined while giving room to explore meaningfully. Therefore we decided to lead user through curated three different views which can be switched between.

## Related Work
> *Anything that inspired you, such as a paper, a web site, visualizations we discussed in class, etc.*

We were inspired by many different film visualizations that we've seen, such as [Movie Colors](https://happycoding.io/gallery/movie-colors/index), as well as visualization techniques we were introduced to in different forms in class, such as heatmaps and stacked area charts.

## Questions
> *What questions are you trying to answer? How did these questions evolve over the course of the project? What new questions did you consider in the course of your analysis?*

There are multiple things we are trying to convey through our visualization:
- What film genres compose oscar nominations and winners over its history?
- How can we display film data for both film discovery and for learning interesting trends from film history?
- How has the market share of various film studios changed over history?
- What benefit is gained to a film’s popularity, commercial success, and rating by having a larger budget?
- How have different measures of success, measured together, changed for films over the decades?
- What relationship do measures of financial success and measures of popularity share among films over the years?

## Data
> *Source, scraping method, cleanup, etc.*

There are three data sets that we are using as our raw data sources:
- https://www.imdb.com/interfaces/
- https://www.kaggle.com/datasets/danielgrijalvas/movies
- https://www.kaggle.com/datasets/stefanoleone992/rotten-tomatoes-movies-and-critic-reviews-dataset

All data processing is done in [/data_processing](https://github.com/benpm/moviz/tree/main/data_processing) using pandas. These are the operations that are performed on the data:
- Remove all rows from the main movie dataset without corresponding rotten tomatoes scores
- Remove all rows without one or more of the following fields: `"released", "budget", "gross", "score", "year", "genre", "company"`
- Remove all duplicates of name and year
- Determine the oscar status of each film in the remaining table and assign that to a new field
- Count oscar nominations for each film and add it to a new field


## Exploratory Data Analysis
> *What visualizations did you use to initially look at your data? What insights did you gain? How did these insights inform your design?*

The scatterplot view is the first thing we used to look at the data. We realized that the distribution of scores between IMDb, rotten tomatoes tomatometer and rotten tomatoes audience are very different. Tomatometer is extremely uniform.

We also noticed irregularities in the budget data. As shown below there is some aggressive rounding of film budget:
![](2022-11-10-10-06-56.png)

## Design Evolution
> *What are the different visualizations you considered? Justify the design decisions you made using the perceptual and design principles you learned in the course. Did you deviate from your proposal?*

### Sketches
![](./imgs/-000.png)
![](./imgs/-001.png)
![](./imgs/-002.png)
![](./imgs/-003.png)
![](./imgs/-004.png)
![](./imgs/-005.png)
![](./imgs/-006.png)
![](./imgs/-007.png)

We initially started with a rectangular heatmap design, but later decided that a hexagonal design would be more interesting.

### Scatterplot
The largest divergence from our original designs was the scatterplot. In the images above, we show the scatterplot as a typical dots-on-a-plane plot. After our discussion with our assigned TA, we decided that the high degree of overlapping was undesirable, so we decided to attempt a semantic zooming approach. We achieved this by coalescing dense regions of circles into larger circles when the user is more zoomed out:
![](2022-11-22-23-38-37.png)

We decided to pre-compute the entirety of the grouped scatterplot out of fear of performance issues. We achieved this by writing a Python script that loaded all the data and performed one physics simulation per zoom level per combination of axes, then saved everything out to a CSV.


## Implementation
> *Describe the intent and functionality of the interactive visualizations you implemented. Provide clear and well-referenced images showing the key design and interaction elements.*

### Scatterplot
The intent of the scatterplot is to visualize the distribution of films on various axes such as budget, profit, various ratings, release date, etc. The scatterplot is navigable through the use of zooming and panning. Users can also hover over data points to get detailed information on individual films, which makes it a good tool for discovering films, especially outliers.

The second iteration of the scatterplot involved collapsing dense regions of data points (circles) into larger circles as part of a semantic-zooming scheme.

### Heatmap
The heatmap is intended to give a more density-focused view on similar axes to the scatterplot. This allows the user to get a more high-level description of the distribution of films on several different metrics.

### Production Company Market Share
...

### Oscars Genre Distribution
...


## Evaluation
> *What did you learn about the data by using your visualizations? How did you answer your questions? How well does your visualization work, and how could you further improve it?*

### Scatterplot
We learned a huge amount about our data through the scatterplot view, including but not limited to:
- Our data set has only approximate figures for budget and profit, rounding off many digits of accuracy
- The Rotten Tomatoes "Tomatometer" metric is significantly more well-distributed than the other ratings metrics, IMDb score and Rotten Tomatoes audience score.
- There are some very poorly rated films nominated for the Oscars.