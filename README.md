# Unsupervised Learning: Segmentation at Scale

## Objective

I use ten World Bank development indicators for 209 economies to examine how countries group together and choose an appropriate number of clusters.

## Methodology

- I identified three errors in the original pipeline: unscaled indicators, silhouette scores calculated using old cluster labels, and choosing k only by the smallest within-cluster sum of squares (WCSS).
- I filled missing values with each indicator’s median and standardized the ten indicators.
- I used evaluate_k_range() to compare K-Means results for k = 2 through 8, using ten initializations and a random seed of 42.
- I compared silhouette scores, the WCSS curve, cluster profiles and World Bank income groups.

## Key Findings

The corrected silhouette scores ranged from 0.1846 to 0.2729, with the highest score at k = 2. I chose two clusters because they had the strongest separation among the options tested, while the WCSS curve did not show a clear reason to select more groups.

The clusters broadly separated economies with lower and higher development indicators. Median GDP per person was 6,281.8 versus 42,295.2 in purchasing-power-parity international dollars. Median life expectancy was 67.4 versus 78.0 years, and internet use was 41.5% versus 89.5%.

The clusters overlapped with World Bank income groups but did not reproduce the four income categories exactly. Since the silhouette score was modest, I interpret these groups as a useful summary rather than a definitive classification.

## Running the Notebook

Open lab-ch22-completed.ipynb in Google Colab and run the cells in order. The setup cell installs the required packages, and the data-loading cell downloads the saved World Bank dataset.

The original analyst’s incorrect code remains in Part 1 so its results can be compared with the corrected pipeline.
