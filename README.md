# Sentiment Analyzer

A simple rule‑based sentiment analysis tool implemented in pure Python.  
The script classifies text as **positive**, **negative**, or **neutral** by checking for the presence of predefined keywords.

## Features
- Lightweight and easy to understand  
- No external libraries required  
- Rule‑based sentiment detection  
- Fully self‑contained and ideal for small NLP demonstrations  

## How It Works
The script:
1. Defines lists of positive and negative keywords  
2. Converts the input text to lowercase  
3. Counts keyword occurrences  
4. Compares positive vs. negative matches  
5. Returns the corresponding sentiment label  

## Example
```python
sample = "I love this product, it's amazing!"
result = analyze_sentiment(sample)
print(result)
