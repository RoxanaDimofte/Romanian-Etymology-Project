README
======
PROJECT
======
Estimating the Etymological Composition of Romanian Vocabulary. Automatic Classification of Romanian Lexical Origins Using Character N-Grams and Self-Training
------
*Abstract:*

This study investigates how semi-supervised machine learning techniques can be used to estimate the etymological composition of the vocabulary in the book Enigma Otiliei (Otilia's Enigma) by George Călinescu. With a manually labelled dataset, TF-IDF-weighted character n-grams and logistic regression, I evaluated seven self-training configurations to determine if unlabelled data could enhance classification performance. The results varied, showing mixed evidence for the effectiveness of this method, especially when dealing with an imbalanced dataset and the relationship between orthographic patterns and word origins. All in all, the research shows how semi-supervised learning can be used as a complementary device for exploring the etymological composition of literary vocabulary.

Report:\
Estimating_etymological_comp_Romanian.pdf

Implementation:\
etymology_project.ipynb

======

1. WHAT DOES IT DO?
-------------------

Jupiter Notebook:
1. Reads the Romanian text corpus and the manually labelled seed data.
2. Uses spaCy to tokenize the text and lemmatize the words.
3. Counts word tokens, surface forms and lemmas.
4. Trains the baseline classifier using the manually labelled lemmas.
5. Represents words with character n-grams and TF-IDF.
6. Uses class-weighted logistic regression to predict one of six origin labels.
7. Runs self-training experiments by adding high-confidence predictions for previously unlabelled lemmas to the training data.
8. Evaluates the models.
9. Predicts origin categories for the corpus vocabulary and estimates the distribution by unique lemmas and by token  frequency.

Labels used: Latin, Slavic, French, Turkish, Hungarian, Other*

*Umbrella category for origins that are not modelled separately.


2. REQUIREMENTS
---------------
- processed_chap1_10.txt
- seed_origins_corrected.csv : manually annotated seed dataset. It must be UTF-8 or UTF-8-with-BOM CSV file and contain these columns: lemma and origin
- etymology_project.ipynb

This project requires Python 3.10 or later.

- pandas
- numpy
- spaCy
- Romanian spaCy model
- matplotlib
- scikit-learn
- Jupyter Notebook or JupyterLab

Install the Python packages with:

	python -m pip install pandas numpy spacy matplotlib scikit-learn jupyter

Install Romanian spaCy model:

	python -m spacy download ro_core_news_sm

Before running the Notebook, make sure that all the required files are in the same folder.


3. OUTPUTS
----------

The Notebook creates an "output" directory and writes these files:

- before_self-training_predictions.csv
- before_self-training_confusion_matrix.csv
- before_self-training_metrics.json
- before_self-training_confusion_matrix.png
- after_self-training_predictions.csv
- after_self-training_confusion_matrix.csv
- after_self-training_metrics.json
- after_self-training_confusion_matrix.png
- self_training_comparison.json
- surface_forms.csv
- lemma_origins.csv
- origin_summar.json


--------

Consult the PDF report for a more in-depth explanation of the results.
