# Replicability with a Public Seed: Optimal Correlated Sampling and Private Learning

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/public-seed-private-learning.html) | [DOI](https://doi.org/10.5281/zenodo.25741263) | [alphaXiv](https://www.alphaxiv.org/abs/2701.public-seed-correlated-sampling-private-learning)

Two analysts train on independent samples using a common random seed. They want identical models, but must protect their data even if the seed is disclosed. We determine the cost of these joint requirements in agnostic learning. For $M$ classifiers, excess error $\alpha$, disagreement $\rho$ and pure privacy $\varepsilon$, the constant-confidence sample complexity is $\Theta\left(\frac{\log^2 M}{\rho^2\alpha^2}+ \frac{\log M}{\varepsilon\rho\alpha}\right).$ Thus the privacy term can exceed the cost of private learning alone by a factor $1/\rho$. We also determine the high-confidence rate under both pure and approximate privacy. Our algorithm uses a general correlated sampler that preserves each requested distribution exactly while limiting how much the public seed amplifies changes in log odds. We prove a sharp disagreement bound for equal inputs, characterize all simultaneous optimizers and show how the same sampler handles unequal inputs. The common randomness consists of independent positive stable variables. The remaining private draw is categorical.

Research question: Can two analysts agree on the same classifier while protecting their data even if their shared random seed becomes public? The required sample size depends jointly on privacy and the allowed disagreement probability.

Keywords: replicable learning, public randomness, differential privacy, correlated sampling, agnostic classification, stable distributions
