# Running the experiments

Use a fresh kernel for each notebook. The saved outputs are enough to review the results. Rerunning training replaces the local checkpoints.

- 00 explores the data and tunes logistic regression.
- 01–06 train DistilBERT, BERT, RoBERTa, ALBERT, ELECTRA and DeBERTa. Each downloads its pretrained weights on the first run. A CUDA GPU is recommended.
- 07 compresses DistilBERT and explains two predictions with LIME.
- 08 compares the CSVs from 00–06 and checks the confusion matrices.
- 09 and 10 compress the baseline and RoBERTa using the weights from 00 and 03.
