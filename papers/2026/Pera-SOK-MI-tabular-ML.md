# SoK: Rethinking Membership Inference in Tabular Machine Learning

*Skimmed*

## Quick Notes:
- They evaluated existing MIAs on classical tabular models (MLP, RF, DT, XGB)
- They applied attack on Single-Out data points (data with unique quasi-identifier in k-anonymity definition) and concluded that these points are more vulnerable to privacy attacks even when defenses are applied. 
- Their experiments suggest that reference-free attacks can result as-goog-as reference-based attacks with much lower computational costs

## Connections:
- A great survey of existing MIAs and defenses available for image and tabular data
- Left applying k-anonymity techniques before training as a potential defense strategy for future work
