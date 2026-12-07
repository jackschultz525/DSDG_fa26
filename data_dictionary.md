# Data Dictionary for the Cleaned Data

## Chicago_Traffic_4_Days_Compact_clean
| Column | Meaning |
| --- | --- |
| TIME | The time the measurement was made, with date and current time in military time |
| SPEED | Estimated speed of the bus being tracked, in miles per hour. A value of -1 means no estimate is available. |
| STREET | Street name of the traffic segment. |
| DIRECTION | Traffic flow direction for the segment. |
| FROM_STREET | Start street for the segment in the direction of traffic flow. |
| TO_STREET | End street for the segment in the direction of traffic flow. |
| LENGTH | Length of the current segment in miles. |
| STREET_HEADING | The position of the segment in the address grid. North, South, East, or West of State and Madison. |
| COMMENTS | Notes about the current segment. Notes are repeated for every time the segment is used. |
| BUS_COUNT | Number of buses providing a GPS feed used to estimate congestion. |
| MESSAGE_COUNT | Number of GPS probes received (or used) for estimating the speed for that segment. |
| HOUR | Hour of the day. |
| DAY_OF_WEEK | Day of the week, with 1 = Sunday. |
| MONTH | Month of the year. |
| START_LATITUDE | Latitude at the start of the segment. |
| START_LONGITUDE | Longitude at the end of the segment. |

Note: Most column descriptions came directly from the Chicago Traffic Tracker. More details can be seen in the README.
