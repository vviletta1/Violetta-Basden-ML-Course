# Memory and attention

I tested whether Qwen2.5-0.5B-Instruct could find an item in a list, recall two details after a distraction, and follow an instruction buried in a longer request. I also used BERT to visualize token-to-token attention.

## What I learned

The model found the requested item in the five-item list and missed it in the ten-item list. Yet it recalled both “turquoise” and “Biscuit” after ten unrelated questions. Getting one kind of recall right told me very little about how it would handle the other.

## Challenge and reproduction

The earlier messages were still in the chat history. That limits what I can conclude about lasting memory. The notebook preserves the Qwen prompts and replies so you can inspect each trial. To reproduce the BERT plots, open the notebook in Python 3 Jupyter and run the code cells in order. The setup cell installs the listed dependencies, and the first model load needs internet access.

[memory-and-attention.ipynb](memory-and-attention.ipynb)
