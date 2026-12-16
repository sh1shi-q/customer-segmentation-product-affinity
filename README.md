# Retail Segmentation and Product Affinity Pipeline

Segments online retail customers using RFM and K-Means, then mines product association rules (FP-Growth) inside each segment to recommend bundles.

IT3091 Machine Learning, SLIIT

## Links
- [Demo video](https://youtu.be/v9Y_4tOEjIc?si=QNnhkrLoR_JKB5yB)
- [Project report](report/project_report.pdf)

## Key results
- 5 segments: 3 registered-customer segments (VIP / Core-Loyal, Dormant / At-Risk, Recent / Occasional) and 2 guest-order segments (Small, Bulk)
- K-Means silhouette: 0.422 for customers, 0.561 for guest orders
- 26,190 association rules mined across the segments

## How to run
1. `pip install -r requirements.txt`
2. Open `Customer_Segmentation_and_Product_Affinity_Pipeline.ipynb` in Jupyter or Colab and run all cells.

Dataset: [Online Retail (UCI)](https://archive.ics.uci.edu/dataset/352/online-retail), included in `data/`.