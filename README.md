# PBS Utah | Donor Response Analytics

**IS 6813 Capstone Group Project · Final Sponsor Deliverable**  
**Project team:** Taylor Hatch and Heidi Hatch  
**Sponsor:** PBS Utah

## Executive summary

PBS Utah needs a practical way to decide **which constituents to contact for fundraising and how to prioritize outreach**. This group project examines historical donations, campaign participation, constituent characteristics, and PBS Passport activity to understand what predicts giving in the next fiscal year. The work supports a donor-response modeling approach designed to help fundraising staff focus limited time and resources where outreach may provide the greatest value.

The clearest finding from the exploratory analysis is that **past giving is much more informative than demographics or Passport viewing**. Retaining existing donors and acquiring new donors are markedly different problems and should be evaluated separately. The project's analysis and modeling artifacts are provided for PBS Utah to review, reproduce with authorized data, and extend.

## Business problem and value

Fundraising teams face limited outreach capacity and a large constituent population. Contacting everyone equally can consume staff time and campaign resources without improving response. PBS Utah can use donor-response analysis to:

- **Prioritize fundraising outreach** using likely next-year giving behavior rather than broad demographic assumptions.
- **Separate retention from acquisition**, since those groups have very different baseline response rates.
- **Reduce wasted effort** by treating an already-likely donor differently from a constituent whose gift is less certain.
- **Improve measurement** by evaluating which constituents respond, not simply how many messages are sent.
- **Build a repeatable analytical foundation** that the sponsor can refresh as new fiscal-year data becomes available.

These are potential applications of the analysis, not measured financial savings or proof that a particular contact strategy causes additional donations.

## Key findings from exploratory analysis

| Finding | Result | Implication for PBS Utah |
| --- | --- | --- |
| Giving has grown | Paying IDs increased from approximately **30,800 in FY2021** to **38,200 in FY2026**; payment revenue rose from approximately **$3.0 million to $4.27 million**. | Plan fundraising around a growing but heterogeneous constituency. |
| Retention is much higher than acquisition | Approximately **79%** of current donors gave again the following year, while only **4–7%** of non-donors started giving. | Evaluate and prioritize existing donors and non-donors separately. |
| Past donations are most useful | Recency, frequency, recurring status, and previous giving amounts are central signals for predicting future giving. | Start with historical giving features when building donor scores. |
| Demographics add relatively little | Age, geography, and marital status generally produced smaller differences than past giving. | Avoid relying on demographics as the primary targeting strategy. |
| Passport viewing is not an effective lapse warning | Viewing level or declining viewing did not materially improve prediction of donor lapse after considering past donations. | Do not use declining Passport viewing alone as a donor-at-risk alert. |
| Campaign data requires care | Observed response rates were below **2%** across channels; contact selection was not randomized. | Historical campaign participation may help prediction, but does not prove which channel causes more gifts. |
| Officer outreach showed no clear measured lift | A holdout-based analysis did not establish a clear incremental benefit from contact among already highly likely donors. | Test outreach effectiveness and reserve personalized effort for cases where it can plausibly change behavior. |

These findings are documented in the group's EDA notebook. Some figures are rounded, and historical associations should not be interpreted as causal effects.

## Analytical approach

1. **Define the outcome:** Predict whether an individual gives in the next fiscal year. PBS Utah fiscal years run from July through June; FY2026 covers July 2025–June 2026.
2. **Prepare donation history:** Consolidate payment records and distinguish actual payment revenue from soft credits. Soft credits count toward a person's giving history but must not be added to revenue totals.
3. **Explore relevant signals:** Review recency and frequency of giving, recurring donations, campaign exposure, demographics, Passport viewing, and officer outreach.
4. **Prevent data leakage:** Exclude present-day fields that reveal later giving outcomes, including snapshot sustainer flags, annual giving groups, and lifetime totals that already incorporate the target year. Build historical features only from information available before the prediction period.
5. **Validate across time and households:** Use earlier fiscal years for development and FY2025-to-FY2026 for held-out evaluation, keeping household members together as appropriate.
6. **Assess fundraising usefulness:** Review donor and non-donor performance separately and prioritize ranking/lift among the constituents staff could realistically contact.

The modeling document contains the detailed implementation and analysis. The exploratory findings above are not a substitute for model-specific performance metrics, which should be read directly from that document.

## Repository deliverables

| File | Purpose |
| --- | --- |
| [`PBS_Utah_Group_EDA_Final.Rmd`](PBS_Utah_Group_EDA_Final.Rmd) | Reproducible R Markdown exploratory data analysis, data-quality review, and feature-development rationale. |
| [`PBS_Utah_Group_EDA_Final.html`](PBS_Utah_Group_EDA_Final.html) | Rendered EDA report for sponsor review without running R. |
| [`PBS_Utah_Group_Final.Rmd`](PBS_Utah_Group_Final.Rmd) | Group final analysis/modeling source in R Markdown. |
| [`PBS_Utah_Group_Final.html`](PBS_Utah_Group_Final.html) | Rendered final analysis report for convenient sponsor review. |

The course submission also calls for the **Business Problem Statement** and **final presentation converted to PDF**. Those files should be included with the repository before sponsor handoff; they were not present in the public repository when this README was prepared.

## Using the work

**For a quick sponsor review:** Open the rendered `.html` reports in a browser, starting with the EDA summary and then the final analysis.

**For reproducing or extending the analysis:** Open the `.Rmd` files in RStudio. The EDA source uses R packages including `data.table`, `ggplot2`, `scales`, and `knitr`; its complete session information is recorded in the report. Authorized PBS Utah data files are expected in a local `data/` directory relative to the project. Run the notebooks with the appropriate authorized data and verify file names and package requirements in the source.

**For operational use:** Refresh the underlying data by fiscal year, rebuild historical features without using information from the future, and assess donor and non-donor results separately before using scores in live fundraising decisions. The sponsor should validate any outreach changes with prospective testing to estimate incremental donations.

## Data protection and interpretation

**Project data is intentionally excluded from GitHub.** The notebooks may refer to local CSV inputs, but those inputs should be obtained only through PBS Utah's authorized channels and kept outside version control. Do not commit donor-level records, credentials, exports, or confidential sponsor information.

Results are based on the data and analytical design documented in the reports. Predictive patterns do not establish causality, and the results should be reevaluated as PBS Utah's audience, campaigns, and giving patterns change.

---

**Repository:** https://github.com/u0519463/Group-PBS-Project  
**Prepared for:** PBS Utah · IS 6813 Capstone
