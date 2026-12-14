# Privacy Vulnerabilities of Attention Layers in Tabular Foundation Models and Protection of High-Risk Queries

*Skimmed*

## Quick Notes
- Introduced a new MIA exploiting the attention signals from tabular foundational models. The extracted membership signal is designed specifically for tabular FMs, where the model has multi-head attention to compute the relationship in both rows and columns.
- Highlighted the vulnerability of ICL to MIA with almost perfect attack success rate. Attack using only confidence scores is strong but the attention score can improve it significantly.
- Introduced a defense using k-anonymity that applies on the context data before the query
- Also investigated the attack performance on fine-tuning setting. The attention mechanism again gives a strong membership signal


