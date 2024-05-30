
## Index
0. [References](#topic-0)
1. [K-Means Clustering](#topic-1)
2. [Hierarchical Clustering ](#topic-2)
3. [DBScan Clustering ](#topic-3)
4. [Decision Tree](#topic-4)
5. [Decision Tree Numerical ](#topic-5)
51. [Decision Tree Overfitting ](#topic-51)
    - [overfittin_decision_tree.pdf](https://github.com/NCU-PHD-CSE/Public/files/15446486/overfittin_decision_tree.pdf)
    - [decisiontree.pptx](https://github.com/NCU-PHD-CSE/Public/files/15446487/decisiontree.pptx)
    - [decisiontree (1).pptx](https://github.com/NCU-PHD-CSE/Public/files/15446488/decisiontree.1.pptx)
    - [decision_tree.pdf](https://github.com/NCU-PHD-CSE/Public/files/15446489/decision_tree.pdf)
6. [Ensemble Method ](#topic-6)
7. [Feature Selection and Feature Extraction ](#topic-7)
8. [Entropy, Information Gain, Gini Index and Splitting attribute ](#topic-8)
9. [Data Normalization and Scaling Techniques ](#topic-9)
10. [Linear Regression Assumption](#topic-10)
11. [R squared and Adjusted R Squared](#topic-11)
12. [Support Vector Machine](#topic-12)
13. [Linear Regression](#topic-13)
14. [Principle Component Analysis(PCA)](#topic-14)
---

## Topic 0
### References
[01 Numericals_clustering 2.pdf](https://github.com/NCU-PHD-CSE/Public/files/15442206/01.Numericals_clustering.2.pdf)

[02 K-means Applications.pdf](https://github.com/NCU-PHD-CSE/Public/files/15441717/02.K-means.Applications.pdf)

[03 Choosing Cluster Size-1.pdf](https://github.com/NCU-PHD-CSE/Public/files/15441919/03.Choosing.Cluster.Size-1.pdf)

[04_silhouttee.pptx](https://github.com/NCU-PHD-CSE/Public/files/15441920/04_silhouttee.pptx)

[k-means_final.pptx](https://github.com/NCU-PHD-CSE/Public/files/15441924/k-means_final.pptx)

[clustering dbscan.pdf](https://github.com/NCU-PHD-CSE/Public/files/15441922/clustering.dbscan.pdf)

[L3_Introduction_clusteringNCU.pptx](https://github.com/NCU-PHD-CSE/Public/files/15441926/L3_Introduction_clusteringNCU.pptx)

[L5_Hierarchical_clusteringNCU.pptx](https://github.com/NCU-PHD-CSE/Public/files/15441940/L5_Hierarchical_clusteringNCU.pptx)

[L8_DB Scan.pptx](https://github.com/NCU-PHD-CSE/Public/files/15441941/L8_DB.Scan.pptx)

[Numericals_clustering.docx](https://github.com/NCU-PHD-CSE/Public/files/15441942/Numericals_clustering.docx)


## Topic 1
### K-Means
[Video ](https://www.youtube.com/watch?v=2PHC4djQlsA)



K-means clustering is a popular algorithm used to group similar items into clusters. Here’s a simple explanation:

1. **Goal**: The goal of K-means clustering is to divide a set of items (like data points) into K groups (clusters) where each item belongs to the cluster with the nearest mean value.

2. **Steps**:
   - **Choose K**: Decide how many clusters (K) you want.
   - **Initialize Centroids**: Randomly place K points (called centroids) in the data space. These centroids represent the center of the clusters.
   - **Assign Items to Clusters**: Each item in the data set is assigned to the nearest centroid, forming K clusters.
   - **Update Centroids**: Calculate the mean of all items in each cluster to find the new centroid for each cluster.
   - **Repeat**: Reassign items to the nearest centroid and update centroids repeatedly until the centroids no longer change significantly or a set number of iterations is reached.

3. **Outcome**: By the end of the process, you have K clusters where items in the same cluster are similar to each other and different from those in other clusters.

### Example

Imagine you have a bunch of fruits, and you want to group them by size and sweetness:

1. **Choose K**: You decide to create 3 groups.
2. **Initialize Centroids**: Start by placing 3 random centroids in the space.
3. **Assign Items to Clusters**: Each fruit is assigned to the nearest centroid based on size and sweetness.
4. **Update Centroids**: Calculate the average size and sweetness of fruits in each cluster to update the centroids.
5. **Repeat**: Reassign fruits and update centroids until the groups stabilize.

By following these steps, you end up with 3 groups of fruits where each group has fruits that are similar in size and sweetness.

![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/a0ee3ab3-8671-4872-9099-a5181e797dc6)

![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/8092417d-f788-41c1-82b8-b55d6425034f)

![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/ac0b1c39-9bb2-49f3-aec4-4d46a2725444)

![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/c32b131f-ee94-4616-ad78-80d4739c7383)

![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/54a62d57-b452-440c-82b6-04c5a366a1e3)


![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/b72735f7-80d9-407a-a4a5-0581a7a71f35)
![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/f64a7e08-1da0-4cce-8f1c-2193235f09d0)
![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/9beea0e1-9596-40ed-9f5f-8ceb98e14216)
![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/4e7151f8-3a2a-4e92-a1f6-3a3a292086c7)

![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/86ded410-7ab8-46c6-bb7b-c7236093dfdd)
![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/6d92623a-2cc8-4b9d-8912-2c6af4e66a77)
![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/debc84b0-c200-4625-9389-c9ed89d5eae6)

<img width="749" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/5e78b53b-fb1f-423a-bff7-d4eb876e96ef">
<img width="795" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/cb2ceeff-75f7-46e4-9723-1fbc76113155">
<img width="754" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/fecfe935-399b-4ecb-9940-93c152fbda27">

<img width="775" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/9d5c4cd5-fde8-4161-abe9-f042dc3a3f48">
<img width="752" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/e0b7d9ab-03ce-41f6-ba85-7d7e4f04db9b">



## Topic 2
### Hierarchical Clustering
Hierarchical clustering is another popular method for clustering data, which builds a hierarchy of clusters. There are two main types: **agglomerative** (bottom-up) and **divisive** (top-down). We'll focus on agglomerative clustering, which is more commonly used.

### Agglomerative Hierarchical Clustering

**Goal**: To create a tree of clusters, known as a dendrogram, which shows the hierarchical relationships between clusters.

#### Steps:

1. **Start with Individual Points**: Treat each data point as its own cluster.
2. **Merge Clusters**: Find the two closest clusters and merge them into one cluster.
3. **Repeat**: Continue merging the closest clusters until all points are in a single cluster.

### Example with Numerical Data

Let's go through an example using the same data points from the K-means example:

- A (1, 1)
- B (1.5, 2)
- C (3, 4)
- D (5, 7)
- E (3.5, 5)
- F (4.5, 5)

### Step-by-Step Process

#### Step 1: Start with Individual Clusters
Initially, each point is its own cluster:

- Cluster 1: A (1, 1)
- Cluster 2: B (1.5, 2)
- Cluster 3: C (3, 4)
- Cluster 4: D (5, 7)
- Cluster 5: E (3.5, 5)
- Cluster 6: F (4.5, 5)

#### Step 2: Calculate Distances
Calculate the distances between all pairs of clusters. We'll use Euclidean distance for simplicity.

- Distance between A and B: \( \sqrt{(1-1.5)^2 + (1-2)^2} = \sqrt{0.25 + 1} = \sqrt{1.25} \approx 1.12 \)
- Distance between A and C: \( \sqrt{(1-3)^2 + (1-4)^2} = \sqrt{4 + 9} = \sqrt{13} \approx 3.61 \)
- Distance between A and D: \( \sqrt{(1-5)^2 + (1-7)^2} = \sqrt{16 + 36} = \sqrt{52} \approx 7.21 \)
- And so on...

#### Step 3: Merge Closest Clusters
The closest clusters are A and B (distance 1.12). Merge them:

- New Cluster 1: {A, B} with centroid at \(( \frac{1+1.5}{2}, \frac{1+2}{2} ) = (1.25, 1.5)\)

#### Step 4: Recalculate Distances
Recalculate distances between the new cluster and all remaining clusters:

- Distance between {A, B} and C: \( \sqrt{(1.25-3)^2 + (1.5-4)^2} = \sqrt{3.0625 + 6.25} = \sqrt{9.3125} \approx 3.05 \)
- Distance between {A, B} and D: \( \sqrt{(1.25-5)^2 + (1.5-7)^2} = \sqrt{14.0625 + 30.25} = \sqrt{44.3125} \approx 6.66 \)
- And so on...

#### Step 5: Merge Next Closest Clusters
The next closest clusters are {A, B} and C (distance 3.05). Merge them:

- New Cluster 2: {A, B, C} with centroid at \( ( \frac{1+1.5+3}{3}, \frac{1+2+4}{3} ) = (1.83, 2.33)\)

#### Step 6: Continue Merging
Repeat this process until all points are merged into a single cluster.

#### Final Clusters and Dendrogram

After several iterations, you will have a hierarchy of clusters. The dendrogram will look something like this:

```
        __________ {A, B, C, D, E, F}
       /          \
    {A, B, C}   {D, E, F}
     /    \       /   \
 {A, B}   C   {E, F}   D
  /   \           /   \
 A     B         E     F
```

### Summary

- **Agglomerative Hierarchical Clustering** starts with individual points and merges the closest pairs of clusters step-by-step.
- The process continues until all points are in a single cluster.
- The result is a dendrogram, which illustrates the hierarchical relationships between clusters, showing how clusters are nested within each other at various levels.

This method is useful for understanding the structure of data and can help in visualizing the relationships between different data points.

<img width="770" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/8cafd5c1-e852-47ad-a9f2-57f4b6077c7a">
<img width="774" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/87b549e4-61a3-412c-8fc9-d6601f77a23e">
<img width="788" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/5b882a35-40b0-4436-b2d7-203075ff18b0">
<img width="781" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/c2f7039a-6b4c-4ac3-831f-d3ed66e310d6">
<img width="768" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/c294d09f-47af-44b5-b815-83cbfdb9a2d1">
<img width="778" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/ad8c4a7d-09bd-4535-bacc-5559a2b98a0a">
<img width="767" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/08275a89-730c-4255-9104-610c98808732">
<img width="776" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/9db88047-764a-43a6-a260-d747c4674829">

![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/df6b11c6-1730-401b-89e5-48a83eb54e13)


## Topic 3
### DB Scan

### What is DBSCAN?

DBSCAN stands for **Density-Based Spatial Clustering of Applications with Noise**. It's a clustering algorithm that groups together points that are close to each other based on distance and density, and it can find clusters of varying shapes and sizes. Unlike K-means, it doesn't require you to specify the number of clusters in advance.

### Key Concepts

- **Core Point**: A point with at least a minimum number of neighboring points (within a specified distance).
- **Border Point**: A point that has fewer neighbors than the minimum number but is within the distance of a core point.
- **Noise Point**: A point that is neither a core point nor a border point; it's an outlier.

### Parameters

- **Epsilon (ε)**: The maximum distance between two points to consider them as neighbors.
- **MinPts**: The minimum number of points required to form a dense region (a cluster).

### Example

Imagine we have the following data points on a 2D plane:

- A (1, 2)
- B (2, 2)
- C (2, 3)
- D (8, 7)
- E (8, 8)
- F (25, 80)

Let's run DBSCAN with ε = 2 and MinPts = 2.

### Step-by-Step Process

#### Step 1: Identify Core Points

- **A** has 2 neighbors within distance 2: B and C (so A is a core point).
- **B** has 2 neighbors within distance 2: A and C (so B is a core point).
- **C** has 2 neighbors within distance 2: A and B (so C is a core point).
- **D** has 1 neighbor within distance 2: E (so D is not a core point).
- **E** has 1 neighbor within distance 2: D (so E is not a core point).
- **F** has no neighbors within distance 2 (so F is not a core point).

#### Step 2: Form Clusters

- Start with a core point, say A. All points within distance 2 of A are B and C. Since A, B, and C are all core points and they are close to each other, they form a cluster.
- Move to the next core point that is not yet part of a cluster. In this case, B and C are already in the cluster with A, so there are no new core points to start a new cluster.

#### Step 3: Identify Noise

- Points D, E, and F are not core points and do not have enough neighbors to form their own clusters. They are considered noise or outliers.

### Result

After running DBSCAN, we have:

- **Cluster 1**: {A, B, C}
- **Noise**: {D, E, F}

### Summary

1. **Core Points** are identified based on ε and MinPts.
2. **Clusters** are formed by connecting core points and their neighbors.
3. **Noise Points** are points that don't belong to any cluster.

### Visualization

Here's how the clusters and noise points look:

```
Cluster 1:   Noise:
A (1,2)      D (8,7)
B (2,2)      E (8,8)
C (2,3)      F (25,80)
```

DBSCAN is useful because it can find clusters of arbitrary shapes and is good at identifying noise (outliers), which other algorithms like K-means might struggle with.

<img width="777" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/7e08a144-224e-4807-a47d-e8d800367a78">

![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/dabe10e8-614f-46d9-9d90-ed5221e87fae)
![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/35dd41b8-42e1-48f2-a1ba-08c93209e2e1)
![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/22c5204f-f085-43f9-8a86-7a086a4528f0)
![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/8a262147-77bf-45d9-acba-a3c83144db0d)
![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/8f5254b7-5225-4233-9510-706cb64c28d3)
![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/2b44a479-0ec5-4562-a4e7-cf467aea7094)
![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/dd85a619-d677-4b34-98ec-2adc68716123)
![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/e467b119-92e5-4d0e-be10-f9b5dc328f8b)
![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/953ce003-6ccb-4f3e-ba39-718ad3b40872)
![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/a89cbfc9-8c8a-41a3-9301-920684f6ef50)

### Numerical

https://youtu.be/-p354tQsKrs?si=IDXVYoOThqr_5NIe

<img width="834" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/b38ab11d-b993-4ae3-b4ac-430ed376bbc9">
<img width="834" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/c129a26b-da96-41b8-aebd-b5bdc644469e">
<img width="834" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/526c21b8-4c47-498c-9a42-4053b4e36d62">

<img width="834" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/fb6e146d-ba07-4aef-b309-926c518e6f36">

## Topic 4
### Decision Tree Understanding

### What is a Decision Tree?

A decision tree is a model used in machine learning that helps make decisions by splitting data into branches based on certain criteria. It looks like a tree with nodes and branches, where:

- **Nodes** represent decisions or tests based on the data.
- **Branches** represent the outcomes of those decisions.
- **Leaves** represent the final decision or classification.

### How Does a Decision Tree Work?

1. **Start at the Root**: Begin at the top of the tree (the root node).
2. **Ask a Question**: At each node, ask a question based on one of the features (attributes) of the data.
3. **Follow the Branch**: Based on the answer, follow the branch to the next node.
4. **Repeat**: Continue this process until you reach a leaf node.
5. **Make a Decision**: The leaf node gives you the final decision or classification.

### Example

Let's use a simple example of a decision tree to decide whether to play outside based on the weather.

#### Data
We have the following data points:

| Weather   | Temperature | Play Outside |
|-----------|-------------|--------------|
| Sunny     | Hot         | No           |
| Sunny     | Warm        | Yes          |
| Rainy     | Cold        | No           |
| Rainy     | Warm        | No           |
| Overcast  | Cold        | Yes          |
| Overcast  | Warm        | Yes          |

### Step-by-Step Process

#### Step 1: Choose the First Question
We start by asking a question that splits the data into different groups. A good first question might be about the weather.

#### Step 2: Split the Data
We split the data based on the answer to the question "What is the weather?"

- **Sunny**
  - Hot: No
  - Warm: Yes
- **Rainy**
  - Cold: No
  - Warm: No
- **Overcast**
  - Cold: Yes
  - Warm: Yes

#### Step 3: Ask More Questions
For each branch, we can ask another question. For the "Sunny" branch, we might ask about the temperature.

#### Step 4: Create the Tree
Based on the answers, we create the decision tree:

```
      Weather?
     /     |     \
Sunny   Rainy   Overcast
 / \      |        |
Hot Warm Cold     Cold/Warm
 |   |     |         |
No  Yes   No        Yes
```

### Explanation of the Tree

- If the weather is **Sunny** and the temperature is **Hot**, the decision is **No** (don't play outside).
- If the weather is **Sunny** and the temperature is **Warm**, the decision is **Yes** (play outside).
- If the weather is **Rainy**, regardless of the temperature, the decision is **No**.
- If the weather is **Overcast**, regardless of the temperature, the decision is **Yes**.

### Summary

A decision tree uses a series of questions to split the data and make decisions. Each node in the tree represents a question, and each leaf represents a final decision. Decision trees are intuitive and easy to interpret, making them useful for various decision-making tasks.



### Decision Tree Numerical
Let's solve a numerical example step-by-step using a decision tree. We'll use a simple dataset to predict whether a person will buy a computer based on three features: Age, Income, and Student status.

### Step-by-Step Instructions

#### Dataset

| Age   | Income  | Student | Buys Computer |
|-------|---------|---------|---------------|
| <=30  | High    | No      | No            |
| <=30  | High    | Yes     | No            |
| 31-40 | High    | No      | Yes           |
| >40   | Medium  | No      | Yes           |
| >40   | Low     | Yes     | Yes           |
| >40   | Low     | No      | No            |
| 31-40 | Low     | Yes     | Yes           |
| <=30  | Medium  | No      | No            |
| <=30  | Low     | Yes     | Yes           |
| >40   | Medium  | Yes     | Yes           |
| <=30  | Medium  | Yes     | Yes           |
| 31-40 | Medium  | No      | Yes           |

### Step 1: Calculate the Entropy of the Target (Buys Computer)

Entropy measures the impurity or randomness in the dataset. First, we need to calculate the entropy of the target attribute.

- **Buys Computer (Yes)**: 7 out of 12
- **Buys Computer (No)**: 5 out of 12

![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/2b8ffddf-6fac-4305-9b37-b7ad7e3fc41b)

\[ 
Entropy(S) = - \left( \frac{7}{12} \log_2 \frac{7}{12} \right) - \left( \frac{5}{12} \log_2 \frac{5}{12} \right) \approx 0.979 
\]

### Step 2: Calculate the Entropy for Each Feature

We'll calculate the entropy for each feature to decide the best attribute to split on.

#### Feature: Age

- **<=30**: 5 instances (2 Yes, 3 No)
- **31-40**: 3 instances (3 Yes, 0 No)
- **>40**: 4 instances (2 Yes, 2 No)

Calculate the entropy for each subset:

![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/c458ba81-bf79-45fd-84c4-a59fb117e309)

Calculate the weighted average entropy for Age:
![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/42a0f17f-4ead-43f8-8486-c285b598c9e5)



#### Feature: Income

- **High**: 4 instances (2 Yes, 2 No)
- **Medium**: 4 instances (4 Yes, 0 No)
- **Low**: 4 instances (3 Yes, 1 No)

Calculate the entropy for each subset:

![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/1440bf9d-b210-4292-b1eb-6eb315b3f8e5)

Calculate the weighted average entropy for Income:

![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/fc0ee362-3d00-4e97-a48b-77840eb1a376)

#### Feature: Student

- **Yes**: 6 instances (5 Yes, 1 No)
- **No**: 6 instances (2 Yes, 4 No)

Calculate the entropy for each subset:

![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/a5e09a89-48bf-41b1-8355-4092053e05e7)

Calculate the weighted average entropy for Student:

![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/4a13f474-ea7a-46c7-9121-fed5827ea997)

### Step 3: Choose the Best Feature to Split

Compare the entropies calculated:

- Entropy(Age) ≈ 0.696
- Entropy(Income) ≈ 0.673
- Entropy(Student) ≈ 0.784

The feature with the lowest entropy is **Income**.

### Step 4: Split the Data Based on Income

Create branches based on Income:

- **High**: 4 instances (2 Yes, 2 No)
- **Medium**: 4 instances (4 Yes, 0 No)
- **Low**: 4 instances (3 Yes, 1 No)

```
        Income?
       /   |   \
     High Medium Low
    /       |       \
Yes/No     Yes       Yes/No
```

### Step 5: Further Splitting

#### Split "High" Branch
For the "High" branch, we can use Age or Student. Let's choose Age for simplicity:

- **<=30**: 2 instances (0 Yes, 2 No)
- **31-40**: 1 instance (1 Yes, 0 No)
- **>40**: 1 instance (1 Yes, 0 No)

```
        Age?
       /  |  \
   <=30 31-40 >40
    No   Yes  Yes
```

#### Split "Low" Branch
For the "Low" branch, we can use Age or Student. Let's choose Student:

- **Yes**: 2 instances (2 Yes, 0 No)
- **No**: 2 instances (1 Yes, 1 No)

```
        Student?
       /      \
      Yes      No
     Yes     Yes/No
```

### Final Decision Tree

Combining all splits, the final decision tree is:

```
             Income?
       /      |         \
    High   Medium      Low
   /   |   \     |     /   \
<=30 31-40 >40  Yes  Yes   Student?
  |     |    |          |         /   \
 No  Yes  Yes       Yes      Yes   Yes/No
                            (Yes)
                            (No)
```

### Summary

1. **Calculate Entropy**: Find the entropy of the target attribute and each feature.
2. **Choose Feature**: Select the feature with the lowest entropy to split on.
3. **Split Data**: Divide the data based on the selected feature.
4. **Repeat**: Continue splitting each branch until all branches lead to a clear decision.

This process builds a decision tree that can be used to classify new data points by following the path from the root to the leaf nodes.

<img width="797" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/1a78a857-9b23-4044-ac8e-aae30be8d96a">
<img width="778" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/3062b84a-96a9-4b3d-a0ad-2b8b1d7e53b6">
<img width="778" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/d03910a6-4fd4-460e-8efd-e384bbae324e">
<img width="788" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/891a6f56-40fd-429e-a4ce-51233f0692df">
<img width="710" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/7aba8303-e143-4fc5-ace4-8afd514b1a81">
<img width="575" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/31f3cf94-83e0-487d-92df-d8cdc90f8ec3">
<img width="705" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/fc1aca09-5605-4095-affd-ae1a8c5edf8f">

## Topic 5
### Decision Tree Numerical
<img width="777" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/357e4bea-59a7-4537-a80e-e0045b9cb4ec">
<img width="767" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/528852d9-bfe3-430e-8306-c65f216b86c6">
<img width="784" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/a47a5a55-ee19-43d2-848e-c4d788f4851a">
<img width="756" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/f6e870a8-03f3-4bb9-b466-f3f24b619a28">
<img width="777" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/1f591bb2-fd0b-4165-ab9a-343625669f38">
<img width="776" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/f087a514-bcad-4b00-b8aa-b6c2fbf81dde">
<img width="786" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/3ddaf68e-6fe0-4de8-aa38-02e29d63d6ba">
<img width="779" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/ba4aabc8-b8d3-4086-90ca-b02e70675a1e">
<img width="771" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/e4935dc1-467d-4802-862f-cb2ed71594e5">
<img width="782" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/c53b56a0-9748-4ed0-a00b-902a644b2a94">


## Topic 51
### Decision Tree Overfitting 
### Overfitting in Decision Trees

**Overfitting** in decision trees occurs when the model learns not only the underlying patterns in the training data but also the noise and random fluctuations. This means the decision tree becomes too complex, fitting the training data very well but performing poorly on new, unseen data.

Think of overfitting like memorizing answers to a specific set of questions for a test, rather than understanding the concepts. If the test questions change slightly, you struggle because you haven't really learned the material—you've just memorized the answers.

### Why Decision Trees Overfit

- **Depth of the Tree**: If the tree is too deep, it will capture too many details specific to the training data, including noise.
- **Too Many Branches**: A tree with too many branches can end up splitting the data until each leaf (end node) contains very few samples, leading to a model that is too tailored to the training set.
- **Small Data Samples**: When there's not enough data, the decision tree might fit the specific characteristics of the training data instead of general patterns.

### Steps to Avoid Overfitting

1. **Pruning the Tree**: Pruning involves cutting back the tree after it has been grown to its full depth. This can be done in two ways:
   - **Pre-Pruning (Early Stopping)**: Stop the growth of the tree early based on a criterion like maximum depth, minimum samples per leaf, or minimum information gain.
   - **Post-Pruning**: Allow the tree to grow fully and then remove branches that provide little power in predicting target variables.

2. **Setting Constraints**:
   - **Max Depth**: Limit the depth of the tree. A shallower tree is less likely to overfit.
   - **Min Samples Split**: Set a minimum number of samples required to split an internal node.
   - **Min Samples Leaf**: Ensure that each leaf has a minimum number of samples.
   - **Max Leaf Nodes**: Limit the number of leaf nodes in the tree.

3. **Use Ensemble Methods**:
   - **Bagging (e.g., Random Forest)**: Build multiple decision trees on different subsets of the data and average their predictions to reduce variance.
   - **Boosting**: Sequentially build trees where each tree corrects the errors of the previous ones, aiming to improve performance without overfitting.

4. **Cross-Validation**:
   - Split the data into training and validation sets multiple times to ensure that the model performs well on unseen data.
   - Use techniques like k-fold cross-validation to better assess the model's performance.

5. **Regularization**:
   - Add penalties for having too many splits in the tree. Regularization methods help to keep the tree simpler and less likely to overfit.

6. **Use More Data**:
   - Having more data can help the model generalize better, reducing the likelihood of overfitting to specific patterns in a smaller dataset.

### Summary

Overfitting in decision trees happens when the model becomes too complex and specific to the training data, capturing noise instead of general patterns. To avoid overfitting, you can prune the tree, set constraints, use ensemble methods, apply cross-validation, regularize the model, and use more data. These techniques help in creating a more general and robust model that performs well on new, unseen data.




## Topic 6
### Ensemble Method
Ensemble methods in machine learning are techniques that combine the predictions from multiple models to produce a better prediction than any single model. Think of it like asking a group of experts to make a decision rather than relying on just one person. By combining their opinions, you get a more accurate and reliable outcome.

Here's a simple breakdown of how ensemble methods work:

1. **Training Multiple Models**: Instead of training one model, you train several models on your data. These models can be of the same type (like multiple decision trees) or different types (like a mix of decision trees, neural networks, etc.).

2. **Combining Predictions**: Once all models are trained, their predictions are combined. The way predictions are combined depends on the type of ensemble method. The most common ways are:
   - **Averaging**: For regression problems (predicting a continuous value), you can average the predictions of all models.
   - **Voting**: For classification problems (predicting a category), you can use majority voting, where the most common prediction among the models is chosen.

3. **Improving Accuracy**: By combining multiple models, ensemble methods reduce the risk of overfitting (where a model performs well on training data but poorly on new data) and generally provide better performance.

### Types of Ensemble Methods

1. **Bagging (Bootstrap Aggregating)**:
   - **How it works**: Multiple models are trained on different random subsets of the training data (with replacement), and their predictions are averaged (for regression) or voted on (for classification).
   - **Example**: Random Forest, which is an ensemble of decision trees.

2. **Boosting**:
   - **How it works**: Models are trained sequentially, with each new model focusing on the mistakes made by the previous models. The final prediction is a weighted combination of all models.
   - **Example**: AdaBoost, Gradient Boosting.

3. **Stacking**:
   - **How it works**: Multiple models (level 1) are trained on the same data, and their predictions are used as input to a final model (level 2), which makes the final prediction.
   - **Example**: Using different algorithms like decision trees, SVMs, and neural networks as level 1 models and combining them with a logistic regression model as the level 2 model.

### Why Use Ensemble Methods?

1. **Better Accuracy**: They usually perform better than individual models because they can capture a wider variety of patterns in the data.
2. **Robustness**: They are less likely to be affected by the peculiarities of a particular dataset.
3. **Versatility**: They can be applied to a wide range of machine learning problems, including both regression and classification.

### A Simple Example

Imagine you want to predict whether it will rain tomorrow. You ask three different weather apps. Each app looks at different data (like historical weather, humidity, wind patterns) and gives you a prediction. Instead of trusting just one app, you decide to go with the majority vote: if two or more apps say it will rain, you take an umbrella. This is an ensemble method in action: combining multiple predictions to make a more informed decision.

In summary, ensemble methods leverage the strengths of multiple models to improve overall performance, making them a powerful tool in the machine learning toolkit.

Sure, here's a comparison between bagging and boosting in table format:

| **Aspect**                  | **Bagging**                                               | **Boosting**                                               |
|-----------------------------|-----------------------------------------------------------|------------------------------------------------------------|
| **Training Process**        | Trains multiple models independently on random subsets of the data (with replacement) | Trains multiple models sequentially, each correcting the errors of the previous models |
| **Model Independence**      | Models are trained independently                          | Models are trained dependently, each one influenced by the previous models |
| **Combining Predictions**   | Averages predictions for regression or uses majority voting for classification | Uses a weighted sum of the predictions, with better-performing models having more influence |
| **Primary Goal**            | Reduces variance by averaging out the noise from individual models | Reduces bias by focusing on and correcting the errors made by previous models |
| **Typical Example**         | Random Forest                                             | AdaBoost, Gradient Boosting (e.g., XGBoost, LightGBM)       |
| **Advantages**              | - Reduces overfitting<br>- Simple and parallelizable      | - Reduces bias<br>- Often achieves higher accuracy on complex datasets |
| **Disadvantages**           | - Less effective on models with high bias<br>- Might not significantly improve weak models | - More prone to overfitting<br>- Sequential nature makes it harder to parallelize |
| **Use Case**                | When you have high variance in your data and want to improve stability | When you need to boost the performance of weak models by reducing bias |
| **Complexity**              | Generally simpler and easier to implement                 | More complex due to sequential training and weight adjustments |


<img width="760" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/9f0c0a7f-fbed-4a8e-a32e-c3b2173fa0dd">

Boasting

![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/2b08a7f0-43e4-4191-8b93-2e9f5d234838)
![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/6a0b49eb-9986-4544-8d2b-1ab932db45bf)
![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/6a0b49eb-9986-4544-8d2b-1ab932db45bf)

![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/2b08a7f0-43e4-4191-8b93-2e9f5d234838)

![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/ffb4749c-614f-4d23-8110-f1291c391605)


## Topic 7
### Feature Selction and Feature Extraction
### Feature Selection and Feature Extraction in Machine Learning

**Feature Selection** and **Feature Extraction** are two important techniques in machine learning used to improve model performance by reducing the number of input variables.

### Feature Selection

**Feature Selection** involves selecting a subset of relevant features (input variables) from the original set of features. The goal is to choose the most important features that contribute the most to the prediction task, thereby improving model performance, reducing overfitting, and decreasing training time.

#### Methods of Feature Selection

1. **Filter Methods**: Evaluate the relevance of each feature independently of the model and use statistical techniques to select features.
   - **Examples**: Chi-square test, Information Gain, Correlation Coefficient.

2. **Wrapper Methods**: Use a predictive model to evaluate the combination of features and select the best subset based on model performance.
   - **Examples**: Recursive Feature Elimination (RFE), Forward Selection, Backward Elimination.

3. **Embedded Methods**: Perform feature selection as part of the model training process. These methods are built into certain algorithms.
   - **Examples**: Lasso Regression, Ridge Regression, Decision Tree-based methods (e.g., feature importance in Random Forest).

### Feature Extraction

**Feature Extraction** involves transforming the original features into a new set of features. This transformation typically reduces the dimensionality of the data while preserving as much information as possible. The new set of features are often linear or non-linear combinations of the original features.

#### Methods of Feature Extraction

1. **Principal Component Analysis (PCA)**: A linear technique that transforms the original features into a new set of uncorrelated features called principal components. These components are ordered by the amount of variance they capture from the data.
   
2. **Linear Discriminant Analysis (LDA)**: A linear technique used for dimensionality reduction while preserving as much class discriminatory information as possible. It's commonly used in classification tasks.

3. **t-Distributed Stochastic Neighbor Embedding (t-SNE)**: A non-linear technique used for visualizing high-dimensional data by reducing it to two or three dimensions.

4. **Autoencoders**: A type of neural network used to learn efficient representations of data, often for the purpose of dimensionality reduction. The network is trained to encode the input into a lower-dimensional space and then decode it back to the original input.

### Key Differences

| Aspect                 | Feature Selection                                        | Feature Extraction                                         |
|------------------------|----------------------------------------------------------|------------------------------------------------------------|
| **Definition**         | Selecting a subset of relevant features from the original set | Transforming original features into a new set of features  |
| **Goal**               | Reduce the number of features by selecting the most important ones | Reduce dimensionality while preserving information         |
| **Techniques**         | Filter, Wrapper, Embedded                                | PCA, LDA, t-SNE, Autoencoders                              |
| **Result**             | A subset of the original features                        | A new set of features that are combinations or transformations of the original features |
| **Model Dependency**   | Can be independent (Filter methods) or dependent (Wrapper methods) | Generally involves transforming data which is independent of the model |
| **Usage**              | When you have many irrelevant features                   | When you need to reduce dimensionality and capture most of the variance |

### Summary

- **Feature Selection** helps in selecting the most relevant features from the original dataset, improving model interpretability and performance.
- **Feature Extraction** transforms the original features into a new, often lower-dimensional, set of features that still retains the essential information from the original data.

Both techniques aim to enhance model performance, reduce computational cost, and mitigate the risk of overfitting.


Here's a diagram that illustrates the concepts of feature selection and feature extraction in machine learning:

![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/c1d4e131-4f1b-4e41-8a02-f0d24b5e1763)


- **Original Features**: These are the initial set of features or input variables in your dataset (shown as blue circles).

- **Feature Selection**: This process selects a subset of relevant features from the original set. It uses techniques like filter methods, wrapper methods, and embedded methods to identify the most important features (shown as green circles).

- **Feature Extraction**: This process transforms the original features into a new set of features, often with reduced dimensionality. Techniques include PCA, LDA, t-SNE, and autoencoders, which create new features that retain essential information from the original data (shown as red circles).


![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/1f445f53-379d-42e0-b94a-fba754052948)

https://youtu.be/YRCLmV4t9lI?si=SdbdqcAU-aDhXOPt

![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/444da565-0e4d-4229-9209-c8734c0f611e)
![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/679c269d-04b5-492f-8ce4-ffdd9a5e1d36)
![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/bc76837d-f4b9-4f05-b09e-fca83acb5ca5)
![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/048ae488-fbdf-4ae2-a623-1e1e9053c03f)
![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/d068c947-fc9b-4af9-82a9-b67f5dda890b)



## Topic 8
### Entropy, Information Gain, Gini Index and Splitting attribute
![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/b4ba11b3-2fd5-4df6-a1d4-fb61364447a1)

![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/de143083-2f6b-4d7c-b623-6024ea63677b)

![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/e65a6127-3846-466e-bfe6-9124e81ab637)

![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/3ba9b6a0-b2fd-41ea-a4a2-4ebf4be15f35)

![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/05ddfed3-3f5b-48b5-afdc-e1bade516c88)

![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/053908e2-bf1d-47f0-ab16-eca1dffa2587)


### Gini Index
![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/7874030e-641f-4921-b5dc-31de5619a6a1)

![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/2762c01d-46d7-4641-8604-f64743f5ed98)

![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/8e5b3a70-6c0c-43a4-b6e8-230099dfc54c)


![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/7a7c08e2-c368-4a88-9a18-1f31b420bcd8)

![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/83b1390c-bfe6-402b-8d16-69148cf4b6ec)





## Topic 9
### Data Normalization and Scaling Techniques

| **Normalization Method**          | **Formula**                                       | **Description**                                                                                                      |
|-----------------------------------|---------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| **Min-Max Normalization**         | \( x' = \frac{x - \min(x)}{\max(x) - \min(x)} \)  | Rescales the feature to a fixed range, usually [0, 1], by subtracting the minimum value and dividing by the range.   |
| **Z-Score Normalization (Standardization)** | \( x' = \frac{x - \mu}{\sigma} \)                  | Rescales the data based on the mean (μ) and standard deviation (σ) to have a mean of 0 and a standard deviation of 1.|
| **Decimal Scaling Normalization** | \( x' = \frac{x}{10^j} \)                         | Normalizes data by moving the decimal point of values, where \( j \) is the smallest integer making \( \max(|x'|) < 1 \).|
| **Mean Normalization**            | \( x' = \frac{x - \text{mean}(x)}{\max(x) - \min(x)} \) | Adjusts values so the feature's mean is centered at 0 and the values are scaled by the feature's range.              |
| **Unit Vector Normalization**     | \( x' = \frac{x}{||x||} \)                        | Scales the feature vector to have a unit norm, commonly used in vector space transformations.                        |

### Importance of Normalization

| **Benefit**                      | **Description**                                                                                                 |
|----------------------------------|-----------------------------------------------------------------------------------------------------------------|
| **Improves Algorithm Performance** | Ensures data is on a comparable scale, so no single feature dominates.                                          |
| **Speeds Up Convergence**        | Helps optimization algorithms converge faster by ensuring equal contribution from all features.                |
| **Enhances Interpretability**    | Makes data easier to understand, especially when visualizing or comparing different datasets.                   |
| **Prevents Numerical Instability** | Avoids issues in algorithms involving matrix operations by keeping values within a manageable range.            |

### Applications

| **Application**                  | **Description**                                                                                                 |
|----------------------------------|-----------------------------------------------------------------------------------------------------------------|
| **Machine Learning**             | Ensures equal contribution from all features during model training.                                             |
| **Data Visualization**           | Creates clear and meaningful visual representations of data.                                                    |
| **Data Integration**             | Facilitates combining datasets from different sources with different units or scales.                           |


<img width="713" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/a1cd1522-336f-412f-b14f-9935afe2056d">
<img width="658" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/e790d199-eb2e-4c32-ad45-654b09bf9fbf">
<img width="724" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/27e95466-6e3a-4030-b89f-c15018758137">
<img width="731" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/490e4f11-7881-408e-a86a-80a16c26c9bb">

## Topic 10
### Linear Regression Assumption 
Here are the key assumptions of linear regression.

### 1. **Linearity**
- **What it means:** The relationship between the independent variable(s) (X) and the dependent variable (Y) is a straight line.
- **Why it's important:** It ensures that the model accurately captures the trend in the data.
- **Example:** If you plot hours studied (X) against test scores (Y), the points should roughly form a straight line.

### 2. **Independence/Multi-colinearity**
- **What it means:** The data points (observations) are independent of each other. One data point does not influence another.
- **Why it's important:** It ensures that the model's predictions are reliable and not biased by relationships between data points.
- **Example:** Test scores of students should not be influenced by each other.

### 3. **Homoscedasticity**
- **What it means:** The spread (variability) of the residuals (errors) should be constant across all levels of the independent variable(s).
- **Why it's important:** It ensures that the model’s predictions are equally accurate for all values of the independent variables.
- **Example:** The difference between actual and predicted test scores should be similar, whether a student studies for 1 hour or 10 hours.

### 4. **No Perfect Multicollinearity**
- **What it means:** The independent variables (predictors) should not be too highly correlated with each other.
- **Why it's important:** It ensures that each predictor adds unique information to the model.
- **Example:** If you’re predicting test scores using both hours studied and hours slept, these two predictors should not be too closely related.

### 5. **Normality of Residuals**
- **What it means:** The residuals (errors) should be roughly normally distributed.
- **Why it's important:** It ensures that the model’s predictions and inferences are valid.
- **Example:** If you plot the errors from your predictions, they should form a bell-shaped curve.


<img width="610" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/7a256739-8fe2-4a01-9632-fcdce9ceea31">
<img width="580" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/5d5d8480-7f2b-4fa8-9f28-902b6663ed20">

## Topic 11
### R squared and Adjusted R Squared

### R-squared

1. **What is it?**
   - R-squared (also written as R²) is a statistic that tells you how well data points fit a line or curve in regression analysis.

2. **How is it interpreted?**
   - It is expressed as a percentage.
   - An R-squared of 100% means that the model explains all the variability of the response data around its mean.
   - An R-squared of 0% means that the model does not explain any of the variability of the response data around its mean.

3. **In simpler terms:**
   - Think of R-squared as a measure of how close the data are to the fitted regression line.
   - If R-squared is high, the model's predictions are close to the actual data points.
   - If R-squared is low, the model's predictions are far from the actual data points.

### Adjusted R-squared

1. **What is it?**
   - Adjusted R-squared adjusts the R-squared value for the number of predictors (independent variables) in the model.

2. **Why is it important?**
   - Adding more predictors to a model always increases R-squared, even if those predictors don't really help the model.
   - Adjusted R-squared compensates for this by including a penalty for the number of predictors, making it more reliable for comparing models with a different number of predictors.

3. **How is it interpreted?**
   - Adjusted R-squared can be lower than R-squared because it adjusts for the number of predictors.
   - It provides a more accurate measure of how well the model fits the data.

4. **In simpler terms:**
   - Imagine R-squared is like a report card score that gets higher the more classes you take.
   - Adjusted R-squared is like a report card that considers how many classes you took, not just your scores.
   - It ensures that you're not just adding more subjects (predictors) to look better without actually improving your understanding (model fit).

### Key Points to Remember

- **R-squared:** Tells you how well the model fits the data.
- **Adjusted R-squared:** Tells you how well the model fits the data while adjusting for the number of predictors.

By looking at both R-squared and Adjusted R-squared, you can get a better understanding of your model's performance and whether adding more predictors actually improves the model.

<img width="793" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/af6d73f1-3861-452f-919f-d0e9d25b62ad">

<img width="779" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/924d40c4-c132-4f6e-95bd-a602ad2fba1d">


## Topic 12
### Support Vector Machine
## SVM stands for Support Vector Machine, which is a type of machine learning algorithm used for classification and regression tasks. Here’s a simple explanation:

### Support Vector Machine (SVM)
- **Purpose:** SVM is used to find the best boundary (also called a hyperplane) that separates different classes in the data. It’s mainly used for classification problems but can also be used for regression.

### How It Works:
1. **Imagine a Plot:**
   - Suppose you have a bunch of data points on a graph, and each point belongs to one of two categories (let’s say, red circles and blue squares).

2. **Finding the Best Line:**
   - SVM tries to find the line (in 2D) or plane (in 3D) or hyperplane (in higher dimensions) that best separates the two categories. This line or hyperplane is chosen such that it is as far away as possible from the nearest data points of both categories. These nearest points are called support vectors.

3. **Maximizing the Margin:**
   - The goal of SVM is to maximize the margin, which is the distance between the hyperplane and the support vectors. A larger margin means the model is more confident in its classifications.

### Why It's Useful:
- **Accurate Classification:** SVM often performs well with clear margin of separation between classes.
- **Effective in High Dimensions:** SVM works well even when the number of features (dimensions) is greater than the number of samples.
- **Versatile:** It can be used for both linear and non-linear data using a trick called the "kernel trick".

### The Kernel Trick:
- **What It Is:** The kernel trick allows SVM to find a hyperplane in a higher-dimensional space without actually computing the coordinates in that space. This makes it possible to classify data that is not linearly separable in its original space.
- **Types of Kernels:** Common kernels include linear, polynomial, and radial basis function (RBF).

### Simple Example:
- **Linear Data:** Imagine you have data that can be separated by a straight line. SVM will find the straight line that best separates the two classes.
- **Non-linear Data:** If the data is in a circular pattern, SVM can use a kernel to transform the data into a higher dimension where a straight line can separate the classes.

### Visualization:
- **2D Example:** Think of a piece of paper with red and blue dots scattered. SVM will draw the best line to separate red dots from blue dots.
- **3D Example:** Imagine a 3D space with points scattered inside a sphere. SVM can find a flat plane that separates different colored points, even though a simple line wouldn't work.

### Benefits:
- **Effective in Complex Spaces:** Good for high-dimensional spaces.
- **Memory Efficient:** Uses only a subset of the training data (support vectors).

### Limitations:
- **Choosing the Right Kernel:** Requires careful choice of the kernel and parameters.
- **Not Ideal for Large Datasets:** Can be slow with large datasets.

In summary, SVM is a powerful tool for classifying data by finding the best boundary that separates different classes, especially useful when the data is complex and high-dimensional.


## Topic 13
### Linear Regression

<img width="709" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/10813f7c-6a7a-472b-8730-f6eb915d2a89">
<img width="691" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/96e95ac4-7bc2-4e7b-8816-add3a4208f16">

![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/86997d66-4616-4384-b088-887644cbf1a4)

<img width="595" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/f3ff26ba-cc06-4f3c-b7a8-99ba8350112e">
<img width="569" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/0513571f-e831-43c9-ad08-5e0ecc1d4d74">





## Topic 14
### Principle Component Analysis (PCA)
Principal Component Analysis (PCA) is a technique used in data analysis and machine learning to simplify complex datasets. It helps by reducing the number of variables while retaining the essential information. Here's an easy-to-understand explanation:

### What is PCA?

Imagine you have a dataset with many features (variables). Sometimes, it's hard to analyze or visualize this data because of its complexity. PCA helps by transforming the data into a new set of variables called "principal components." These components are fewer in number than the original features but still capture most of the important information.

### How PCA Works:

1. **Identify the Variability**: PCA looks for the directions (or components) in which the data varies the most. These directions are the principal components.
  
2. **Rank the Components**: The first principal component captures the most variance (information) in the data. The second component captures the next most variance, and so on. Each subsequent component is orthogonal (at a right angle) to the previous ones, ensuring they are independent of each other.

3. **Transform the Data**: The original data is projected onto these principal components, creating a new dataset with fewer dimensions.

### Steps in PCA:

1. **Standardize the Data**: Ensure each feature has a mean of 0 and a standard deviation of 1.
2. **Compute Covariance Matrix**: Calculate the covariance matrix to understand how the variables relate to each other.
3. **Eigen Decomposition**: Find the eigenvalues and eigenvectors of the covariance matrix. The eigenvectors are the principal components, and the eigenvalues indicate the amount of variance each component captures.
4. **Select Principal Components**: Choose the top principal components that capture most of the variance.
5. **Transform Data**: Project the original data onto these principal components to get a reduced dataset.

### Why Use PCA?

- **Dimensionality Reduction**: Reduces the number of variables, making data easier to work with.
- **Noise Reduction**: Eliminates noise by focusing on the main features of the data.
- **Visualization**: Helps visualize high-dimensional data in 2D or 3D plots.
- **Improves Performance**: Speeds up and improves the performance of machine learning algorithms.

### Example:

Principal Component Analysis (PCA) is a technique used in data analysis and machine learning to simplify complex datasets. It helps by reducing the number of variables while retaining the essential information. Here's an easy-to-understand explanation:

### What is PCA?

Imagine you have a dataset with many features (variables). Sometimes, it's hard to analyze or visualize this data because of its complexity. PCA helps by transforming the data into a new set of variables called "principal components." These components are fewer in number than the original features but still capture most of the important information.

### How PCA Works:

1. **Identify the Variability**: PCA looks for the directions (or components) in which the data varies the most. These directions are the principal components.
  
2. **Rank the Components**: The first principal component captures the most variance (information) in the data. The second component captures the next most variance, and so on. Each subsequent component is orthogonal (at a right angle) to the previous ones, ensuring they are independent of each other.

3. **Transform the Data**: The original data is projected onto these principal components, creating a new dataset with fewer dimensions.

### Steps in PCA:

1. **Standardize the Data**: Ensure each feature has a mean of 0 and a standard deviation of 1.
2. **Compute Covariance Matrix**: Calculate the covariance matrix to understand how the variables relate to each other.
3. **Eigen Decomposition**: Find the eigenvalues and eigenvectors of the covariance matrix. The eigenvectors are the principal components, and the eigenvalues indicate the amount of variance each component captures.
4. **Select Principal Components**: Choose the top principal components that capture most of the variance.
5. **Transform Data**: Project the original data onto these principal components to get a reduced dataset.

### Why Use PCA?

- **Dimensionality Reduction**: Reduces the number of variables, making data easier to work with.
- **Noise Reduction**: Eliminates noise by focusing on the main features of the data.
- **Visualization**: Helps visualize high-dimensional data in 2D or 3D plots.
- **Improves Performance**: Speeds up and improves the performance of machine learning algorithms.

### Example:

Principal Component Analysis (PCA) is a technique used in data analysis and machine learning to simplify complex datasets. It helps by reducing the number of variables while retaining the essential information. Here's an easy-to-understand explanation:

### What is PCA?

Imagine you have a dataset with many features (variables). Sometimes, it's hard to analyze or visualize this data because of its complexity. PCA helps by transforming the data into a new set of variables called "principal components." These components are fewer in number than the original features but still capture most of the important information.

### How PCA Works:

1. **Identify the Variability**: PCA looks for the directions (or components) in which the data varies the most. These directions are the principal components.
  
2. **Rank the Components**: The first principal component captures the most variance (information) in the data. The second component captures the next most variance, and so on. Each subsequent component is orthogonal (at a right angle) to the previous ones, ensuring they are independent of each other.

3. **Transform the Data**: The original data is projected onto these principal components, creating a new dataset with fewer dimensions.

### Steps in PCA:

1. **Standardize the Data**: Ensure each feature has a mean of 0 and a standard deviation of 1.
2. **Compute Covariance Matrix**: Calculate the covariance matrix to understand how the variables relate to each other.
3. **Eigen Decomposition**: Find the eigenvalues and eigenvectors of the covariance matrix. The eigenvectors are the principal components, and the eigenvalues indicate the amount of variance each component captures.
4. **Select Principal Components**: Choose the top principal components that capture most of the variance.
5. **Transform Data**: Project the original data onto these principal components to get a reduced dataset.

### Why Use PCA?

- **Dimensionality Reduction**: Reduces the number of variables, making data easier to work with.
- **Noise Reduction**: Eliminates noise by focusing on the main features of the data.
- **Visualization**: Helps visualize high-dimensional data in 2D or 3D plots.
- **Improves Performance**: Speeds up and improves the performance of machine learning algorithms.

### Example:

Imagine you have a dataset with measurements of various flower species, including petal length, petal width, sepal length, and sepal width. Using PCA, you can reduce these four features to two principal components that capture most of the variation in the data. This makes it easier to visualize and analyze the relationships between different flower species.

In summary, PCA simplifies complex datasets by reducing the number of variables while preserving the most important information, making data analysis more manageable and insightful.



<img width="796" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/29c0709d-9b87-4a8f-a7dd-acffae1c4632">
<img width="724" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/9237c895-6588-43d6-ac07-2ce4c539e1d5">
<img width="723" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/850a914c-cb92-4255-ada7-431ace782c25">


![image](https://github.com/NCU-PHD-CSE/Public/assets/13232792/1f864fc6-2bde-434e-9b1d-705d411c2d94)


<img width="725" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/de51b84f-4bdf-4df3-a476-c3c3982cff74">
<img width="723" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/3a8aeb77-d04c-47b7-8fec-c4731c13e996">
<img width="686" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/3a43e2b9-f522-4c9f-bf6a-a73cd5a073d3">
<img width="676" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/ee0763f3-44a1-40dd-9727-e7bd5b95f2e9">
<img width="763" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/e01b766c-ebe9-464b-83a0-c36ebef7286f">
<img width="642" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/e934b1e1-c517-41fc-a338-7b9a1431ec55">
<img width="669" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/376f95e4-f0a5-4523-a098-bc97ce7c0ca7">
<img width="639" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/b9871481-dee2-4aab-940d-3caff5747fbb">
<img width="639" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/144c625a-d876-439f-9e94-e5e7a14bdfd2">

<img width="662" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/74c3adab-ee14-4e5a-8449-b472a27b7325">
<img width="675" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/32f2ff81-0911-49ff-8468-eece0e99c7f8">
<img width="608" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/47ecea16-0d57-4521-a3a9-c191f8f07618">
<img width="665" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/aba3c5d0-1512-4d68-914b-55c645ae2bb2">
<img width="662" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/1588292c-6dd1-455c-91ba-3d3154ab8f8e">
<img width="669" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/5be061e8-8422-4c91-9a54-74864ef67201">
<img width="654" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/b1e900fa-261a-4e76-ba7e-8bab112c2fea">
<img width="662" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/a1845509-3f4a-494a-827e-2aa0f5c8979b">
<img width="659" alt="image" src="https://github.com/NCU-PHD-CSE/Public/assets/13232792/f50e23f1-45de-471e-93c4-abb8ff47bffc">


