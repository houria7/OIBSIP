# Customer Segmentation Analysis

Segmenting 4,338 e-commerce customers using RFM analysis and K-Means clustering in Python.

## Dataset
Kaggle: "E-Commerce Data" by Carrie (not uploaded due to file size)
https://www.kaggle.com/datasets/carrie1/ecommerce-data

## Method
- Removed missing customer IDs, duplicates and non-positive quantities or prices
- Calculated Recency, Frequency and Monetary values
- Applied log transformation and StandardScaler
- Chose K = 4 using the Elbow Method

## Segments
| Segment | Customers | Action |
|---|---|---|
| Champions | 713 | Loyalty rewards |
| Needs attention | 1,166 | Personalised offers |
| Recent, low frequency | 837 | Second-order discount |
| Inactive | 1,622 | Win-back emails |

## Key Finding
Champions are 16% of customers but generate about 65% of revenue.

## Files
- customer_segmentation.ipynb: code, charts and insights
