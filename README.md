# Predictive Modeling for E-Commerce Visitors

## Overview

This project aims to build a predictive model to determine whether a visitor to an e-commerce website will make a purchase on a subsequent visit. The dataset contains user behavior data such as pageviews, time spent on the site, bounces, and more. The goal is to predict the target variable, `will_buy_on_return_visit`, where:
- `1` indicates the visitor will make a purchase.
- `0` indicates the visitor will not make a purchase.

## Objective

- **Build a predictive model** using the given dataset to predict if a user will buy on their next visit.
- **Evaluate the model** using F1 Score, balancing False Positives and False Negatives.

## Dataset

The dataset consists of information about e-commerce website visitors, including:
- **Pageviews**: The number of pages viewed by the user.
- **Time on Site**: The time spent on the website during the visit.
- **Bounces**: Whether the user left the site after viewing one page.
- **Target Variable (`will_buy_on_return_visit`)**: Whether the visitor will make a purchase on a future visit (1 = yes, 0 = no).

## Model Evaluation

The performance of the model is evaluated using the **F1 Score**, which is a balanced metric combining both precision and recall. This metric is especially important for imbalanced datasets, where the cost of False Positives (misidentifying a visitor who won't buy) and False Negatives (missing a potential customer) is significant.

## SQL Query for Data Retrieval

To extract the required data for analysis, the following SQL query is used:

```sql
# Retrieve dataset using SQL query
df1 = client.query('''
SELECT *
FROM
  (SELECT
    fullVisitorId,
    IFNULL(totals.bounces, 0) AS bounces,
    IFNULL(totals.timeOnSite, 0) AS time_on_site
  FROM
    `data-to-insights.ecommerce.web_analytics`
  WHERE
    totals.newVisits = 1 # Only new visitors
    AND date BETWEEN '20160801' AND '20170531') 

JOIN
  (SELECT
    fullvisitorid,
    IF(COUNTIF(totals.transactions > 0 AND totals.newVisits IS NULL) > 0, 1, 0) AS will_buy_on_return_visit
  FROM
      `data-to-insights.ecommerce.web_analytics`
  GROUP BY fullvisitorid)

USING (fullVisitorId);
''').to_dataframe()
