# Data Science Development Group Fall 2026 Showcase Day Project
## Gabriel Nidea, Jack Schultz, Andrew Kwon

The raw data can be found at https://data.cityofchicago.org/Transportation/Chicago-Traffic-Tracker-Historical-Congestion-Esti/4g9f-3jbs/about_data.

The full dataset comprises of over 100 million rows of data from numerous routes from 2024 to 2026, although it has not been updated since early August 2026 (as of the creation of this project). This project covers four days, April 14-19, 2026, and 30 road segments, with readings recorded nearly every ten minutes. It resulted in over 16,000 rows of readings and 22 categories/columns.

The data was cleaned via Excel by simply removing a few columns that were deemed unnecessary, such as the unique id identifiers for each reading. There were numerous rows with speed readings of -1 mph, signaling that there was no bus on that particular road segment. These rows were kept in cleaning and simply filtered out during analysis.

Data analysis was done with SQL for specific question answering and Tableau for trend searching. All results can be found within the slides folder.

| File | Description |
| --- | --- |
| slides | A folder comprising of the pdf and pptx files of the presentation used for this project. |
| Chicago_Traffic_4_Days_Compact.csv | The csv file of the raw data. |
| Chicago_Traffic_4_Dats_Compact_clean.csv | The csv file of the cleaned data, as explained above. |
| README.md | This file. |
| data-dictionary.md | A Markdown file explaining what each column of the 
