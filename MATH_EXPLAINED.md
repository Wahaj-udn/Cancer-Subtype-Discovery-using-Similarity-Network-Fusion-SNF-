# 🧮 The Math Behind SNF - Step by Step (Simple Explanation)

## Overview: What Are We Trying to Do?

Imagine you have 717 cancer patients, and for each patient you measured:
- **Gene Expression**: 311 different genes (how active each gene is)
- **miRNA**: 74 different RNA molecules 
- **Methylation**: 86 different DNA markers

**The Goal**: Group patients who have similar cancer types together, using all this data.

---

## 📊 PHASE 1: Measuring How Similar Patients Are

### What is a Similarity Matrix?

Think of it like a friendship table in a school:
- Each row = one student
- Each column = one student  
- Each cell = how similar those two students are (0 = very different, 1 = identical)

### The Three Ways We Measure Similarity

#### **Method 1: Euclidean Similarity** (What We Used)

**Simple Idea**: "How far apart are two patients in space?"

**The Math**:
1. **Step 1**: Treat each patient as a point in space
   - Patient A might have values: [gene1=5.2, gene2=3.1, gene3=7.8, ...]
   - Patient B might have values: [gene1=4.9, gene2=3.5, gene3=7.2, ...]

2. **Step 2**: Calculate the distance between them
   ```
   Distance = √[(5.2-4.9)² + (3.1-3.5)² + (7.8-7.2)² + ...]
            = √[0.09 + 0.16 + 0.36 + ...]
   ```

3. **Step 3**: Convert distance to similarity
   - Find the biggest distance between any two patients (call it MAX)
   - Similarity = 1 - (Distance / MAX)
   - This gives us a number between 0 and 1

**Why it Works**: Patients with similar gene values will be close in space, giving high similarity.

---

#### **Method 2: Cosine Similarity**

**Simple Idea**: "Do two patients point in the same direction?"

**The Math**:
1. Imagine each patient as an arrow pointing in some direction
2. Measure the angle between the two arrows
3. If arrows point the same way (0°) → similarity = 1
4. If arrows are perpendicular (90°) → similarity = 0

**Formula**:
```
Cosine Similarity = (A·B) / (|A| × |B|)

Where:
- A·B = sum of (A's values × B's values)
- |A| = length of arrow A = √(sum of A's values squared)
```

**Example**:
- Patient A: [3, 4, 0]
- Patient B: [6, 8, 0]
```
A·B = 3×6 + 4×8 + 0×0 = 18 + 32 = 50
|A| = √(3² + 4²) = √25 = 5
|B| = √(6² + 8²) = √100 = 10
Cosine = 50 / (5 × 10) = 1.0 (perfect similarity!)
```

---

#### **Method 3: Correlation Similarity**

**Simple Idea**: "Do two patients follow the same pattern?"

**The Math**:
1. Look at whether values go up and down together
2. If Patient A's gene goes up, does Patient B's also go up?

**Formula** (Pearson Correlation):
```
For each gene position i:
1. Calculate: (A[i] - average of A) × (B[i] - average of B)
2. Sum all of these up
3. Divide by the standard deviations

Result ranges from -1 to +1:
- +1 = perfect positive correlation (move together)
-  0 = no correlation
- -1 = perfect negative correlation (opposite movements)
```

---

### Data Preprocessing (Making Data Fair)

Before calculating similarity, we do **Standardization**:

**Why?** Some genes might naturally have big numbers (like 1000) while others have small numbers (like 0.5). We need to make them comparable.

**How?**
```
For each feature (gene):
1. Calculate the average value across all patients
2. Calculate how spread out the values are (standard deviation)
3. Transform each value:
   
   New Value = (Original Value - Average) / Standard Deviation

Example:
- Gene X values: [100, 200, 150, 250]
- Average = 175
- Std Dev = 62.5
- Patient 1's standardized value = (100 - 175) / 62.5 = -1.2
```

This makes all genes have average=0 and std=1, so they're on equal footing.

---

## 🔀 PHASE 2: C

### The Problem
We have 3 separate similarity matrices:
- One from Gene Expression data
- One from miRNA data
- One from Methylation data

