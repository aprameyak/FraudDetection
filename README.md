# FraudDetection

Python scripts for fraud analysis on transactions and spam classification on email.

## Overview

FraudDetection has two parts. One analyzes real-world financial transactions to surface fraud patterns. The other trains a logistic regression model on the Enron email dataset to classify spam.

## Features

- Loads and inspects `transactions.csv`
- Charts of transaction types and fraud frequency
- Finds top recipients and fraudulent accounts
- Compares balance changes in cash-out transactions
- Spam classifier on the Enron ham and spam folders
- Regex-based text cleaning, `CountVectorizer` features, accuracy, confusion matrix and classification report

## Tech Stack

- **Language:** Python
- **Framework:** scikit-learn
- **Tools:** Pandas, Matplotlib, Enron email dataset

## Architecture

Two independent scripts: `task1.py` for the transaction analysis (reads `transactions.csv`) and `task3.py` for the spam classifier (reads the Enron emails).

## Getting Started

### Prerequisites

- Python 3
- pandas, matplotlib, scikit-learn
- The Enron spam and ham email folders for the classifier

### Installation

```sh
git clone https://github.com/aprameyak/FraudDetection.git
cd FraudDetection
pip install pandas matplotlib scikit-learn
```

### Usage

```sh
python task1.py
python task3.py
```

Keep `transactions.csv` in the project root and place the Enron emails in the folders the script expects.

## License

MIT. See [LICENSE](LICENSE).
