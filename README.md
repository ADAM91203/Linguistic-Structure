# Linguistic Structure

## About

This repository contains my work for Lab 3, which focuses on exploring linguistic structure using Python and spaCy.

In this lab, I worked with text data to understand how NLP can identify different types of words, recognize relationships between words, and find named entities such as people, organizations, and locations.

## What I did

The lab covered a few main areas:

- Part-of-speech (POS) tagging
- Dependency parsing
- Named Entity Recognition (NER)
- Comparing dictionary-based NER with a pretrained spaCy model
- Evaluating predictions using precision, recall, and F1-score
- Changing dictionary rules and checking how the results improved
- Looking at how pronouns can refer to people mentioned in earlier sentences

## Tools used

- Python
- spaCy
- Pandas
- NumPy
- Jupyter Notebook

## Files in this repository

| File | Description |
|---|---|
| `Linguistic_Analysis.ipynb` | Main notebook containing the lab work |
| `ner_examples.json` | Example sentences and their reference entity labels |
| `lab_utils.py` | Helper functions used in the lab |
| `lab03_pos_dependencies.csv` | POS and dependency parsing results |
| `lab03_dependency_original.html` | Dependency diagram for the original sentence |
| `lab03_dependency_changed.html` | Dependency diagram for the changed sentence |
| `lab03_ner_metrics.csv` | NER evaluation results |
| `lab03_ner_predictions.csv` | NER predictions and error analysis |
| `lab03_rule_change.csv` | The dictionary rule I added |
| `lab03_rule_comparison.csv` | Performance before and after the rule change |
| `lab03_changed_predictions.csv` | Predictions after changing the dictionary rule |

## Results

I compared two approaches to Named Entity Recognition: a dictionary-based method and spaCy's pretrained model.

The results were:

| Method | Precision | Recall | F1-score |
|---|---:|---:|---:|
| Dictionary before change | 0.778 | 0.333 | 0.467 |
| spaCy model | 0.905 | 0.905 | 0.905 |
| Dictionary after change | 0.800 | 0.381 | 0.516 |

The spaCy model performed better on the examples used in this lab. I also added "Stanford University" to the dictionary with the label ORG. This improved the dictionary method's F1-score from 0.467 to 0.516.

This experiment showed me that a dictionary can work for names that are already included in its rules, but it can miss many other names. A pretrained model can recognize more entities, although it can still make mistakes.

## How to run the notebook

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/Linguistic-Structure.git
cd Linguistic-Structure
```

Install the required packages:

```bash
pip install numpy pandas spacy jupyter
```

Download the English spaCy model:

```bash
python -m spacy download en_core_web_sm
```

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open `Linguistic_Analysis.ipynb` and run the cells.

## Dataset note

The NER examples in this lab are small, manually created examples for learning purposes. They are not a real-world dataset or a benchmark.

## Author

**Sabo Adamu Gidado**

Artificial Intelligence Student  
Nanjing University of Information Science and Technology (NUIST)

GitHub: [ADAM91203](https://github.com/ADAM91203)
