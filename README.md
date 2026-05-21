# RNN Text Generation using LSTM

## Business Problem
This project focuses on developing a character-level text generation model using Recurrent Neural Networks (RNNs) and LSTM architectures to learn sequential language patterns from literary text. Using *A Tale of Two Cities* by Charles Dickens as the training corpus, the objective was to build a deep learning model capable of generating coherent text by learning contextual dependencies, sentence structures, and writing patterns from natural language sequences.

## Work Performed
The project involved text data collection, preprocessing, tokenization, vocabulary creation, sequence generation, and character encoding for sequential modeling. A multi-layer LSTM-based RNN architecture was implemented using PyTorch, including embedding layers, dropout regularization, and fully connected output layers. The model was trained for next-character prediction and evaluated using text generation quality, perplexity, BLEU score, ROUGE score, entropy, and repetition analysis. Additional experiments included hyperparameter tuning, regularization techniques, and architecture improvements for enhanced text generation performance.

## Repository Contents

- `Applied Deep Learning RNN.ipynb`  
  Complete end-to-end notebook containing preprocessing, sequence generation, RNN/LSTM implementation, model training, evaluation, and text generation workflows.

- `Applied Deep Learning RNN.pdf`  
  Exported project report containing methodology, architecture explanations, visualizations, evaluation metrics, and generated text samples.

## Tools & Technologies
- Python
- PyTorch
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Note
The dataset used in this project was sourced from Project Gutenberg and consists of publicly available literary text from *A Tale of Two Cities* by Charles Dickens.
