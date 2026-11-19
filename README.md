# Project 02 Proposal: Fast Food Availability and Adult Obesity

**Team members:** Anthony Palomba

See the [Project 02 instructions](https://data385.github.io/project/proj02_wholegame.html) for what goes in each section. Bullet points are great. Put any images in an `img/` folder.

## 1. Problem statement

Local public health departments need to decide where to investigate barriers to healthy eating and focus community outreach. 
This project will examine whether counties with more fast-food restaurants relative to their population also have higher adult obesity rates. 
The results could help departments decide whether restaurant availability is useful when identifying communities for further assessment. 
I expect counties with more fast-food restaurants per 1,000 residents to have higher obesity rates.

## 2. Research question

Across U.S. counties, is the number of fast-food restaurants per 1,000 residents in 2020 associated with the adult obesity rate in 2020?

## 3. Data acquisition

I will download restaurant and community data from the USDA Economic Research Service's Food Environment Atlas and obesity estimates from the CDC's PLACES 2022 release. 
I will join the files using five-digit county FIPS codes.

- U.S. Department of Agriculture, Economic Research Service. [Food Environment Atlas](https://www.ers.usda.gov/data-products/food-environment-atlas/data-access-and-documentation-downloads). [Documentation](https://www.ers.usda.gov/data-products/food-environment-atlas/documentation)
- Centers for Disease Control and Prevention. [PLACES County Data, 2022 release](https://data.cdc.gov/d/duw2-7jbt). [Methodology](https://www.cdc.gov/places/methodology/index.html)

### a. Confirm viability

- Both sources are publicly downloadable government data. no scraping is needed
- The USDA restaurant measure comes from Census County Business Patterns and counts limited-service restaurants (NAICS 722513), which includes more than just national fast-food chains
- CDC obesity values are modeled estimates based on BRFSS survey data and Census/ACS information, rather than a census of measured heights and weights
- Restaurant and obesity measures refer to 2020; income and poverty measures are labeled 2021, metro status 2023, and age composition 2020. I will document these differences

### b. Variables of interest

- **obesity_rate** (Quantitative): Estimated percentage of adults age 18+ with obesity in 2020, using age-adjusted prevalence
- **fast_food_per_1000** (Quantitative): Limited-service restaurants per 1,000 residents in 2020
- **median_income** (Quantitative): Median household income in dollars, labeled 2021
- **poverty_rate** (Quantitative): Percentage of residents below the poverty threshold, labeled 2021
- **metro_status** (Categorical): Whether a county is metropolitan or nonmetropolitan, using the 2023 classification
- **older_adult_pct** (Quantitative): Percentage of residents age 65 or older in 2020

## 4. Data example

The file data_management.qmd imports the restaurant, community, and obesity data and runs glimpse() on each table. 
The output is available in [data_management.pdf](data_management.pdf)

## 5. EDA

- Use select() and rename() to keep the variables I need and give them clear names
- Use filter() to keep the 2020 age-adjusted obesity estimates, and mutate() to fix data types and missing-value codes
- Use left_join() to combine the tables by county FIPS code, checking for duplicate codes and unmatched counties
- Use summarize() to find averages, ranges, and missing values
- Make histograms to look at the distributions of restaurant availability and obesity rates
- Make a scatterplot with geom_point() and a trend line with geom_smooth() to look at their relationship
- Use cor() to measure the correlation and boxplots to compare obesity rates between metro and nonmetro counties

## 6. Modeling

I will use simple linear regression to see whether fast-food restaurants per 1,000 residents are associated with adult obesity rates. The response will be the obesity percentage, and the predictor will be restaurants per 1,000 residents. Linear regression fits this question because the response is quantitative.
I will then use multiple linear regression to include median household income and metro status as additional predictors. This will help show whether the relationship changes when these differences between counties are considered.
I will fit the models on 80% of the complete counties and compare predictions with actual obesity rates in the remaining 20%. I will also check residual plots for patterns. The results will describe an association, not prove that fast-food restaurants cause obesity.

## 7. Communicate

I plan to communicate the results through a Quarto website with a scatterplot, group comparisons, model results, and a short recommendation for local public health departments. 
If restaurant availability adds useful information, I will recommend considering it alongside other indicators when selecting communities for further assessment.

## 8. LLM disclaimer

I briefly used ChatGPT to help find data sources and help format some markdown. 
I will check any suggestions against official documentation.
I will only share public project data and will not upload private/identifying information.