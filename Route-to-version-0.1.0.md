This is a page to help reviewers and contributors understand the grand plan behind all of the PRs.

The code for the current working paper is experimental and evolving. At the time of writing the latest versions are in giovannic:feat/bottom_up and giovannic:feat/linear_attention branches.

As it becomes clear what code needs to become stable, we will test it and merge it into master. Stable code should be tested, documented and well designed to reduce technical debt for future experiments.

Version 0.1.0 will include code to recreate the published (and exploratory) experiments which were run in preparation for the 2026 ICML submission:

 1. **Memory efficient fitting**: we experimented with alternative training loops and `Token` classes which consumed less memory and scaled to more parameters.
 2. **Likelihood factorisation**: we implemented a training loop which efficiently trained large hierarchical models.
 3. **Encoder only architecture**: we moved from an encoder-decoder architecture to a simpler encoder-only architecture
 4. **Linear attention**: to further scale our method we implemented linear attention (when no independence was specified) to consume even less memory.
 5. **Sequential inference**: sequential inference is when you learn a posterior, and use that posterior to sample more relevant training data for a subsequent round of training.

Version 0.1.0 should support parameter inference of large scale hierarchical models with functional observations.

This is a working page which we will update with more context as needed