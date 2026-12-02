# Data Science Development Group Fall 2026 Showcase Day Project
## Gabriel Nidea, Jack Schultz, Andrew Kwon

The raw data can be found at https://data.cityofchicago.org/Transportation/Chicago-Traffic-Tracker-Historical-Congestion-Esti/4g9f-3jbs/about_data.

The main purpose of this project was to explore the question, when during the day, and on which streets, does Chicago traffic slow down the most?

The full dataset comprises of over 100 million rows of data from numerous routes from 2024 to 2026, although it has not been updated since early August 2026 (as of the creation of this project). This project covers four days, April 14-19, 2026, and 30 road segments, with readings recorded nearly every ten minutes. It resulted in over 16,000 rows of readings and 22 categories/columns.

The data was cleaned via Excel by simply removing a few columns that were deemed unnecessary, such as the unique id identifiers for each reading. There were numerous rows with speed readings of -1 mph, signaling that there was no bus on that particular road segment. These rows were kept in cleaning and simply filtered out during analysis.

Data analysis was done with SQL for specific question answering and Tableau for trend searching. All results can be found within the slides folder.

It was found that only 13 of the 30 analyzed street segments are at their slowest between 2 and 5 pm, with the other 17 slowing down at other times. This shows that a commuter's travel time matters more on what street they use, and less on what time they are on these street segments. Although "rush hour" is considered to be real by most regular commuters, it appears that there is no single "rush hour," instead each street seems to have their own hours of slowdown.


| File | Description |
| --- | --- |
| slides | A folder comprising of the pdf and pptx files of the presentation used for this project. Analysis findings are located here. |
| Chicago_Traffic_4_Days_Compact.csv | The csv file of the raw data. |
| Chicago_Traffic_4_Dats_Compact_clean.csv | The csv file of the cleaned data, as explained above. |
| README.md | This file. |
| data-dictionary.md | A Markdown file explaining what each column of the clean dataset contains. |


More data for the years 2018 to 2023 is located at https://data.cityofchicago.org/Transportation/Chicago-Traffic-Tracker-Historical-Congestion-Esti/sxs8-h27x/about_data.