We need to combine them into ONE matrix.

### The Three Fusion Methods

#### **Method 1: Average Fusion** (What We Used ✓)

**Simple Idea**: "Let's just average the similarities!"

**The Math**:
```
For patients i and j:

Fused Similarity[i,j] = (Gene Similarity[i,j] + 
                         miRNA Similarity[i,j] + 
                         Methylation Similarity[i,j]) / 3

Example:
- Gene says patients are 0.8 similar
- miRNA says they're 0.6 similar  
- Methylation says they're 0.7 similar
→ Fused = (0.8 + 0.6 + 0.7) / 3 = 0.70
```

**Why it's Good**: Treats all data types equally, balanced approach.

---

#### **Method 2: Weighted Fusion**

**Simple Idea**: "Give more importance to data with more features."

**The Math**:
```
Weights based on feature count:
- Gene Expression: 311 features → weight = 311/(311+74+86) = 0.66
- miRNA: 74 features → weight = 74/471 = 0.16
- Methylation: 86 features → weight = 86/471 = 0.18

Fused Similarity[i,j] = 0.66 × Gene[i,j] + 
                        0.16 × miRNA[i,j] + 
                        0.18 × Methylation[i,j]
```

---

#### **Method 3: Maximum Fusion**

**Simple Idea**: "Take the highest similarity from any data type."

**The Math**:
```
Fused Similarity[i,j] = max(Gene[i,j], miRNA[i,j], Methylation[i,j])

Example:
- Gene: 0.5
- miRNA: 0.9
- Methylation: 0.4
→ Fused = 0.9 (take the maximum)
```

---

## 🕸️ PHASE 3: Building Networks

### What is a Network?

Think of it like a social network:
- Each patient = a person
- Connections = "these patients are similar"

We need to decide: **Who should be connected to whom?**

### The Network Building Methods

#### **Method 1: K-Nearest Neighbors (KNN)**

**Simple Idea**: "Connect each patient to their K closest friends."

**The Math**:
```
For k=10:
1. For each patient i:
   - Look at similarity[i, all others]
   - Find the 10 patients most similar to patient i
   - Create connections to only those 10

2. Make it symmetric (if A connects to B, then B connects to A)
```

**Binary Version**: Connection = Yes (1) or No (0)
**Weighted Version**: Connection strength = the actual similarity value

**Example** (k=3):
```
Patient 1's similarities: [-, 0.9, 0.7, 0.3, 0.8, 0.5, ...]
                               P2   P3   P4   P5   P6
Top 3: P2 (0.9), P5 (0.8), P3 (0.7)
→ Connect Patient 1 to only P2, P5, and P3
```

---

#### **Method 2: Percentile Threshold**

**Simple Idea**: "Only connect patients if they're REALLY similar (top 10%)."

**The Math**:
```
For 90th percentile:
1. Look at all similarity values in the matrix
2. Find the value that is higher than 90% of values (the cutoff)
3. Only create connections where similarity ≥ cutoff

Example:
- All similarities: [0.1, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 0.95, 0.99]
- 90th percentile = 0.95 (only 10% are above this)
- Connect only pairs with similarity ≥ 0.95
```

---

#### **Method 3: Consensus Network**

**Simple Idea**: "Use a smart, adaptive threshold based on the data."

**The Math**:
```
1. Remove diagonal (self-similarities)
2. Take log of all positive similarities
3. Calculate average of these logs
4. Convert back using exponential

Threshold = exp(mean(log(all non-zero similarities)))

This is called the "geometric mean"

Example:
- Similarities: [0.5, 0.6, 0.8]
- Logs: [ln(0.5), ln(0.6), ln(0.8)] = [-0.69, -0.51, -0.22]
- Mean of logs = -0.47
- Threshold = exp(-0.47) = 0.62
- Connect if similarity ≥ 0.62
```

**Why Geometric Mean?** It's less influenced by extreme values than regular average.

---

## 🎯 PHASE 4: Finding Groups (Spectral Clustering)

### What is Spectral Clustering?

**Simple Idea**: "Use the network structure to find natural groups."

### The Math Behind It

