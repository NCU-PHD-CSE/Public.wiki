
## Index

1. [K-Means](#topic-1)

---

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



