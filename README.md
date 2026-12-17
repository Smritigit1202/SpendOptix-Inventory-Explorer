# SpendOptix – Inventory Explorer
**Product Owner Assignment**  
**Prepared by: Smriti Aggarwal**

## 1. Product Overview

SpendOptix is an ad-tech platform that helps brands and agencies discover and evaluate digital advertising inventory across OTT, CTV, apps and websites.

The Inventory Explorer makes it easier for media planners to find suitable advertising properties based on pricing, audience demographics, geography, content categories and languages.

## 2. Problem Statement

Media planners often work with scattered inventory data and limited audience information. Finding the right properties for a campaign can take time.

The goal of this product is to bring inventory information into one place and help planners shortlist relevant properties using filters and audience insights.

## 3. Key Features

- **Inventory Filters:** Filter properties by platform, media type, environment, geography, category, language and CPM.
- **Audience Filters:** Filter by gender, age group, household income and audience interests.
- **Inventory Table:** View property names, CPM, floor CPM, monthly users and audience information.
- **Property Details:** View detailed information about a selected inventory property.
- **Metro Reach:** Explore estimated audience reach across the Top 8 Indian metros.
- **Sorting and Search:** Find properties and sort results using relevant metrics.
- **Active Filters:** View and remove applied filters.
- **Shortlisting:** Save relevant properties for comparison.

## 4. Data Preparation

The assignment provided 30 inventory records across OTT, CTV and Web, including CPM and monthly user figures.

Additional fields were prepared for the inventory, including:

- Platforms and media formats
- Content categories and languages
- Estimated floor CPM
- Gender and age distribution
- Household income distribution
- Audience affinities
- Estimated metro-wise reach

OTT and CTV inventory for the same brand is maintained separately because the advertising environment and CPM can differ.

## 5. Data Sources and Reliability

The original CPM and monthly user values were taken from the assignment dataset.

Public industry research and available publisher information were used as supporting references for product categories, device availability, languages and audience trends.

Where property-level data was unavailable, values were estimated using category and device-based assumptions.

Each field is identified as Known or Estimated, with a confidence level and methodology wherever applicable.

**Important:** Estimated figures should not be interpreted as actual publisher-reported audience measurements.

## 6. Calculation Methodology

- **Floor CPM:** Estimated at 80% of the supplied CPM, rounded to the nearest ₹5. This is a modelling assumption.
- **Average CPM:** Average CPM of all matching inventory properties.
- **Filtered Reach:** Estimated using the relevant audience shares and selected filters.
- **Metro Reach:** Estimated distribution across Mumbai, Delhi, Bengaluru, Hyderabad, Chennai, Pune, Kolkata and Ahmedabad.
- **Audience Distribution:** Gender, age and household income percentages are designed to total 100%.

For combined audience filters, an independence assumption may be used where joint audience data is unavailable. Such results are modelled estimates, not measured reach.

Audience overlap across different properties is not known. Therefore, adding their monthly users must not be presented as unique combined reach.

## 7. Important Assumptions and Limitations

- Monthly user figures supplied in the assignment have not been independently verified.
- Audience demographics and metro reach are estimates, not publisher-confirmed data.
- Floor CPM is illustrative and should be replaced with actual publisher or exchange rates when available.
- Audience affinities are inferred from content categories.
- Multiple properties may have overlapping audiences.
- Premium video and premium household income are separate concepts and should not be treated as equivalent.

## 8. Technology Used

- HTML – Page structure
- CSS – Layout and styling
- JavaScript – Filters, calculations and interactions
- JSON – Inventory data storage
- Chart.js – Data visualisations
- Python / Google Colab – Data preparation and validation
- Vercel – Website deployment

## 9. AI Usage Disclosure

AI assistance was used for supporting dataset structuring, documentation, research assistance and implementation. Outputs were reviewed, and estimated values and assumptions were explicitly labelled to avoid presenting them as verified facts.

## 10. Conclusion

The Inventory Explorer aims to simplify advertising inventory discovery by bringing pricing, audience characteristics and geographic information into one interface.

It helps media planners narrow down inventory options, compare relevant properties and make more informed campaign-planning decisions.
