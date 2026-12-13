# Customer Segmentation with RFM and K-Means

Customer segmentation using RFM analysis and K-Means clustering in Python (Online Retail dataset).

## Problem
A retailer wants to group customers by buying behaviour so marketing can treat each group differently.

## Data
UCI Online Retail dataset (also on Kaggle): 541,909 transactions from a UK-based online retailer, 1 Dec 2010 to 9 Dec 2011.

## What I did
1. Cleaned the data: 541,909 rows -> 406,829 after removing rows with no CustomerID -> 401,604 after removing duplicates -> 392,692 after removing returns and invalid prices. This left 4,338 customers.
2. Built RFM features per customer: Recency (days since last order), Frequency (number of orders), Monetary (total spend).
3. Log-transformed and standardised the features.
4. Chose k using the elbow method and silhouette scores, then fitted K-Means.

## Choosing k
Silhouette scores: k=2: 0.433, k=3: 0.337, k=4: 0.338, k=5: 0.316, k=6: 0.312. I used k=4 because 3 and 4 score the same (about 0.34) and four segments are more actionable than two or three.

![Elbow](elbow.png)

## Results
![Segments](segments.png)

| Segment | Customers | Share of customers | Share of revenue | Avg days since last order | Avg orders |
|---|---|---|---|---|---|
| Champions | 713 | 16.4% | 64.9% | 12 | 13.8 |
| Steady regulars (cooling) | 1,166 | 26.9% | 23.6% | 72 | 4.1 |
| Recent newcomers | 837 | 19.3% | 5.2% | 18 | 2.2 |
| Lapsed one-timers | 1,622 | 37.4% | 6.2% | 182 | 1.3 |

## Key findings
- Champions are 16% of customers but generate about 65% of revenue, so losing a few would hurt a lot.
- Lapsed one-timers are the largest group (37%) but contribute only about 6% of revenue.

## Recommendations
- Champions: loyalty rewards, early access, personal service.
- Steady regulars: win-back reminders before they lapse completely.
- Recent newcomers: encourage a second and third purchase with follow-up offers.
- Lapsed one-timers: low-cost reactivation emails only.

## Tools
Python, Pandas, NumPy, scikit-learn, Matplotlib, Seaborn

## Limitations and next steps
- One year of data, so seasonality may affect recency.
- Silhouette of about 0.34 means moderate separation: segments overlap at the edges.
- Only RFM features used; product mix and country could add detail.
- Next: test other methods (e.g. Gaussian mixture, hierarchical clustering).
