**Mobile Activity Data Analysis**

Overview

This project analyzes mobile network activity data, including SMS, calls, and internet usage, across multiple days in November 2013. The goal is to combine and clean multiple datasets, perform statistical analyses, and derive insights about user behavior and activity patterns.

We worked with three CSV files:

sms-call-internet-mi-2013-11-02.csv

sms-call-internet-mi-2013-11-04.csv

sms-call-internet-mi-2013-11-06.csv

The final analysis-ready dataset includes combined data from all three days with additional computed features and handling of missing values.

Approach
1. Data Loading and Merging

Loaded the three activity files using pandas.

Added date and hour columns to each dataset for time-based analysis.

Combined the datasets into a single dataframe for analysis.

2. Handling Missing Values

Checked for missing values using isna().sum().

Filled missing numeric values with the column mean to avoid losing data points.

Tracked the number of modified records to report changes.

3. Feature Engineering

Added aggregate columns:

total_sms = smsin + smsout

total_calls = callin + callout

total_internet = internet

These aggregates help analyze overall activity per grid and hour.

4. Statistical Analysis and Questions

Calculated total records, unique grid squares (CellID), and unique country codes.

Identified which columns had the most missing values.

Computed hourly statistics (mean, median, std, min, max) for total calls.

Analyzed activity during daytime (6am–8pm) vs nighttime (8pm–6am).

Compared domestic vs international calls and SMS patterns using NumPy.

Examined correlations between SMS and call volumes at the grid level.

Key Decisions

Missing Values: Filled with mean rather than dropping rows to retain as much data as possible.

Aggregate Columns: Created totals to simplify analysis of combined activity types.

Time Analysis: Extracted hour from timestamps for easy comparison of peak and low-activity periods.

Comparisons: Used percentages and ratios to compare domestic vs international activity, incoming vs outgoing calls.

Correlation Analysis: Chose grid-level aggregation for more meaningful comparison between SMS and call volumes.

Summary of Key Findings


Total Records: 6,564,031 

Unique Grid Squares: 1000

Unique Country Codes: 302

Most Missing Values: Column -	Smsin
-	Smsout
-	Callin
-	Callout
-	Internet


Records Modified: 5880441

Peak Hour Across Grids: 17:00

Lowest Activity Hour: 4:00



Daytime vs Nighttime Activity:

Daytime: 73.55%

Nighttime: 26.45%

International vs Domestic Calls:

Percentage International Calls: 66.9%

Percentage Domestic Calls: 33.1%

Incoming/Outgoing Ratio: 1.67

SMS vs Call Volume Correlation: 0.98

Insights

SMS and call volumes show a strong correlation, indicating similar usage patterns.

Peak activity occurs during daytime hours, with a clear drop at night.

International calls have different hourly patterns compared to domestic, often peaking in off-peak hours for domestic traffic.

Aggregate columns provide a clearer picture of total user activity per grid.

