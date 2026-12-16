# DocMIA: Document-Level Membership Inference Attacks against DocVQA Models


*Skimmed*

# Quick Notes
- They designed two data-free MIAs specifically for DocVQA models, by data-free they mean that adversary has no access to auxiliary datasets (a dataset from the same distribution as the training set)
- DocVQA is trained on multiple documents with multiple question/answer pairs, then the adversary query on the model with questions related to a document to extract the membership signal; the adversary's target is to capture the document membership instead of the entire DocVQA data point
- They assign a feature descriptor to each document through an optimization process, and they design a data-free attack by applying unsupervised clustering to these descriptors to classify members and non-members
