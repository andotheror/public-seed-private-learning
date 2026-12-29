# Replicability with a Public Seed: Optimal Correlated Sampling and Private Learning

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/public-seed-private-learning.html) | [DOI](https://doi.org/10.5281/zenodo.25741263)

Can two analysts training on independent data obtain identical classifiers while keeping each record private even if their common seed becomes public?

For agnostic learning with M candidate classifiers, the worst-case constant-confidence sample complexity under pure privacy is of order (log M)²/(ρ²α²) + log M/(ερα). Here α is excess classification error, ρ is the probability allowed for disagreement and ε is the privacy budget. The second term captures the additional cost of asking private draws to agree. A correlated sampler uses positive stable variables to preserve the requested output laws exactly while controlling conditional log odds. The paper characterizes optimal samplers for equal inputs and derives high-confidence learning bounds under both pure and approximate privacy.

Keywords: replicable learning, public randomness, differential privacy, correlated sampling, agnostic classification, stable distributions
