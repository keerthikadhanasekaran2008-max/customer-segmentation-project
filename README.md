# Customer Segmentation Project

Segmenting customers using K-Means clustering (Python, scikit-learn).

## Dataset
Customer Personality Analysis (Kaggle): 2,240 customers, cleaned to 2,212.

## Method
- Cleaning: removed missing income values and unrealistic ages/incomes
- Features: Age, Income, Total_Spending, NumWebPurchases, NumStorePurchases, NumWebVisitsMonth
- Scaling: StandardScaler
- Clustering: K-Means with k = 3 (chosen using elbow method and silhouette score)
- Visualization: PCA scatter plot, bar charts

## Segments
| Segment | Customers | Avg Income | Avg Spending | Behavior |
|---|---|---|---|---|
| Budget Browsers | 1,041 | 34,222 | 106 | Low spending, frequent website visits |
| Engaged Online Buyers | 569 | 59,007 | 827 | Most web purchases, heavy deal users |
| Premium Big Spenders | 602 | 75,969 | 1,266 | Store and catalog buyers, rarely visit website |

## Key Insights
- Wine and meat generate most of the spending in every segment.
- Income and spending are strongly correlated (0.79).
- Wealthier customers visit the website less (-0.65).

## Recommendations
- Budget Browsers: discount coupons and bundle offers
- Engaged Online Buyers: loyalty rewards and free delivery
- Premium Big Spenders: VIP perks and premium product ranges

## Files
- `Internship.ipynb`: full analysis notebook
- `marketing_campaign.csv`: original dataset
- `customers_with_segments.csv`: customers with their assigned segment
- `segment_summary.csv`: average values for each segment
- `segments_pca.png`, `product_spending.png`, `channel_purchases.png`: result charts
