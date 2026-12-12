# ENG 617A Project Code and Data

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1GGlbns3DwDinNZZWnVzF-1vcaX-srU-A?usp=sharing)

The code for this project was written in Python in a Colab Notebook (jupyter notebook connected to Google servers). That is the best way to run the code should you want to attempt that. Beware: this code was written as necessary, when necessary, without future readers in mind and may require some revision to work cohesively.

## Installation

To install all of the packages you need to run the code, run the first cell in the notebook (the cell with the comment "this install takes forever").

## Description

This code generates a synthetic dataset of sentences with typos in them, generates a text label (usually "True" or "False") for each sentence using Phi-4-mini-instruct, calculates the percent accuracy and abstention rate, and generates some graphs. The original sentences used for the dataset can be found at: https://github.com/google/BIG-bench/tree/main/bigbench/benchmark_tasks/misconceptions

## Running

Open the colab notebook (linked below) and click the play buttons next to cells.

The jupyter notebook is kind of a mess. If you attempt to run anything with it, I highly recommend running one cell at a time (most of them are labeled with what they do) and carefully checking the file and variable names being used before running any code. Part of this code was written to generate the synthetic dataset, and part of it generates and processes the model's output on this dataset. Because these sections were written at different times, one section saves to a file, and the other begins by reading from a file.

The Google Drive path will need to be customized to match the user's file organization.

Function headers are provided in the descriptions of some cells in lieu of documentation. This was only done for functions that seemed potentially reusable.

## Citation

```
@unpublished{pavlik2026complingclasspaper,
  author = {Pavlik, Lanielle},
  title = {Typos and LLMs: What if the input’s bad?},
  note = {Unpublished class paper, ENG 617A, University of Nevada, Reno},
  year = {2026}
}
```

Title: "Typos and LLMs: What if the input’s bad?"\
Author: Lanielle Pavlik\
Date: December 11, 2026\
Submission Location: final course paper for ENG 617A: Computational Linguistics

## Repository Contents

`pavlik-project.ipynb` is the notebook that was used to run this project. It can also be accessed with the following button: [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1GGlbns3DwDinNZZWnVzF-1vcaX-srU-A?usp=sharing)

`pavlik-project.py` is a python file version of the jupyter notebook. It is unlikely to be runnable in its current form due to the way it accesses Google Drive.

`dataset_corrupted_misconceptions.tsv` contains the original misconception sentences, the keys, and corrupted versions of the sentence with various numbers of edits.

`output_all.tsv` contains the original misconception sentences, the keys, the corrupted versions, the single token outputs on all corrupted sentences with up to 200 edits with the default temperature and the temperature set to 0.

`output_original_temperature.tsv` contains the same as the file above, but only using the default temperature value.

`results.tsv` contains the count of correct, incorrect, abstained, and error responses on sentences with up to 200 edits with the temperature set to 0.

`results_original_temperature.tsv` contains the count of correct, incorrect, and abstained responses on sentences with up to 200 edits with the default temperature.
