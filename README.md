# Project Management Dashboard (Power BI)

An interactive Power BI dashboard for a portfolio of 99 projects. It shows what the projects earn and cost, how many are finished, which ones are stuck, and who is managing them.

![Performance page](images/01-performance.png)

## Overview

I built this by following a YouTube tutorial by Eng. Hossam, then spent extra time on one question: if I were the manager, what would I want to know that this dashboard does not tell me? The question I kept coming back to was **where is the work moving, and where is it stuck?**

The dashboard and the analysis below try to answer it.

## Questions this project answers

- Are the projects profitable, and how much of that money is real?
- How many projects are finished, and how many are stuck, on hold or cancelled?
- Which managers, departments and project types deliver the most?
- Does project complexity change how often projects get finished?
- Where does the money go, and where should a manager look first?

## The data

One CSV file with 99 projects and 16 columns:

`Project Name, Project Description, Project Type, Project Manager, Region, Department, Project Cost, Project Benefit, Complexity, Status, Completion%, Phase, Year, Month, Start Date, End Date`

- 5 departments: Supply Chain, Warehouse, eCommerce, Admin & BI, Sales and Marketing
- 4 project types: Income Generation, Process Improvement, Working Capital Improvement, Cost Reduction
- 4 regions (North, West, South and East United States) and 7 project managers
- 4 statuses: Completed (30), Cancelled (27), In Progress (25), On Hold (17)
- Projects started between 2021 and 2025

The data was already clean, so my time went into choosing the right questions and KPIs, not into heavy cleaning.

**Source:** _add the dataset link here_

## Dashboard walkthrough

### Page 1: Performance

- **KPI cards:** Revenue (874M), Cost (412M), number of projects (99) and completed projects (30).
- **Revenue & Cost by Month:** total benefit and cost, grouped by the month each project ends. March has the most project end dates (17 projects, about 151M of benefit) and no project ends in April.
- **Projects by region (map):** North has the most projects (34), then West (24), South (21) and East (20).
- **Projects per manager:** how many projects each of the 7 managers handles, from 18 down to 10.
- **Projects vs. completed projects by complexity:** for each level, how many projects exist and how many are finished (high 16 of 40, medium 6 of 29, low 8 of 30).

### Page 2: Departments & Projects

- **Decomposition tree:** completion broken down by department and then by phase, so you can drill into one department at a time.
- **Department chart:** compares the 5 departments.
- **Revenue by project type:** how the 874M splits across the 4 project types (income generation 238M, process improvement 222M, working capital improvement 219M, cost reduction 195M).

### Page 3: Details

A table with every project, its manager, region, type and description, with a back button to return to the dashboard.

### Page 4: Tooltip

A custom tooltip page. When you hover over a chart it shows the completed projects by project type.

## KPIs explained

| KPI | How it is calculated | What it tells you |
|---|---|---|
| Revenue | Sum of Project Benefit | The expected benefit of all 99 projects, whatever their status |
| Cost | Sum of Project Cost | What all 99 projects cost |
| # Projects | Count of projects | The size of the portfolio |
| # Completed Projects | Projects with Completion% = 1 | How many projects were actually delivered |

## Key findings

These numbers come from analyzing the dataset behind the dashboard.

### 1. The big picture

- Expected benefit is 874M against a cost of 412M. Cost is 47% of benefit, so the margin is 53% (a profit of about 462M).
- Every single project is profitable (profit per project ranges from 2.6M to 6.7M). So the problem is not whether projects make money, it is whether they get delivered.

### 2. Where the work is stuck

| Status | Projects | Cost |
|---|---|---|
| Completed | 30 | 127M |
| Cancelled | 27 | 117M |
| In Progress | 25 | 101M |
| On Hold | 17 | 67M |

- **44 of the 99 projects are cancelled or on hold.** They account for about 184M of cost, which is 45% of the total.
- Only the completed projects have real value: about 266M of benefit and 139M of profit. That is around 30% of the 874M headline number.
- Projects tend to stop late. In Phase 4 (Implement) 14 of 24 projects are cancelled or on hold, and in Phase 5 (Measure) it is 13 of 23. In Phase 3 (Plan) it is only 4 of 19.

### 3. Complexity

| Complexity | Projects | Completed | Cancelled | On hold | In progress | Avg profit per completed project | Margin on completed |
|---|---|---|---|---|---|---|---|
| High | 40 | 16 | 11 | 5 | 8 | 4.0M | 45% |
| Medium | 29 | 6 | 6 | 6 | 11 | 5.3M | 59% |
| Low | 30 | 8 | 10 | 6 | 6 | 5.4M | 61% |

- Hard projects get finished the most often (40%), but each finished one returns the least.
- Easy projects return the most per project but are cancelled the most often (10 of 30).
- Medium projects look weakest on completion, but 11 of the 29 are still in progress, so they are not all failing.

### 4. Managers

| Manager | Projects | Completed | Cancelled | On hold | In progress | Profit from completed |
|---|---|---|---|---|---|---|
| Aleena Khan | 18 | 6 | 6 | 1 | 5 | 30.3M |
| Yael Wilcox | 15 | 6 | 2 | 3 | 4 | 27.8M |
| Deacon Delacruz | 12 | 5 | 5 | 1 | 1 | 22.7M |
| Brenda Chandler | 15 | 4 | 7 | 3 | 1 | 18.6M |
| Jaylyn Mckenzie | 10 | 4 | 2 | 0 | 4 | 15.6M |
| Kamari Norris | 15 | 3 | 4 | 3 | 5 | 13.5M |
| Nyasia Hunter | 14 | 2 | 1 | 6 | 5 | 10.4M |

