Welcome to the che1147-bees wiki!

Representing Data/Featurization: Molecular fingerprint

Models used: Random Forest, Graph Kernel

Baseline model used: mean 

Evaluation Metrics: Report Confusion Matrix (in code/documentation), F1 

Important to consider while making this model, we'll need to decide if we want it to be more sensitive to false negatives or false positives.

| FP/FN (ratio) | plain language | drawback |
|-|-|-|
| higher | Agrochemicals that are o.k. for bees are recommended as 'do not use' | limits design space of agrochemicals|
| low | Agrochemicals which are harmful for bees are recommended as 'o.k. to use' | harms bees |