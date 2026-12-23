# Understanding the Interplay between Memorization and Learning in Large Language Models

*Skimmed*

## Quick Notes
- Introduced a new memorization definition "contextual memorization" that is based on learning. The counterfactual memorization targets privacy and compare IN/OUT models in a specific training phase (same epochs) to define the memorization risks, but contextual memorization targets learning and compare IN model with the best a model can learn the point from other training data
- Proposed a memorization aware learning scheme that down-samples the training points that are already learned and can be memorized in next epochs. Thus the model can focus on harder not-memorized data points rather than memorizing easier points that are already learned
- Used formal languages as the test bed for extensive experiments and then moved toward natural language

