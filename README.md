# RNN, LSTM, and GRU: Memory Task and Sentiment Classification

This project compares SimpleRNN, LSTM, and GRU on a synthetic long-range memory task, investigates gradient norms and clipping, and compares recurrent sentiment classifiers on IMDB.

## Experiments
- Synthetic delayed-memory classification using SimpleRNN, LSTM, and GRU.
- Gradient norm inspection for vanishing/exploding-gradient behaviour.
- SimpleRNN training with and without gradient clipping.
- IMDB sentiment classification using SimpleRNN, stacked LSTM, and bidirectional GRU.
- Padding masks using `Embedding(mask_zero=True)`.
- Accuracy, parameter-count, and training-time comparison.

## Run
```bash
python -m venv .venv
# Windows:
.venv\\Scripts\\activate
pip install -r requirements.txt
jupyter lab
```
Open `RNN_LSTM_GRU_Memory_and_Sentiment.ipynb` and run all cells. Internet is required to download IMDB on first use.

## Structure
```text
RNN-LSTM-GRU-Memory-and-Sentiment/
├── RNN_LSTM_GRU_Memory_and_Sentiment.ipynb
├── README.md
├── requirements.txt
├── .gitignore
└── artifacts/  # created by the notebook
```