#### **Step 1: Create the Adjacency Matrix (A)**
This is just our network in matrix form:
```
A[i,j] = 1 if patients i and j are connected
       = 0 otherwise
```

#### **Step 2: Create the Degree Matrix (D)**
Count how many connections each patient has:
```
D[i,i] = number of patients connected to patient i
D[i,j] = 0 for i ≠ j (diagonal matrix)

Example:
Patient 1 is connected to 5 others → D[1,1] = 5
```

#### **Step 3: Create the Laplacian Matrix (L)**
This captures the network structure:
```
L = D - A

Example with 3 patients:
A = [0  1  1]    D = [2  0  0]    L = [ 2  -1  -1]
    [1  0  1]        [0  2  0]        [-1   2  -1]
    [1  1  0]        [0  0  2]        [-1  -1   2]
```

**What does L tell us?** How well-connected different parts of the network are.

#### **Step 4: Find Eigenvectors**

**Simple Idea**: Find special directions in the network.

**The Math**:
```
Solve: L × v = λ × v

Where:
- v = eigenvector (a special direction)
- λ = eigenvalue (how important this direction is)
```

**Think of it like this**: Imagine the network as a landscape. Eigenvectors point toward valleys where groups naturally cluster.

#### **Step 5: Use Smallest Eigenvectors**

```
1. Find the k smallest eigenvalues (where k = number of groups)
2. Take their corresponding eigenvectors
3. Create a new matrix with these eigenvectors as columns
4. Each patient is now represented by a row in this new matrix
```

**Why the smallest?** They represent the most stable, natural divisions in the network.

#### **Step 6: K-Means on the New Representation**

```
Now use simple k-means clustering:
1. Start with k random cluster centers
2. Assign each patient to nearest center
3. Update centers to be the average of assigned patients
4. Repeat steps 2-3 until stable
```

**Distance Formula** (Euclidean):
```
Distance from patient to center = √(sum of squared differences)
```

---

### Testing Different k Values

We try k = 2, 3, 4, 5, 6, 7 clusters and evaluate each:

```
For each k:
  1. Create network
  2. Do spectral clustering
  3. Calculate how good the clusters are
  4. Keep track of best k
```

---

## 📏 PHASE 5: Measuring How Good Our Clusters Are

### Metric 1: Adjusted Rand Index (ARI)

**Simple Idea**: "How well do our clusters match the true cancer types?"

**The Math**:
```
1. Count pairs of patients:
   - a = pairs in same cluster AND same true type
   - b = pairs in same cluster BUT different true type
   - c = pairs in different clusters BUT same true type
   - d = pairs in different clusters AND different true type

2. Calculate:
   RI = (a + d) / (a + b + c + d)  [raw accuracy]
   
3. Adjust for random chance:
   ARI = (RI - Expected RI) / (1 - Expected RI)
   
Result:
- ARI = 1.0: Perfect match!
- ARI = 0.0: Random clusters
- ARI < 0: Worse than random
```

**Example**:
```
True types:  [A, A, A, B, B, B]
Our clusters:[1, 1, 2, 2, 2, 1]

Pairs in same cluster & same type (a):
- Patients 0,1 both A and cluster 1 ✓
- Patients 3,4 both B and cluster 2 ✓
→ a = 2

This continues for b, c, d...
```

---

### Metric 2: Silhouette Score

**Simple Idea**: "Are clusters tight and well-separated?"

**The Math**:
```
For each patient i:

1. Calculate a(i) = average distance to others in SAME cluster
   (how far from my own group)

2. Calculate b(i) = average distance to nearest OTHER cluster
   (how far from the next closest group)

3. Silhouette for patient i:
   s(i) = (b(i) - a(i)) / max(a(i), b(i))

4. Overall Silhouette = average of all s(i)

Result:
- Score near +1: Cluster is tight and far from others (good!)
- Score near  0: Cluster overlaps with others (bad)
- Score near -1: Patient might be in wrong cluster (very bad)
```

**Intuitive Example**:
```
If patient is close to their own cluster (a=2)
and far from other clusters (b=8):
s = (8-2) / max(2,8) = 6/8 = 0.75 (good!)

If patient is far from their own cluster (a=7)
and close to another cluster (b=3):
s = (3-7) / max(7,3) = -4/7 = -0.57 (bad!)
```

