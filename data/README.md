Banking77 Dataset

The PolyAI Banking77 dataset consists of 13,083 English-language banking customer support queries covering 77 distinct intents. The dataset was introduced by Casanueva et al. in their 2020 paper, Efficient Intent Detection with Dual Sentence Encoders. It is distributed under the CC BY 4.0 license.

The original Parquet files, train.parquet and test.parquet, remain unchanged. Their schema metadata provides the authoritative mapping between integer labels and intent names.

For each notebook, a stratified 10% portion of the official training set (10,003 rows) is reserved for validation using random state 42. This results in 9,002 training samples and 1,001 validation samples. The official test set contains 3,080 samples, with exactly 40 examples for each intent class.

During preprocessing, consecutive whitespace characters are normalized without removing stopwords. The baseline model extracts 20,000 unigram and bigram features using training data exclusively. Each transformer model uses its own tokenizer, a maximum sequence length of 64 tokens, and batch padding. Consequently, information at the end of longer inputs may be truncated.

The classifier is designed to assign every input to one of the 77 predefined banking intents. It does not verify whether a banking transaction has actually taken place. For demonstrations, only anonymized sample text should be used.
