# Attention Visualizer & Mask Predictor

An analytical tool that leverages a pre-trained BERT language model (`bert-base-uncased`) to predict masked words in a sentence and generates visualizations of the model's self-attention mechanisms. 

When you input a sentence containing a `[MASK]` token, the application outputs the top predictions for the masked word. Additionally, it generates detailed heatmap diagrams showing the self-attention scores for every attention head across all layers, visualizing how different words in the sentence attend to each other.

![Attention Diagram Example](assets/img/Attention_Layer3_Head2.png)

## Requirements

- **Python 3.11 or older** (required for compatibility)

The provided `requirements.txt` contains the following dependencies:
- `pillow`
- `tensorflow` (`==2.15.0`)
- `transformers` (`==4.31.0`)

## Installation

1. Clone the repository and navigate to the project directory:
   ```bash
   cd attention
   ```

2. Create a virtual environment and activate it:
   ```bash
   # Make sure to use Python 3.11 or less
   python3.11 -m venv .venv
   source .venv/bin/activate  # On Windows use: .venv\Scripts\activate
   ```

3. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

Run the program with:

```bash
python mask.py
```

You will be prompted to enter a sentence. Ensure the sentence includes the `[MASK]` token, which the model will attempt to predict.

**Example Input:**
```text
Text: She [MASK] in a small town.
```

**Example Output:**
The program will print the top predictions:
```text
she lived in a small town.
she was in a small town.
she stays in a small town.
```

It will then generate a series of PNG images in the current directory (e.g., `Attention_Layer1_Head1.png`, `Attention_Layer3_Head2.png`, etc.). Each visualization shows a matrix of self-attention scores where lighter shades represent higher attention scores between words.

## Exploring Attention

Different attention heads learn to focus on different linguistic structures. Check out `analysis.md` for observations on specific layer/head combinations, such as heads that focus on matching adjectives to nouns or linking words to their preceding tokens.
