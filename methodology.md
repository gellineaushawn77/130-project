## Data Source
https://corgis-edu.github.io/corgis/csv/state_crime/
## Data Preperation & Cleaning
- First, I Striped The Entire File, Split It So It Was Seperated, Then Added It To A List.
- Then, I Imported It To Pandas As PD, Read The CSV File And Created A Table With All The Data.
- Then I Renamed Each Of The Collumns To Get A Better Understanding, Then Sorted The Values Of 'Years' And 'Total Of Violence (All)' To See What Year Had The Most Violence Based Crimes.
## Limitations
- I Wanted To Compare The Amount Of Violence Based Crimes ('Total Of Crimes (All)') With The States But Wouldn't Work Because The States Are Strings, There Is No Value For The States. Also, Using Years Would've Been Better Since It Changes Over Time.
- When I Was Looking At The Scatterplot, I Thought The Numbers With The Decimals (Y Axis) Were Wrong Because Most Of The Numbers Were In The Thousands And They're At The Way Bottom. But Really, It Was Just Per 100,000.
## Assumptions
- I Would Think Suicides Would Make A Difference On This Data Set For Total Of Violence (All) Because It Would Count As Violence But Violence On Yourself.