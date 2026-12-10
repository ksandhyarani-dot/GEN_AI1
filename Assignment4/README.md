# Self-Attention Calculation

## Aim

To understand the Self-Attention mechanism and calculate similarity scores and attention weights using Query and Key vectors.

## What is Self-Attention?

Self-Attention is a mechanism used in Transformer models.

It helps each token understand its relationship with other tokens in the same sentence.

It assigns different attention weights to different tokens based on their relevance.

## Why is Self-Attention Needed?

- Understands relationships between words.
- Identifies relevant context.
- Helps models understand sentence meaning.
- Allows tokens to focus on other important tokens.

## Query, Key and Value

Self-Attention uses three important vectors.

### 1. Query (Q)

Represents what the current token is looking for.

### 2. Key (K)

Represents information used to compare the relevance of other tokens.

### 3. Value (V)

Contains the information that is combined using attention weights.

## Example

The notebook uses the sentence:

"I Love AI"

Query vector:

```python
Q = np.array([1, 1])
```

Key vectors:

```python
keys = {
    "I": np.array([1, 0]),
    "Love": np.array([1, 1]),
    "AI": np.array([0, 1])
}
```

## Working Procedure

1. Import NumPy.
2. Define the Query vector.
3. Define Key vectors.
4. Calculate similarity scores.
5. Apply the Softmax function.
6. Calculate attention weights.
7. Display the final attention values.

## Step-by-Step Explanation

### Step 1 – Define Query Vector

```python
Q = np.array([1, 1])
```

This represents the Query vector for the word "Love".

### Step 2 – Define Key Vectors

Each word has its own Key vector.

| Word | Key Vector |
|---|---|
| I | [1, 0] |
| Love | [1, 1] |
| AI | [0, 1] |

### Step 3 – Calculate Similarity Scores

The dot product is used to calculate similarity.

Formula:

Score = Q · K

For I:

```text
[1, 1] · [1, 0] = 1
```

For Love:

```text
[1, 1] · [1, 1] = 2
```

For AI:

```text
[1, 1] · [0, 1] = 1
```

Final Similarity Scores:

```text
[1, 2, 1]
```

### Step 4 – Apply Softmax

Softmax converts similarity scores into normalized attention weights.

Formula:

Softmax(score_i) = exp(score_i) / Sum(exp(score_j))

The exponential values are calculated first.

```text
[2.7183, 7.3891, 2.7183]
```

The denominator is:

```text
12.8256
```

### Step 5 – Calculate Attention Weights

The softmax values are:

| Word | Attention Weight | Percentage |
|---|---:|---:|
| I | 0.212 | 21.2% |
| Love | 0.576 | 57.6% |
| AI | 0.212 | 21.2% |

The total attention weight is:

```text
1.0
```

## Output Explanation

The word "Love" receives the highest attention weight of approximately 0.576.

This means that in this example, the Query vector has the highest similarity with the Key vector of "Love".

The attention weights are normalized and sum to 1.

## Library Used

NumPy

Install using:

```python
pip install numpy
```

## Applications

- Transformer models
- ChatGPT and Large Language Models
- Machine Translation
- Text summarization
- Natural Language Processing
- Question answering systems

## Conclusion

Self-Attention helps Transformer models understand relationships between tokens.

In this experiment, Query and Key vectors are used to calculate similarity scores. The Softmax function converts these scores into attention weights.

The word "Love" receives the highest attention weight in the given example.

**Note:** This notebook demonstrates Query-Key similarity and attention weights. It does not implement Value vectors or the final weighted sum of Values.
