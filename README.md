# ENG 617A Project Code and Data
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1GGlbns3DwDinNZZWnVzF-1vcaX-srU-A?usp=sharing)

The jupyter notebook is kind of a mess. If you attempt to run anything with this, I highly recommend running one cell at a time (most of them are labeled with what they do) and carefully checking the file and variable names being used before running any code. Part of this code was written to generate the synthetic dataset, and part of it generates and processes the output. Because these sections were written at different times, one section saves to a file, and the other begins by reading from a file.

The Google Drive path will need to be customized to match the user's file organization.

## Repository Contents

`dataset_corrupted_misconceptions.tsv` contains the original misconception sentences, the keys, and corrupted versions of the sentence with various numbers of edits.

`output_all.tsv` contains the original misconception sentences, the keys, the corrupted versions, the single token outputs on all corrupted sentences with up to 200 edits with the default temperature and the temperature set to 0.

`output_original_temperature.tsv` contains the same as the file above, but only using the default temperature value.

`results.tsv` contains the count of correct, incorrect, abstained, and error responses on sentences with up to 200 edits with the temperature set to 0.

`results_original_temperature.tsv` contains the count of correct, incorrect, abstained, and error responses on sentences with up to 200 edits with the default temperature.
