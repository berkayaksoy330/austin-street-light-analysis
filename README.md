# Do closed street light tickets stay fixed?

An analysis of 3,677 City of Austin street light tickets closed between January 1 and November 19, 2026.

## Main finding

Tickets closed with the note "Assign to Work Mgmt." were reported again within 30 days about twice as often as tickets closed after a light head was replaced.

| Closing note | Tickets | Reported again | Rate |
|---|---|---|---|
| Assign to Work Mgmt. | 196 | 16 | 8.2% |
| No Problem Found | 334 | 18 | 5.4% |
| Replaced Head | 1,772 | 69 | 3.9% |
| All tickets | 3,677 | 146 | 4.0% |

The gap between "Assign to Work Mgmt." and "Replaced Head" is unlikely to be chance (Fisher's exact test, p = 0.009). For "No Problem Found", it could be (p = 0.23).

A monthly p-chart showed the overall rate within its control limits in all 11 months. That points to the process, not to one bad month.

![Pareto chart of closing notes](pareto.png)

![Monthly control chart of repeat reports](control_chart.png)

## Method

1. Downloaded ticket notes and locations from the Austin Open311 API, and closing times from Austin 311 Public Data.
2. Removed tickets marked as duplicates.
3. Counted a repeat when a new ticket was opened within 30 meters and within 30 days after the first one closed.
4. Counted a chain of repeats at one location once.
5. Compared repeat rates by closing note and tracked the monthly rate with a p-chart.

## Recommendations

1. Keep handed-off tickets open until the repair is done.
2. Ask for the pole number on the report form.

## Limits

- A nearby report is not always the same light. Of 20 repeat pairs reviewed, 4 pointed to the same fault and 16 could not be determined.
- The main finding rests on 16 repeat reports.
- The meaning of "Assign to Work Mgmt." is an assumption that Austin Energy has not confirmed.
- The data shows a link, not a cause.

## Files

- `CityofAustin_StreetLighting_Project.ipynb`: data download, cleaning and analysis
- `pareto.png`, `control_chart.png`: charts from the December 22, 2026 run
- `Austin_Street_Light_Report_Berkay_Aksoy.pdf`: full report

## Tools

Python (pandas, NumPy, Matplotlib, SciPy) in Google Colab. The code was written with AI assistance.

## Author

Berkay Aksoy, Industrial Engineering student, Texas State University
