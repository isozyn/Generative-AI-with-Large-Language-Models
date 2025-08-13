# Generative-AI-with-Large-Language-Models

**Generating text with transformers**

Encoder- Encodes inputes ("Prompts") with contextual understanding and preduces once vector per input token

Decoder - Accepts input tokens and generates new tokens.

Input Tokenization: The process begins by tokenizing the input words using a specific tokenizer.

Output Generation: The final sequence of tokens is detokenized into words, resulting in the translated output.

**Transformers: Attention is all you need**

Attention mechanism - model weighs the importance of different words in a sentance making predictions. Model can focus on relevant parts of the input sequence regardless of position.

Multi-Head Attention - Instead of single attention mechanism, the transformer employes multi-head attention, which allows the model to capture different aspects of the realtionship between words simultaneously.