---

### Metric 3: Normalized Mutual Information (NMI)

**Simple Idea**: "How much information do our clusters give us about true types?"

**The Math**:
```
Based on information theory:

1. Calculate entropy (uncertainty):
   H(True) = -Σ p(type) × log(p(type))
   H(Clusters) = -Σ p(cluster) × log(p(cluster))
   
2. Calculate mutual information:
   MI = Σ p(type,cluster) × log(p(type,cluster) / (p(type)×p(cluster)))
   
3. Normalize:
   NMI = MI / √(H(True) × H(Clusters))

Result:
- NMI = 1: Perfect information
- NMI = 0: No information
```

**Intuitive Example**:
If I tell you someone is in "Cluster 1", how much does that narrow down their true cancer type?
- If Cluster 1 = 100% Type A → High information (NMI near 1)
- If Cluster 1 = 33% each type → Low information (NMI near 0)

---

## 🎨 PHASE 6: Visualization with PCA

### What is PCA?

**Simple Idea**: "Compress high-dimensional data into 3D for plotting."

### The Math

Our data lives in 717-dimensional space (one dimension per patient). We need to squeeze it into 3D.

#### **Step 1: Center the Data**
```
For each dimension:
Centered value = Original value - Average
```

#### **Step 2: Find Directions of Maximum Variance**

**Simple Idea**: "Which direction has the most spread?"

```
1. Calculate covariance matrix:
   Cov[i,j] = average((data[i] - mean[i]) × (data[j] - mean[j]))

2. Find eigenvectors of covariance matrix:
   These point in directions of maximum variance

3. Sort by eigenvalue (larger = more variance)
```

#### **Step 3: Project onto Top 3 Eigenvectors**

```
For each patient:
New 3D coordinates = [
  patient · eigenvector1,
  patient · eigenvector2,
  patient · eigenvector3
]
```

**Explained Variance**:
```
For each component:
Variance explained = eigenvalue / sum(all eigenvalues)

Example:
PC1: 45% (main direction of variation)
PC2: 30% (second direction)
PC3: 15% (third direction)
Total: 90% of all variation captured in 3D!
```

---

## 🎯 Summary: The Complete Pipeline

```
RAW DATA (Excel files with genes, miRNA, methylation)
    ↓
1. STANDARDIZATION (make features comparable)
    ↓
2. SIMILARITY MATRICES (measure patient similarity)
    Euclidean: distance-based
    ↓
3. FUSION (combine data types)
    Average of 3 matrices
    ↓
4. NETWORK CONSTRUCTION (decide connections)
    KNN, Percentile, or Consensus
    ↓
5. SPECTRAL CLUSTERING (find groups)
    Laplacian → Eigenvectors → K-means
    ↓
6. EVALUATION (measure quality)
    ARI, Silhouette, NMI
    ↓
7. PCA VISUALIZATION (plot in 3D)
    Project to 3 dimensions
    ↓
RESULTS: Patient groups that correspond to cancer subtypes!
```

---

## 📊 Key Results

| Data Type | Best Method | k | ARI Score |
|-----------|-------------|---|-----------|
| Gene Expression | KNN-10 Binary | 3 | 0.774 |
| miRNA | KNN-20 Weighted | 3 | 0.772 |
| Methylation | Consensus Binary | 3 | 0.744 |
| Fused Matrix | KNN-10 Weighted | 3 | 0.741 |

**Interpretation**: 
- ARI ~ 0.77 means our clusters match ~77% better than random!
- All methods found 3 clusters, matching the 3 true cancer types (HER2, LUM, TNBC)

---

## 💡 Why This All Works

1. **Similarity matrices**: Capture which patients are alike
2. **Fusion**: Combines evidence from multiple biological signals
3. **Networks**: Focus on strongest similarities
4. **Spectral clustering**: Uses network structure to find natural divisions
5. **Evaluation**: Confirms we found real cancer subtypes
6. **PCA**: Lets us visualize high-dimensional patterns

**The Beauty**: No complicated AI needed! Just clever use of math to let the data show its natural structure.
