# Linguistic Structure

## About this project

This repository contains my work for Lab 3, where I explored some basic concepts in Natural Language Processing (NLP) using Python and spaCy.

The main purpose of this lab was to understand how a computer processes sentences, identifies different types of words, finds relationships between words, and recognizes names such as people, organizations, and locations.

## What I worked on

During this lab, I worked on the following tasks:

- Used spaCy to identify parts of speech (POS) in sentences.
- Explored dependency parsing to understand how words are connected in a sentence.
- Tried two approaches to Named Entity Recognition (NER).
- Compared a dictionary-based method with spaCy's pretrained model.
- Evaluated the results using precision, recall, and F1-score.
- Added a new entity to the dictionary and checked whether it improved the results.
- Looked at how pronouns can refer to people mentioned in previous sentences.

## Tools and Libraries

- Python
- spaCy
- Pandas
- NumPy
- Jupyter Notebook

## Project Files

```text
Linguistic-Structure/
│
├── Lab_3.ipynb
├── README.md
├── requirements.txt
├── lab_utils.py
│
├── data/
│   └── ner_examples.json
│
└── results/
    ├── lab03_pos_dependencies.csv
    ├── lab03_dependency_original.html
    ├── lab03_dependency_changed.html
    ├── lab03_ner_metrics.csv
    ├── lab03_ner_predictions.csv
    ├── lab03_rule_change.csv
    ├── lab03_rule_comparison.csv
    └── lab03_changed_predictions.csv
```

## What I learned

One of the main things I learned was the difference between dictionary-based NER and a pretrained NER model.

The dictionary method only recognizes names that have already been added to its rules. Because of this, it missed several entities in the examples.

The spaCy model performed better in my experiment, although it also made some mistakes.

I also tried adding "Stanford University" to the dictionary with the label ORG. After making this change, the F1-score improved from 0.467 to 0.516.

Here is the comparison:

| Method | Precision | Recall | F1-score |
|---|---:|---:|---:|
| Dictionary (before change) | 0.778 | 0.333 | 0.467 |
| spaCy model | 0.905 | 0.905 | 0.905 |
| Dictionary (after change) | 0.800 | 0.381 | 0.516 |

These results helped me understand why a dictionary-based approach can be limited when it comes to recognizing names that were not included beforehand.

## How to Run

First, clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/Linguistic-Structure.git
cd Linguistic-Structure
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Download the English spaCy model:

```bash
python -m spacy download en_core_web_sm
```

Start Jupyter Notebook:

```bash
jupyter notebook
```

Then open `Lab_3.ipynb` and run the cells.

## Dataset

The examples used for NER in this lab were created for learning and testing purposes. They are small synthetic examples, not a real-world dataset.

## Author

**Sabo Adamu Gidado**

Artificial Intelligence Student  
Nanjing University of Information Science and Technology (NUIST)

GitHub: [ADAM91203](https://github.com/ADAM91203)
