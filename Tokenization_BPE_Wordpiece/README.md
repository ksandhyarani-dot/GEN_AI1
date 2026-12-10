# Tokenization – Byte Pair Encoding (BPE)

## Aim
To understand how text is divided into smaller units called tokens and implement a simple Byte Pair Encoding (BPE) algorithm using Python.

## What is Tokenization?
Tokenization is the process of splitting text into smaller units called tokens.

A token can be:
- A complete word
- A part of a word
- A character
- Punctuation

Machine learning models cannot directly understand human language. Therefore, text is converted into tokens and then mapped to numerical IDs.

## Why is Tokenization Needed?
- Converts text into smaller units.
- Helps models process human language.
- Handles unknown and uncommon words.
- Makes text suitable for language model processing.

## What is BPE?
Byte Pair Encoding (BPE) is a subword tokenization technique.

It works by repeatedly identifying the most frequently occurring adjacent pair of tokens and merging them into a single token.

## Input Data

The program uses the following words and frequencies:

| Word | Frequency |
|---|---|
| Low | 5 |
| Lower | 2 |
| Newest | 3 |
| Wildest | 4 |

## Working Procedure

1. Store words and their frequencies.
2. Convert each word into individual characters.
3. Calculate the frequency of adjacent character pairs.
4. Select the most frequently occurring pair.
5. Merge the selected pair.
6. Repeat the process for 10 iterations.
7. Display the final tokenization.

## Functions Used

### 1. calculate_pair_freq()
- Calculates the frequency of adjacent token pairs.
- Considers the frequency of each input word.
- Returns the pair-frequency dictionary.

### 2. merge_pair()
- Finds the selected pair in each word.
- Combines the two tokens into one token.
- Returns the updated token lists.

## Final Output

| Word | Final Tokens |
|---|---|
| Low | ['low'] |
| Lower | ['low', 'e', 'r'] |
| Newest | ['new', 'est'] |
| Wildest | ['wildest'] |

## Key Observations
- Frequently occurring pairs are merged first.
- Tokens become larger after every iteration.
- The algorithm creates subword units.
- The final tokenization depends on the input words and their frequencies.

## Applications
- Natural Language Processing (NLP)
- Large Language Models (LLMs)
- Text preprocessing
- Machine translation
- Text generation

## Conclusion

BPE is a subword tokenization technique that merges frequently occurring adjacent character pairs. It helps language models represent words efficiently using smaller units.

**Note:** This notebook implements BPE. A separate WordPiece implementation is not included in the code.