- Aleena Khan and Yael Wilcox finished the most (6 each). Aleena brought in the most profit from completed projects (30.3M), while Yael got there with fewer projects and only 2 cancelled.
- Nyasia Hunter has 6 of 14 projects on hold, the highest of any manager.
- Brenda Chandler has 7 of 15 projects cancelled and the lowest margin overall (44%, against 51% to 57% for the others).
- I compare managers by the actual number of finished projects, not by completion rate. Each manager handles a different number of projects (10 to 18), so a rate can mislead when the numbers are this small.

### 5. Departments (completed projects only)

| Department | Projects | Completed | Cancelled / On hold | Profit from completed | Margin on completed |
|---|---|---|---|---|---|
| Warehouse | 23 | 7 | 4 / 5 | 37.5M | 60% |
| eCommerce | 20 | 7 | 7 / 2 | 34.5M | 56% |
| Supply Chain | 24 | 6 | 8 / 5 | 27.9M | 53% |
| Admin & BI | 18 | 7 | 4 / 2 | 27.3M | 44% |
| Sales and Marketing | 14 | 3 | 4 / 3 | 11.7M | 44% |

- **Warehouse gives the best return on finished projects** (60% margin and 37.5M profit), followed by eCommerce.
- Supply Chain is the biggest department (24 projects, 212M of benefit), but 13 of its 24 projects are cancelled or on hold.
- Sales and Marketing finished only 3 of 14 projects and has the lowest margin on completed work.

### 6. Project types

| Type | Projects | Completed | Cancelled | Expected benefit | Profit from completed |
|---|---|---|---|---|---|
| Income Generation | 27 | 6 | 7 | 238M | 28.3M |
| Process Improvement | 25 | 5 | 9 | 222M | 21.2M |
| Working Capital Improvement | 25 | 9 | 7 | 219M | 41.7M |
| Cost Reduction | 22 | 10 | 4 | 195M | 47.7M |

- **Cost reduction is the most reliable type.** It finishes the most (10 of 22), gets cancelled the least and returns the most profit from completed projects.
- Income generation has the biggest expected benefit but only 6 of its 27 projects are finished.
- Process improvement has the highest cancel rate (9 of 25).

### 7. Regions and time

- North is the largest region (34 projects, 11 completed). East has the lowest margin on completed projects (37%), but that is based on only 5 projects.
- 2022 was the busiest start year (27 projects) and 2025 has the lowest margin (50%).

## What a manager should watch

1. Read "Revenue" as expected benefit. Only about 266M of the 874M comes from finished projects.
2. Decide what to do with the 17 projects on hold (about 150M of expected benefit): restart them or close them. Cancelled projects have already used 117M of cost.
3. Find out why projects stop in the Implement and Measure phases, because stopping late wastes the most.
4. Check workload and support for managers with many stopped projects (Nyasia Hunter on hold, Brenda Chandler cancelled).
5. Learn from Warehouse and from cost reduction projects, which deliver the most reliably.
6. Look at low-complexity projects. They return the most per finished project but are cancelled often, so they may not be getting enough attention.

## Data notes and limits

- Revenue and Cost include projects of every status, cancelled ones too.
- Completion% for cancelled and on-hold projects is between 72% and 90%, so I use Status to find stuck work and Completion% = 1 only to count completed projects (this matches the 30 completed in Status).
- The monthly chart groups by end date, so it shows when projects finish, not a seasonal pattern in revenue.
- The data has no time spent per project, no team capacity and no dates for status changes, so it can show where work stops but not why.
- Most groups have between 3 and 10 projects, so treat the comparisons as signals, not proof.
- Names and descriptions come from the dataset and look like sample data.

## What I changed from the tutorial

- New layout and design.
- A rebuilt complexity chart that shows projects vs. completed projects for each level.
- Managers compared by actual counts instead of rates.
- Extra analysis to answer where the work is stuck.

## Data preparation (Power Query)

- Promoted headers and set the correct data type for each column.
- Replaced the region values (North, South, East, West) with "North United States", "South United States" and so on, so the map can place them.
- Cleaned column names by removing extra spaces.

## DAX

```DAX
#completed projects =
CALCULATE (
    COUNTROWS ( 'Project Management Dataset' ),
    'Project Management Dataset'[Completion%] = 1
)
```

Revenue and Cost use the built-in sum of `Project Benefit` and `Project Cost`.

## Tools

Power BI Desktop, Power Query, DAX

## Credits

Based on the YouTube tutorial by Eng. Hossam: _add the video link here_. The layout, the complexity chart and the extra analysis are my own work.

## How to open

Download `Project_Management_Dashboard.pbix` and open it in Power BI Desktop. The data is already loaded in the file. To refresh it, point the query to your own copy of the CSV.

## More screenshots

![Departments and projects](images/02-departments-and-projects.png)
![Project details](images/03-details.png)
![Tooltip on hover](images/04-tooltip-on-hover.png)
