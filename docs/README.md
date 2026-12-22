Experiment Notes

All seven models were evaluated using the same data split described in the dataset README. The baseline model uses 20,000 unigram and bigram features. We experimented with two regularization values, C = 1 and C = 4. Since the validation F1-score improved from 85.58% to 88.16%, we selected C = 4 for the final configuration.

All transformer models were trained using seed 42, for three epochs, with a batch size of 16 and a maximum sequence length of 64 tokens. Fine-tuning was performed across all model layers using FP32 precision and the AdamW optimizer, with an initial learning rate of 0.00002 and a weight decay of 0.01. For each model, the checkpoint achieving the highest validation F1-score was saved and subsequently used for final testing.

ELECTRA achieved the lowest validation F1-score, at 26.76%. During testing, it consistently misclassified failed transfers as cases where the account balance had not yet been updated. Under the same training budget, RoBERTa delivered substantially better performance.

For CPU benchmarking, each model was first warmed up using five requests. Subsequently, 100 individual messages were processed and timed. Accuracy was calculated using the complete test set of 3,080 questions. The following files contain before-and-after comparisons for each model:

* RoBERTa Quantization Results
* DistilBERT Quantization Results
* Baseline Quantization Results

The classifier always assigns each input to one of the 77 predefined intents. Therefore, even messages unrelated to banking may receive a confident prediction.
