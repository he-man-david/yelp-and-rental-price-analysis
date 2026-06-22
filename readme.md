## Data analysis Yelp restaurant data & Zillow rental data

### Dataset
1) https://business.yelp.com/data/resources/open-dataset
2) https://www.zillow.com/research/data/

Zillow Observed Rent Index (ZORI) - All homes + multifamily time series - Zip Codes

### Dataset notes
## Zillow
Convert to a wide-form panel set. Retain:
* RegionName
* State
* City

## Yelp
* yelp_academic_dataset_business
* yelp_academic_dataset_checkin
* yelp_academic_dataset_review
* yelp_academic_dataset_tip
* yelp_academic_dataset_user


## Homework for June 28 2026
- Clean up all data, remove unused columns, transform...whatever ..etc
- To narrow down on what column/feature are useful.. e.g some state/zipcode dont have data, some state/zipcode have little reviews
- Create ClickHouse or TimeScale DB locally (docker) <-- dont go crazy just boiler plate
- Create Postgres locally (docker) <-- dont go crazy
- Read a blog or watch YT video on what is timeseries DB, column oriented DB (columnar), column-family DB, relational DB. What's their diff? why?
- Create data models <-- think hard here.. diff DB require diff modeling. Why? how?
- dump all yelp and zillow data into DB, so we get off the ghetto ass csv and json (like real DS)
- load the data from DB instead of csv json



## Curriculum

1) ### Data cleaning/processing (< 3 hours)
- Can you analyze, visualize, and understand what data you are working with? <-- you're strong here
- Can you clean and transform the given sparse data into useful? <-- couple hours work here

2) ### Data storage/modeling (5 to 10 hours)
- Obviously the data would not stay csv or json or panda df for ever. 
- How do you store/persis this data into a DB? <-- just do local DB, just setting up aka muscle memory
- Which DB? why? How to create the tables? <-- here's some reading needed

3) ### Data pipelining (5 to 10 hours)
- If you store all the data in one table, obviously will not be performant aka no buenos
- How do you design the table, how do you store/pipe the data to these table such that what you need is performant
- e.g - you need to aggregate over last 7 day to create an avg. Should this be in a column? or a separate table?
- e.g - If you scrape/download data from some source, you need to store them somewhere. Obviously not directly as new columns. How/what to do?

4) ### Data analysis (< 3 hours)
- Joins, merges, querying tables....etc basics
- PCA, correlation analysis, visualization of different features
- Try out some shit from Introduction to Statistical Learning W/ Python...

5) ### Form conclusion of the hypothesis given analysis (< 3 hours)
- Should we proceed? is it worth experimenting?
- If we should proceed, build forecasting/prediction time series model or run experiments?
- What experiments to run? what else do we need to confirm?

6) ### Running actual experiments (< 10 hours)
- DS experiment design, discussion, interview training
- Read about how to do this, how to design experiments
- Experiments cost $$, cant run 100 of them. Which one to run? why?

7) ### Shipping a production grade python service/model (< 10 hours)
- Write a simple python service... maybe fastapi or something
- Maybe - scrape yelp and have live prediction/forecast output. Collect outputs. Eval monthly.

8) ### Super Bonus: Interpretability + Eval (10 hours to whatever you want)
- We both learning this shit big dog...
- Eval = how do we know our model works? is it biased? how biased? is model getting worst?
- Interpretability = linear/logistic regression, forecast model, why does it work?


   






   