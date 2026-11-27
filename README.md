# Health Insurance Cost Drivers Dashboard

**Tools:** HTML, CSS, JavaScript (no libraries), Python (pandas) for data prep, DAX for a Power BI version

**[Open the live dashboard](https://krazy4coding.github.io/insurance-book-dashboard/)**

![Dashboard](images/dashboard_full.png)

## The question

A health plan's wellness and pricing teams want to know where their money goes.

> Across a book of individual health insurance members, which factors actually drive the cost of care, and where would a wellness program get the most return?

I built this as an interactive dashboard because the audience here is a manager, not a data scientist. They should be able to filter by region, sex, smoking status, BMI class, and age and see the answer change in front of them.

## The data

1,338 individual health insurance members with age, sex, BMI, number of children, smoking status, region, and annual medical charges. This is a public teaching dataset from Brett Lantz's *Machine Learning with R*, based on U.S. Census demographics.

It is a much cleaner file than my other projects. One exact duplicate row (same age, sex, BMI, region, and charges to the cent) looked like a double load, so I removed it, leaving 1,337 members. The focus of this project is turning analysis into something a business user can explore on their own.

## What I found

**1. Smoking is the single biggest cost driver.** Smokers are 20% of members but 49% of total charges. Their median annual cost is $34,456 compared with $7,346 for non-smokers, almost five times as much.

**2. Smoking and weight multiply each other.** For non-smokers, being obese raises median charges only modestly ($6,594 at normal weight to $8,084 obese). For smokers, the jump is from $19,480 to $40,904. The two risks compound instead of simply adding up.

**3. A small group drives a third of the cost.** Obese smokers are 11% of members but 34% of all charges.

**4. Age adds a steady climb.** Non-smoker median charges rise from $2,709 for ages 18 to 29 to $13,831 for ages 60 to 64.

**5. Region barely matters.** Medians range from $8,799 (Southwest) to $10,058 (Northeast). Once you know smoking status, BMI, and age, where someone lives adds very little.

## Recommendations

1. **Target smoking cessation at obese smokers first.** It is the smallest group with the largest share of cost, so each successful quit saves the most.
2. **Pair cessation with weight management** for smokers, since the two risks multiply.
3. **Do not over invest in regional pricing differences.** The data does not support large regional adjustments.

## Features

* Filters for region, sex, smoker status, BMI class, and maximum age
* KPI cards that update with every filter, including a comparison to the whole book
* Grouped bar charts, a member level scatter plot with hover details, and a regional comparison
* Works on phones as well as desktop
* Built with plain JavaScript and SVG, so it loads instantly and needs no installs

## Power BI version

`powerbi/measures.dax` has the DAX measures to rebuild the same KPIs in Power BI Desktop from `data/medical_costs_clean.csv`, including a measure that compares the current filter selection to the whole book.

## Limitations

* Charges are a single year with no detail on what the care was for.
* Smoking status is self reported on applications and is likely understated.
* This is a teaching dataset. The patterns match what is known about health costs, but the exact numbers should not be used for real pricing.

## Repo contents

```
index.html                    the dashboard (open in any browser)
data_prep_analysis.ipynb      data checks, cleaning, and the numbers behind the findings
data/medical_costs_raw.csv    original file
data/medical_costs_clean.csv  cleaned file
data/dashboard_data.js        data exported for the dashboard
powerbi/measures.dax          Power BI measures
images/                       screenshots
```

## How to run

Download the repo and open `index.html` in a browser. To rerun the data prep:

```
pip install pandas numpy jupyter
jupyter notebook data_prep_analysis.ipynb
```

## About me

I'm Kimberly Dugger, a licensed insurance professional finishing a B.S. in Information Technology (Data Analytics minor) at Southern New Hampshire University. I'm working toward the Microsoft PL-300 Power BI Data Analyst certification. [LinkedIn](https://www.linkedin.com/in/kimberlydugger)
