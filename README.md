# Netflix Content Analysis Dashboard | Power BI

## Project overview

An interactive Microsoft Power BI dashboard built to explore Netflix movies and TV shows using IMDb-related measures. The analysis focuses on title rankings, release-year patterns, IMDb scores and votes, runtime, and age-certification categories.

## Dataset

* Source file: `Dataset/Netflix.xlsx`
* Records: 5,283
* Fields used in the analysis include content type, title, release year, age certification, runtime, IMDb score, and IMDb votes.

## Tools and techniques

* Microsoft Power BI Desktop
* Power Query for data preparation
* DAX / calculated columns
* Interactive content-type and release-year slicers
* Charts and visual comparisons for trends and category analysis

## Data preparation and modelling

1. Imported the Netflix dataset into Power Query.
2. Removed the `Index ID` column because it was not required for the analysis.
3. Created a calculated column named `ScoreRating`:

   `ScoreRating = \\\[IMDb\\\_score] \\\* \\\[IMDb\\\_votes]`

   This is a custom vote-weighted ranking score used for the relevant title comparison. It is not an official IMDb rating and should not be interpreted as one. Because it multiplies score by vote count, titles with more votes can receive larger values.

## Dashboard analysis

The dashboard supports analysis of:

* Movies and TV shows by content type
* Release-year trends
* IMDb score and vote patterns
* Runtime patterns over time
* Age-certification categories and IMDb scores
* Title rankings using IMDb score and the custom `ScoreRating` measure

## Business questions and findings

The following questions were explored in the project. Findings below reflect the answers recorded during the analysis.

### Content popularity and rankings

1. **What are the top five movies and TV shows overall in the last 50 years?**

   * Movies: Inception, Forrest Gump, Django Unchained, Saving Private Ryan, and Taxi Driver.
   * TV shows: Breaking Bad, Stranger Things, The Walking Dead, Black Mirror, and House of Cards.
2. **Which movie in the Netflix dataset has the highest average runtime?**

   * No Longer Kids.
3. **For movies, which year has the highest average IMDb score and which year has the highest total IMDb votes?**

   * Highest average IMDb score: 1985.
   * Highest total IMDb votes: 2017.
4. **Which is the best movie/show in the R age-certification category using IMDb score multiplied by IMDb votes?**

   * Django Unchained, based on the project's custom `ScoreRating` calculation.

### Release trends and IMDb performance

5. **How did the number of movies in the dataset change across the last 50 years?**

   * The analysis observed more movie releases after 2010.
6. **How did the average IMDb score vary across the last 50 years?**

   * The analysis observed a declining trend in average IMDb scores.
7. **Have IMDb votes increased over the last 50 years?**

   * The analysis observed an increase in voting activity.
8. **How did average runtime change over the last 50 years?**

   * The analysis observed a reduction in average runtime over time.
9. **What percentage of total movies does release year 2019 contribute?**

   * 14% (rounded to zero decimal places).

### Runtime and age-certification analysis

10. **What is the year with the highest average runtime?**

    * 
    1963. 
11. **Which age certifications have the best ratings by content type?**

    * Movies: PG-13, NC-17, and G.
    * TV shows: TV-14, TV-MA, and TV-PG.
12. **What is the average runtime for TV-14 shows?**

    * 41.18 minutes.
13. **How many PG-13 movies released after 2000 have an IMDb score of at least 8?**

    * 17 movies

&#x20;

14. **Which certification among G, NC-17, PG, and PG-13 experienced the steepest decline in title counts over the years?**

    * PG-13.
15. **Which age-certification category contributes the least to total titles?**

    * NC-17.

## Key observations

* The dataset shows more movie releases and greater IMDb voting activity after 2010.
* Average IMDb scores and average runtime show declining patterns over the period analysed.
* Release year 2019 accounts for 14% of the movies in the dataset, rounded to a whole percentage.
* The average runtime for TV-14 shows is 41.18 minutes.
* NC-17 is the least represented age-certification category in the dataset.

**Interpretation note:** The observed increase in releases/votes and the decline in average IMDb scores occur together in this dataset. This analysis does not establish that increased voting caused the decline in scores.

## Repository structure

```text
Netflix-PowerBI-Analysis/

├── Dashboard/

│   └── Netflix-project.pbix

├── Dataset/

│   └── Netflix.xlsx

├── Screenshots/

│   └── Netflix\_Dashboard.png

└── README.md```

## How to view the project

1. Download or clone this repository.
2. Open `Dashboard/Netflix-project.pbix` in Power BI Desktop.
3. If Power BI prompts for the source file, point it to `Dataset/Netflix.xlsx`.
4. Use the report slicers to explore content type and release-year ranges.

## Learning outcomes

* Practised importing and preparing data with Power Query.
* Used a calculated column to create a custom ranking score.
* Explored content, rating, voting, runtime, and certification patterns.
* Practised translating analytical questions into dashboard visuals and findings.



\## Dashboard Preview



!\[Netflix Power BI Dashboard](Screenshots/Netflix\_Dashboard.png)

