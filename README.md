# Nlp Text Classification

Multi-class text classification with TF-IDF and deep learning

## Setup

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## Usage

```bash
python main.py
```

## Results

- Text Classification pipeline with TF-IDF + ML
- Achieved ~88% F1-score
- Preprocessing: tokenization, stopword removal, TF-IDF

## Project Structure

```
├── main.py
├── src/
│   ├── data_loader.py
│   ├── model.py
│   └── utils.py
├── requirements.txt
└── README.md
```

## License

MIT
