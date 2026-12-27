# Report draft - Martim (Introduction and Methodology)

> Working draft, not final text. Rewrite in your own words before it goes into the report. `[...]` marks what depends on the rest of the group.
> Every number comes from `notebooks/drafts/clustering_martim.ipynb`.

## Introduction (max. 1 page)

ACDC wants to know which groups of members it has, so that marketing, services and loyalty offers can be different for each one. Our exploratory analysis (Deliverable 1) suggested that members differ in how they use the space, in how much they spend and in how long they stay, and not in age or gender. This report tests that idea with three perspectives (value, behavior and lifecycle) and merges them into one segmentation.

**What we corrected since Deliverable 1**

- **The same person with two IDs.** We had only removed 15 exact copies. Comparing members who joined on the same day, we found 430 more records that differ from another member in at most 1 of 28 fields. No visits or revenue were added up, since the copies repeat the same activity. The base goes from 15,108 to 14,678 members and total revenue falls 2.7%, because it was being counted twice.
- **Missing values.** They are not missing completely at random. Lifetime value is empty or invalid for 18.4% of the members, more often in long memberships, and add-on usage is missing more often in cheaper plans. The links are weak (Cramér's V below 0.2). Lifetime value is estimated from plan and duration, the variables most related to its gaps.
- **Correlations.** We now use Spearman, because most variables are strongly skewed, and leave out boolean variables.

**Features.** Totals mostly measure how long someone has been a member, so we use monthly rates and ratios. The main ones are revenue per month, revenue compared with the plan price, and add-on hours per month.

## Methodology (max. 2 pages)

**Feature selection.** Only continuous and count variables enter the algorithms. Plan, country, industry, gender and yes/no variables are used afterwards to describe the segments. Inside a perspective, when two features had a Spearman correlation above 0.8, we kept one.

| Perspective | Features |
|---|---|
| Value | revenue per month, revenue compared with the plan price |
| Behavior | weekly visits, add-on hours per month, guest passes per month, number of add-ons |
| Lifecycle | days as a member, days since the last visit, renewals |

[confirm the final list with the group]

**Preparation.** Six skewed features were compressed with a logarithm, and all features were standardized, because the algorithms compare distances.

**Unusual members.** An Isolation Forest flagged 147 members (1%). They look like valuable heavy users of add-ons and not errors, so we keep them. They do not take part in the fit, and are assigned to a segment afterwards.

**Algorithms.** Each perspective compares K-Means with hierarchical clustering. For the lifecycle perspective we also tested four linkage methods, of which Ward explained the most variance, and a Gaussian Mixture, which was not suitable.

**Number of clusters.** We tested 2 to 8 clusters with inertia, R², silhouette, Calinski-Harabasz and Davies-Bouldin. We then checked whether the best options were stable with other random seeds and with samples of 80% of the members. We preferred a stable solution that we could explain over a slightly better score.

**Example: lifecycle perspective**

| | K-Means, 5 clusters | Ward, 5 clusters |
|---|---|---|
| Variance explained (R²) | 0.78 | 0.74 |
| Silhouette | 0.47 | 0.40 |
| Agreement on 80% samples (1 = identical) | 0.996 | 0.77 |

[same table for Value and Behavior]

**Merging the perspectives.** [Matilde: hierarchical clustering on the centroids of the combined labels]

**Significance.** With more than 14,000 members, almost any difference is statistically significant, so we report the size of the effect next to each test.

## Input for Results & Validation: lifecycle

| Cluster | Members | Revenue | Still members | Main trait |
|---|---|---|---|---|
| Short stays | 33% | 4% | 13% | About 2 months, no renewals |
| Stayed, no renewal | 17% | 15% | 17% | About one year, no renewals |
| Early renewers | 23% | 13% | 21% | About 10 months, already renewed |
| Long-term regulars | 17% | 48% | 24% | More than 2 years, almost 4 visits a week |
| Dormant members | 11% | 21% | 93% | More than 2 years, 6 months without a visit |

**Limitations to mention**

- The limits between stayed without renewal, early renewers and long-term regulars are not sharp (silhouette of about 0.33).
- Lifetime value is estimated for 18.4% of the members (25% of the dormant ones). They get exactly the plan price, so their extra spending is unknown.
- The data does not show payments, so we cannot confirm that dormant members are still paying.
- Short stays include members who had just joined and may still stay.
- Total revenue grows with time, so long memberships have a higher share by construction.
- Members who joined between January and September 2023 are 22% of short stays. The clusters barely change without them (agreement of 0.98).
- Missing values that depend on the hidden value itself (MNAR) cannot be tested.

## AI Usage Statement: input from Martim

- **Claude (Claude Code):** work plan v3, code of `clustering_martim.ipynb` (duplicates, missing values, preparation, anomalies and lifecycle clustering), first version of its interpretations, and this draft.
- [Martim: what you reviewed, changed and decided]
