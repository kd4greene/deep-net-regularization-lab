# Regularizing Deep Networks: Activations, Dropout & L2

A controlled study of **what actually prevents overfitting**. It uses a reusable model builder and training harness, with learning curves tracked for every run on the balanced Forest Cover Type data (4,200 train / 1,400 validation / 1,400 test).

## Experiments
| Question | Best choice | Best validation accuracy |
|---|---|---|
| Which activation? | **Sigmoid** (vs. ReLU, tanh) | **78.5%** |
| Which learning rate? | 0.001 | 77.6% |
| How much dropout? | 0.0 / 0.3 by layer | 78.3% |
| How much L2 weight decay? | 1e-4 / 1e-4 | 77.2% |
| Dropout + L2 together | combined | 76.9% |
| "Everything" model + exponential LR decay | — | 69.3% |

**Takeaway:** each regularizer helped a little on its own, but **stacking every technique made the model worse**, because the combination over-regularized it. Validation–test gaps stayed at about 2 points or less throughout, so the comparisons hold up on unseen data.

**Skills:** experiment harness design · learning curves · dropout · L2 regularization · LR schedules

<sub>Built for Advanced Machine Learning & AI (DX703), M.S. in Data Science and Artificial Intelligence, Boston University, Fall 2026.</sub>
