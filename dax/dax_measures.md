# DAX Measures and Calculated Columns

All DAX used in `Movie_analysis.pbix`: 34 measures and 4 calculated columns.

**Model tables:** `Movies`, `MovieGenres`, `MovieCast`, `MovieDirectors`, `MovieCompanies`, `Dim Calendar`

## Contents

- [1. Core KPIs](#1-core-kpis)
- [2. Financial Measures](#2-financial-measures)
- [3. Runtime and Rating Measures](#3-runtime-and-rating-measures)
- [4. Genre Measures](#4-genre-measures)
- [5. Production Company Measures](#5-production-company-measures)
- [6. Cast and Director Measures](#6-cast-and-director-measures)
- [7. Calculated Columns](#7-calculated-columns)

## 1. Core KPIs

**Total Movies** (`Movies` table): number of unique movies.
```dax
Total Movies = DISTINCTCOUNT(Movies[id])
```

**Movies Released** (`Movies` table): same count, used where the label "Released" reads better.
```dax
Movies Released = DISTINCTCOUNT(Movies[id])
```

**Average Rating**: average user rating (0 to 10).
```dax
Average Rating = AVERAGE(Movies[vote_average])
```

**Average Popularity**
```dax
Average Popularity = AVERAGE(Movies[popularity])
```

**Total Votes**
```dax
Total Votes = SUM(Movies[vote_count])
```

**High Rated Movies**: movies with a rating of 7 or above.
```dax
High Rated Movies =
CALCULATE(
    DISTINCTCOUNT(Movies[id]),
    Movies[vote_average] >= 7
)
```

## 2. Financial Measures

**Total Revenue**
```dax
Total Revenue = SUM(Movies[revenue])
```

**Total Budget**
```dax
Total Budget = SUM(Movies[budget])
```

**Total Profit**
```dax
Total Profit = [Total Revenue] - [Total Budget]
```

**ROI %**: profit as a share of budget across all movies.
```dax
ROI % =
DIVIDE(
    [Total Profit],
    [Total Budget]
)
```

**Average Revenue**
```dax
Average Revenue = AVERAGE(Movies[revenue])
```

**Average Budget**
```dax
Average Budget = AVERAGE(Movies[budget])
```

### "Known" measures

Many movies have a budget or revenue of 0 (missing data). The "Known" measures filter these out so that ROI is not distorted.

**Total Revenue (Known)**
```dax
Total Revenue (Known) =
CALCULATE(
    SUM(Movies[revenue]),
    Movies[budget] > 10000000,
    Movies[revenue] > 1000000
)
```

**Total Budget (Known)**
```dax
Total Budget (Known) =
CALCULATE(
    SUM(Movies[budget]),
    Movies[budget] > 1000000,
    Movies[revenue] > 1000000
)
```

**Total Profit (Known)**
```dax
Total Profit (Known) = [Total Revenue (Known)] - [Total Budget (Known)]
```

**ROI % (Known)**
```dax
ROI % (Known) =
DIVIDE(
    [Total Profit (Known)],
    [Total Budget (Known)]
)
```

## 3. Runtime and Rating Measures

**Average Runtime**: in minutes.
```dax
Average Runtime = AVERAGE(Movies[runtime])
```

**Longest Runtime**
```dax
Longest Runtime = MAX(Movies[runtime])
```

**Shortest Runtime**
```dax
Shortest Runtime = MIN(Movies[runtime])
```

## 4. Genre Measures

These measures use `TREATAS` to pass the movies of the selected genre to the `Movies` table.

**Total Genres** (`MovieGenres` table)
```dax
Total Genres = DISTINCTCOUNT(MovieGenres[Genre])
```

**Movies by Genre**
```dax
Movies by Genre = DISTINCTCOUNT(MovieGenres[MovieID])
```

**Revenue by Genre**
```dax
Revenue by Genre =
CALCULATE(
    SUM(Movies[revenue]),
    Movies[budget] > 100,
    Movies[revenue] > 100,
    TREATAS(
        VALUES(MovieGenres[MovieID]),
        Movies[id]
    )
)
```

**Average Rating by Genre**
```dax
Average Rating by Genre =
CALCULATE(
    [Average Rating],
    TREATAS(
        VALUES(MovieGenres[MovieID]),
        Movies[id]
    )
)
```

**ROI by Genre**
```dax
ROI by Genre =
CALCULATE(
    [ROI % (Known)],
    TREATAS(
        VALUES(MovieGenres[MovieID]),
        Movies[id]
    )
)
```

## 5. Production Company Measures

**Total Production Companies** (`MovieCompanies` table)
```dax
Total Production Companies = DISTINCTCOUNT(MovieCompanies[CompanyID])
```

**Movies by Company**
```dax
Movies by Company = DISTINCTCOUNT(MovieCompanies[MovieID])
```

**Revenue by Company**
```dax
Revenue by Company =
CALCULATE(
    SUM(Movies[revenue]),
    Movies[budget] > 100,
    Movies[revenue] > 100,
    TREATAS(
        VALUES(MovieCompanies[MovieID]),
        Movies[id]
    )
)
```

## 6. Cast and Director Measures

**Total Actors** (`MovieCast` table)
```dax
Total Actors = DISTINCTCOUNT(MovieCast[ActorID])
```

**Total Cast Records**
```dax
Total Cast Records = COUNTROWS(MovieCast)
```

**Movies by Actor**
```dax
Movies by Actor = DISTINCTCOUNT(MovieCast[MovieID])
```

**Average Actor Movie Rating**
```dax
Average Actor Movie Rating =
CALCULATE(
    [Average Rating],
    TREATAS(
        VALUES(MovieCast[MovieID]),
        Movies[id]
    )
)
```

**Total Directors** (`MovieDirectors` table)
```dax
Total Directors = DISTINCTCOUNT(MovieDirectors[DirectorID])
```

**Movies by Director**
```dax
Movies by Director = DISTINCTCOUNT(MovieDirectors[MovieID])
```

**Average Director Rating**
```dax
Average Director Rating =
CALCULATE(
    [Average Rating],
    TREATAS(
        VALUES(MovieDirectors[MovieID]),
        Movies[id]
    )
)
```

## 7. Calculated Columns

All four columns are in the `Movies` table.

**Movie Performance**: classifies each movie by comparing revenue with budget.
```dax
Movie Performance =
IF(ISBLANK(Movies[budget]) || Movies[budget] = 0, "Unknown",
    IF(ISBLANK(Movies[revenue]) || Movies[revenue] = 0, "Unknown",
        IF(Movies[revenue] > Movies[budget], "Successful",
            IF(Movies[revenue] < Movies[budget], "Loss-Making",
                "Break-Even"
            )
        )
    )
)
```

**Rating Category**: High Rated is 7 or above, Average Rated is 5 to below 7, and Low Rated is below 5.
```dax
Rating Category =
IF(ISBLANK(Movies[vote_average]), "Not Rated",
    IF(Movies[vote_average] >= 7, "High Rated",
        IF(Movies[vote_average] >= 5, "Average Rated",
            "Low Rated"
        )
    )
)
```

**Budget Category**: Low is below 10M, Medium is 10M to below 50M, and High is 50M or more.
```dax
Budget Category =
IF(
    ISBLANK(Movies[budget]) || Movies[budget] <= 100,
    "Unknown",
    IF(
        Movies[budget] < 10000000,
        "Low Budget",
        IF(
            Movies[budget] < 50000000,
            "Medium Budget",
            "High Budget"
        )
    )
)
```

**Release Decade**: groups release dates by decade (for example, "1990s").
```dax
Release Decade =
IF(
    ISBLANK(Movies[release_date]),
    "Unknown",
    FORMAT(
        INT(YEAR(Movies[release_date]) / 10) * 10,
        "0"
    ) & "s"
)
```