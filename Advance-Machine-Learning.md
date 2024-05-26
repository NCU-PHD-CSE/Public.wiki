
## Index
0. [References](#topic-0)
1. [K-Means Clustering](#topic-1)
2. [Hierarchical Clustering ](#topic-2)
3. [DBScan Clustering ](#topic-3)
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



