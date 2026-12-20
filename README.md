# Movie Analysis Dashboard (Power BI)

An interactive 3-page Power BI report that analyzes 4,803 movies (1916-2017) to find what drives successful movies. It covers ratings, budgets, revenue and ROI, and breaks the results down by genre, release year, production company, actor and director. The report is built on a star-style data model with 34 DAX measures and 4 calculated columns.

## Business Questions

1. How many movies were released over time, and how well did they perform financially?
2. Which genres bring in the most revenue, and which give the best return on investment (ROI)?
3. How do budget size and rating relate to a movie's success?
4. Which production companies, actors and directors appear most and earn the most?

## Dataset

| Item | Detail |
|---|---|
| Movies | 4,803 movies, released between 1916 and 2017 |
| Tables | `Movies`, `MovieGenres`, `MovieCast`, `MovieDirectors`, `MovieCompanies`, `Dim Calendar` |
| Genres / Directors | 20 genres, 2,578 directors |
| Key columns | budget, revenue, vote_average, vote_count, popularity, runtime, release_date, original_language, status |

## Data Model

`Movies` is the central table. `MovieGenres`, `MovieCast`, `MovieDirectors` and `MovieCompanies` each link to it on `MovieID = id` (many-to-one), and `Dim Calendar` links to it on `release_date = Date`.

![Data Model](images/04_data_model.png)

## Approach

1. **Cleaned and shaped the data in Power Query:** separated genres, cast, directors and production companies into their own tables.
2. **Built the data model:** connected the tables with relationships and added a calendar table.
3. **Created calculated columns:** Movie Performance, Rating Category, Budget Category and Release Decade.
4. **Wrote DAX measures:** KPIs, ROI, "Known" financial measures that ignore missing budget and revenue values, and genre, company, actor and director measures built with `CALCULATE` and `TREATAS`.
5. **Designed the report:** 3 pages with KPI cards, charts and slicers.

All measures are documented in [`dax_measures.md`](dax_measures.md).

## Report Pages

### 1. Movie Overview
KPI cards (Total Movies, Average Rating, Total Budget, Total Revenue, ROI %), movies and revenue by year, Movie Performance donut and movies by genre. Slicers: Year, Language, Status, Rating Category.

![Movie Overview](images/01_movie_overview.png)

### 2. Genre and Financial Analysis
Revenue by genre, ROI by genre, movies by genre and a donut of Budget Category against Movie Performance. Slicers: Genre, Year, Budget Category, Rating Category.

![Genre and Financial Analysis](images/02_genre_financial_analysis.png)

### 3. People and Production Analysis
Revenue and movie count by production company, and top actors and directors by number of movies. Slicers: Year, Company, Actor, Director.

![People and Production Analysis](images/03_people_production_analysis.png)

## Key Insights

- **Scale:** the 4,803 movies earned about 395B in total revenue against about 139.5B in total budget, an overall ROI of about 183%.
- **Release trend:** the 2000s are the biggest decade with 2,048 movies, followed by the 2010s with 1,446.
- **Movies are mostly profitable:** among movies with both budget and revenue recorded, about 75% were successful and about 25% were loss-making. 1,574 movies have missing figures and are labeled Unknown.
- **Ratings:** the average rating is 6.09 out of 10. 988 movies (about 21%) are High Rated (7 or above), and 528 are Low Rated (below 5).
- **Genres:** Drama (2,297 movies), Comedy (1,722), Thriller (1,274) and Action (1,154) are the most common.
- **Revenue by genre:** Adventure (about 164B) and Action (about 162B) earn the most, followed by Comedy and Drama.
- **ROI by genre:** Animation (about 243%), Family (about 226%) and Adventure (about 218%) give the best return on budget.
- **Studios:** Warner Bros. (about 48.8B), Universal Pictures (about 42.4B) and Paramount Pictures (about 40.5B) earn the most revenue.
- **Most active people:** Steven Spielberg (27 movies), Woody Allen (22) and Martin Scorsese (21) lead among directors. Samuel L. Jackson (67), Robert De Niro (57) and Bruce Willis (51) lead among actors.

## Tools and Skills Used

- Power BI Desktop
- Power Query (data cleaning and transformation)
- DAX (`CALCULATE`, `TREATAS`, `DIVIDE`, `DISTINCTCOUNT`, calculated columns)
- Data modeling (relationships, calendar table)
- Data visualization and dashboard design

## Repository Structure

```
.
|-- powerbi          (pbix file)
|-- README.md
|-- dax_measures.md
|-- .gitignore
|-- data/            (source data files)
`-- images/          (dashboard and data model screenshots)
```

## How to Use

1. Download `Movie_analysis.pbix`.
2. Open it in Power BI Desktop (free from Microsoft).
3. Use the slicers on each page to explore the data.

