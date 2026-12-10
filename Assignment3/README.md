# Positional Encoding

## Aim
To understand positional encoding and implement sinusoidal positional encoding using Python and NumPy.

## What is Positional Encoding?

Positional Encoding is a technique used in Transformer models to provide information about the position of each token in a sequence.

Transformers need positional information because the order of words changes the meaning of a sentence.

### Example

Sentence 1:
The dog chases the cat.

Sentence 2:
The cat chases the dog.

Both sentences contain similar words, but their meanings are different because the word order changes.

Positional encoding helps the model understand token positions.

## Why is Positional Encoding Needed?

- Provides information about token positions.
- Helps the model understand word order.
- Adds positional information to word embeddings.
- Helps Transformers process sequences.

## Input Sentence

```python
tokens = ["The", "dog", "chases", "the", "cat"]
```

## Embedding Dimension

```python
d_model = 5
```

Each token is represented using five dimensions.

## What are Word Embeddings?

Word embeddings are numerical representations of words.

They convert words into vectors containing numerical values.

## Sinusoidal Positional Encoding

The notebook uses sine and cosine functions to calculate positional encoding.

### Formula

For even dimensions:

PE(pos, i) = sin(pos / 10000^(i / d_model))

For odd dimensions:

PE(pos, i) = cos(pos / 10000^((i-1) / d_model))

Where:

- pos = Position of the token.
- i = Embedding dimension index.
- d_model = Embedding dimension size.
- PE = Positional Encoding.

## Working Procedure

1. Import NumPy.
2. Define the input sentence.
3. Set the embedding dimension.
4. Create sample word embeddings.
5. Initialize the positional encoding matrix.
6. Calculate sine and cosine values.
7. Add positional encoding to word embeddings.
8. Display the final encoding.

## Code Explanation

### Step 1 – Import NumPy

```python
import numpy as np
```

NumPy is used for numerical calculations and arrays.

### Step 2 – Define Tokens

```python
tokens = ["The", "dog", "chases", "the", "cat"]
```

Stores the words of the sentence.

### Step 3 – Set Embedding Dimension

```python
d_model = 5
```

Each token has five embedding dimensions.

### Step 4 – Create Word Embeddings

The program creates numerical vectors for each token.

### Step 5 – Initialize Positional Encoding

```python
PE = np.zeros((len(tokens), d_model))
```

Creates a matrix filled with zeros.

### Step 6 – Calculate Positional Encoding

The program uses nested loops to calculate sine and cosine values for each position and dimension.

### Step 7 – Add Embeddings and Positional Encoding

```python
final_encoding = embeddings + PE
```

The positional encoding values are added to the word embeddings.

## Final Formula

Final Encoding = Word Embedding + Positional Encoding

## Output

The notebook displays:

1. Tokens
2. Word Embeddings
3. Positional Encoding
4. Final Encoding

Example first positional encoding row:

```text
[0.0000, 1.0000, 0.0000, 1.0000, 0.0000]
```

Example first final encoding row:

```text
[0.1, 1.2, 0.3, 1.4, 0.5]
```

## Library Used

NumPy

Install using:

```python
pip install numpy
```

## Applications

- Transformer architecture
- Natural Language Processing
- Machine Translation
- Text generation
- Large Language Models

## Conclusion

Positional Encoding provides information about the position of tokens in a sentence.

Using sine and cosine functions, positional values are calculated and added to word embeddings.

This helps Transformer models understand the order of tokens in a sequence.
