# U.S. Loan Portfolio Analytics | Tableau

**Created by Kushal Rajesh Sharma**  
**Tools:** Tableau Desktop · Microsoft Excel · Data Visualization · Exploratory Data Analysis  
**Scope:** 42,535 loan records · 29 loan-data fields · 21 worksheets · 5 dashboards

I built a Tableau portfolio analysis to explore **who borrows, why they borrow, how loan pricing varies across borrower groups, and how lending activity differs across U.S. states**. The project turns a multi-field loan dataset into comparative views, geographic visualizations, and interactive dashboards that make loan trends easier to understand.

![Tableau dashboard combining state-level loan activity and average monthly installments](screenshots/dashboards/dashboard-1-map-and-installments.png)

**[Explore the dashboard screenshots](#dashboard-highlights) · [Open the Tableau workbooks](#tableau-workbooks) · [View all 22 screenshots](#complete-visualization-gallery)**

## Project objectives

- Compare borrower characteristics such as annual income, homeownership, and loan purpose.
- Investigate how **interest rates, loan size, and repayment amounts** vary by borrower segment.
- Map lending patterns across U.S. states, including focused regional analysis.
- Build interactive Tableau views using filters, calculated fields, parameters, and layered marks.
- Communicate findings through dashboards and a guided loan-analysis presentation.

## Analytical methodology

### Loan segmentation

I connected the cleaned Excel dataset to Tableau and developed exploratory views using **loan purpose, loan status, homeownership, loan amount, and borrower income**. I organized categories with custom groups and sets, created $5,000 loan-amount bins, and built **Top N** views controlled by a parameter.

### Borrower behavior and pricing

I compared **median interest rates** by homeownership and borrowing purpose, and visualized average loan size by purpose using multiple mark encodings. I used aggregation and reference lines to help distinguish individual segments from overall patterns.

### Geographic and statistical analysis

I created filled U.S. state maps, selected-state views, a New England regional filter, a state-clustering visualization, and a layered map showing **average annual income, homeownership mix, and average debt-to-income ratio**. Additional views compare averages with reference lines, quartiles, and interval bands.

### Dashboard design

I built **five dashboard objects** that bring together state-level loan maps, average monthly installments, borrower counts, filter controls, navigation buttons, and explanatory text. The concluding loan-analysis narrative summarizes what the visualizations reveal.

## Key findings

These are **descriptive observations from this dataset**, not population-wide lending estimates. Rounded values come from the saved Tableau views and should be reconfirmed in the workbooks before external use.

| Finding | What the analysis showed |
| --- | --- |
| Income differs by homeownership | Average annual income was approximately **$84K for mortgage holders** compared with **$39K for the NONE category**. |
| Loan purpose is associated with different loan sizes | **Small-business loans** averaged around **$13K**, while debt consolidation had the highest observed record count (**19,776 loans**). |
| Loan pricing varies by borrower segment | Median interest rates differed across loan purposes and homeownership categories, with some groups reaching approximately **15%**. |
| Total lending is concentrated in large states | The dataset totals approximately **$460.3M** in loaned amount; **California** leads at about **$81.8M** (7,429 borrowers). |
| Monthly installments are fairly flat across states | Average monthly installments fall roughly between **$305 and $380** per state, so state totals are driven mainly by borrower counts. Alaska has the highest average installment but only **86 borrowers**. |
| Historical payment-year analysis | After excluding 83 records with the undocumented 2099 date, 42,452 loans total **$459.61M** in original loan amounts. The largest last-payment-year group is **2013 ($104.78M)**. |
| State views support targeted comparisons | The dashboard combines **loan volume**, **average monthly installment**, and record-count labels in one workflow. |

## Dashboard highlights

### State loan activity and repayment comparison

The main dashboard combines a state-level loan-amount map with a horizontal comparison of **average monthly installments by state**. Filters allow a closer look at selected geographies.

![Loan map, average monthly installment chart and state filters](screenshots/dashboards/dashboard-1-map-and-installments.png)

### Loan distribution by geography

A filled map uses color to show relative state-level **total loan amounts**, with a state selection control for interactive analysis.

![Loan distribution dashboard with selected-state filters](screenshots/dashboards/dashboard-4-loan-distribution.png)

### Borrower segmentation

A grouped comparison shows how **median interest rates** change by homeownership category and loan purpose.

![Median interest rate by homeownership and loan purpose](screenshots/borrower-comparisons/interest-rates-homeownership-purpose.png)

### Layered geographic insights

This multi-layer map combines **annual income**, **homeownership categories**, and **debt-to-income ratio** to compare geographic borrower characteristics.

![Layered map combining income, homeownership and debt-to-income measures](screenshots/geographic-analysis/annual-income-map-tableau-view.png)

### Navigating the analysis

I included a dashboard navigation page and a concluding narrative for users who want a guided overview of the project rather than individual worksheets.

![Dashboard navigation table of contents](screenshots/dashboards/dashboard-3-table-of-contents.png)

## Dataset and tools

The analysis uses the **Loan_Cleaned_ISOM845** Excel loan dataset. The source includes a main loan table with **42,535 records and 29 columns**, a loan-status description sheet, and a state lookup sheet. Key fields include:

- Loan amount, purpose, interest rate, monthly installment, and loan status
- Annual income, homeownership, and debt-to-income ratio
- U.S. state, loan grade, and selected credit-related measures

**Tooling:** Tableau Desktop for calculated fields, aggregation, filtering, geographic analysis, dashboards, and data storytelling; Microsoft Excel as the source format.

**Metric note:** One exploratory worksheet calculates monthly installment divided by annual income and then sums that measure by loan-status set. It should not be interpreted as an average repayment-to-income ratio.

### Payment-date data quality

A review of all 42,535 `Last_pymnt_d` values in the Excel source embedded in `Loan-Exploration.twbx` found **83 records dated December 31, 2099** (0.195%); the other 42,452 dates fall between 2007 and 2017. The repeated future date is consistent with a placeholder, but its intended meaning is not documented. No source dates were overwritten and no loan records were deleted.

The worksheet **Total Loan Amount by Last Payment Year (2007–2017)** (formerly `3.8`) in `Income-Maps-and-Trends.twbx` uses a worksheet-specific `Historical Payment Date` calculation and filter retaining only non-null dates in 2007–2017. This fixed range reflects the observed historical years in this dataset, not a general lending-data validation rule. The original dataset remains intact; the filter is not applied globally.

| Validation metric | Result |
| --- | ---: |
| Original records | 42,535 |
| Historical records retained | 42,452 |
| Records excluded from this view | 83 (0.195%) |
| Original loan amounts excluded | $689,550 |
| Original loan amounts retained | $459,606,600 |
| Largest last-payment-year group | 2013 ($104,780,950) |

The corrected view was opened and rendered in Tableau Desktop on December 11, 2026; the filter retained `Historical`, the year axis displayed 2007–2017, and the exported chart matched the independently checked Excel aggregates. The polynomial trend line was removed in favor of a descriptive bar chart. The chart measures **original loan amounts grouped by last-payment year**, not actual payments received, loans originated in each year, or a forecast.

![Validated Tableau bar chart of original loan amounts by last-payment year, 2007–2017](screenshots/income-and-trends/loan-amount-by-payment-year.png)

The earlier unfiltered screenshot is retained only as an archive, not as a current analytical result.

## Tableau workbooks

The project is organized into five packaged Tableau workbooks, covering the original development stages. Each `.twbx` bundles its data source for portable access.

| Analysis stage | Workbook | Contents |
| --- | --- | --- |
| Data exploration | [Loan Exploration](workbooks/Loan-Exploration.twbx) | 6 worksheets: groups, sets, calculations, loan bins, and parameter-driven Top N views |
| Statistical analysis | [Income, Maps and Trends](workbooks/Income-Maps-and-Trends.twbx) | 6 worksheets: income comparisons, map, and payment-year analysis |
| Borrower comparisons | [Borrower Comparisons](workbooks/Borrower-Comparisons.twbx) | 2 worksheets: median rates and loan purpose comparisons |
| Geographic insights | [Geographic Loan Analysis](workbooks/Geographic-Loan-Analysis.twbx) | 5 worksheets: state maps, regional filtering, and layered geographic marks |
| Interactive presentation | [Interactive Dashboards](workbooks/Interactive-Dashboards.twbx) | 2 source worksheets and 5 dashboards, including navigation and a guided loan-analysis view |

**Workbook access:** Download a packaged `.twbx` file and open it in a compatible version of Tableau Desktop. The updated Income, Maps and Trends workbook includes the Excel source, so no separate dataset download should be required. To reproduce the historical payment-year view, open **Total Loan Amount by Last Payment Year (2007–2017)**, confirm the `Historical Payment Date` filter retains only `Historical`, and check that the displayed years are 2007–2017. The images on GitHub are static previews; native Tableau filters and navigation work inside the workbook.

## Complete visualization gallery

All **22 screenshots** are actual outputs from the Tableau workbooks, rather than mockups or recreated charts.

### Dashboards and narrative (6)

| Visualization | What it shows |
| --- | --- |
| [Portfolio dashboard](screenshots/dashboards/dashboard-1-map-and-installments.png) | Map, state selector, and monthly installment comparison |
| [Loan distribution](screenshots/dashboards/dashboard-4-loan-distribution.png) | Interactive lending-volume view by state |
| [State loan map](screenshots/dashboards/loaned-amount-by-state-map.png) | State-level total loan amounts |
| [Monthly installments](screenshots/dashboards/avg-monthly-installment-by-state.png) | Average installment and record counts by state |
| [Dashboard navigation](screenshots/dashboards/dashboard-3-table-of-contents.png) | Navigation menu for analysis views |
| [Story conclusion](screenshots/dashboards/story-conclusion.png) | Closing narrative and lending insights |

### Exploratory and statistical views (7)

| Visualization | What it shows |
| --- | --- |
| [Geographic clusters](screenshots/income-and-trends/geographic-clusters.png) | State grouping with cluster coloring |
| [Income comparison and reference line](screenshots/income-and-trends/income-constant-reference-full.png) | Income by homeownership |
| [Constant reference line detail](screenshots/income-and-trends/income-constant-reference-detail.png) | Reference-line detail |
| [Average, median and quartiles](screenshots/income-and-trends/income-average-median-quartiles.png) | Distribution reference bands |
| [Income interval view](screenshots/income-and-trends/income-95-percent-interval.png) | Income comparison with a reference interval |
| [Loan-grade and homeownership table](screenshots/income-and-trends/loan-grade-homeownership-crosstab.png) | Categorical totals and cross-tabulation |
| [Total loan amount by last-payment year](screenshots/income-and-trends/loan-amount-by-payment-year.png) | Verified historical bar chart (2007–2017); excludes the undocumented 2099 dates. |

### Borrower comparisons (4)

| Visualization | What it shows |
| --- | --- |
| [Interest rates by ownership and purpose](screenshots/borrower-comparisons/interest-rates-homeownership-purpose.png) | Median interest-rate segmentation |
| [Interest-rate comparison closeup](screenshots/borrower-comparisons/interest-rates-homeownership-purpose-closeup.png) | Detail of segmented rates |
| [Loan purpose comparison](screenshots/borrower-comparisons/loan-purpose-marks-full.png) | Average loan amount and count encodings |
| [Loan purpose closeup](screenshots/borrower-comparisons/loan-purpose-marks-closeup.png) | Loan amount by purpose |

### Geographic analytics (5)

| Visualization | What it shows |
| --- | --- |
| [Annual income map](screenshots/geographic-analysis/annual-income-map-full.png) | Income patterns across states |
| [Layered income, ownership and DTI map](screenshots/geographic-analysis/annual-income-map-tableau-view.png) | Dual-layer geographic comparison |
| [Income choropleth](screenshots/geographic-analysis/income-homeownership-dti-layered.png) | Blue continuous income color scale |
| [Selected-state comparison](screenshots/geographic-analysis/annual-income-map-blue.png) | Filtered state-level view |
| [State income map](screenshots/geographic-analysis/income-selected-states.png) | Full state-level income view |

## Skills demonstrated

**Tableau** · **Interactive dashboards** · **Data storytelling** · **Data visualization** · **Calculated fields** · **Parameters** · **Top N filters** · **Groups and sets** · **Reference lines** · **State-level choropleth maps** · **Dual-axis/layered maps** · **Descriptive statistics** · **Data quality validation** · **Borrower segmentation** · **Excel data connections**

## Project background and attribution

**Analyst and dashboard creator:** Kushal Rajesh Sharma. I developed these visualizations during my M.S. in Business Analytics at Suffolk University and organized the work into this consolidated analytics portfolio project. The repository demonstrates my own Tableau analysis, dashboard construction, and presentation work; it is **not** a commissioned client engagement, a deployed lending product, or a validated credit-risk decision system.

The owner has confirmed permission to share the dataset. Packaged .twbx files embed loan-level data. Third-party images or other externally licensed workbook content may have separate terms.

---

**[Back to top](#us-loan-portfolio-analytics--tableau)**
