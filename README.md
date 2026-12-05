# mlcode notebooks

Colab notebooks for the 45 PyTorch problems on [mlcode](https://mlcode.tech).

PyTorch has no WebAssembly build, so these problems cannot run in the browser.
Colab provides Python with torch installed, so they run there without a local
Python installation.

A CPU runtime is enough. If Colab cannot allocate a runtime, save a copy in
Drive and see [connection help](https://mlcode.tech/guide#colab-connection).

| Problem | Open |
| --- | --- |
| AdamW as a torch Optimizer | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-adamw-from-scratch.ipynb) |
| Autograd | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-autograd.ipynb) |
| Gradient Boosting with Any Loss | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-autograd-boosting.ipynb) |
| K-Means with Batched Restarts | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-batched-kmeans.ipynb) |
| Batch Norm as an nn.Module | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-batchnorm-module.ipynb) |
| Length-Bucketed DataLoader | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-bucketed-dataloader.ipynb) |
| Causal Dilated Convolution | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-causal-conv1d.ipynb) |
| Causal Multi-Head Self-Attention | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-causal-mha.ipynb) |
| Resume Training Exactly | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-checkpoint-resume.ipynb) |
| A Small CNN for Digits | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-cnn-digits.ipynb) |
| Convolution with Unfold | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-conv2d-unfold.ipynb) |
| Affine Coupling Flow | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-coupling-flow.ipynb) |
| Custom Autograd Function | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-custom-logsumexp.ipynb) |
| Mini-batch Training with DataLoader | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-digits-dataloader.ipynb) |
| DQN Loss and Target Network | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-dqn-loss.ipynb) |
| An Honest Evaluation Loop | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-eval-loop-metrics.ipynb) |
| Semi-Supervised GCN | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-gcn-semi-supervised.ipynb) |
| Gaussian Mixture with torch.distributions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-gmm-distributions.ipynb) |
| Gradient Accumulation | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-grad-accumulation.ipynb) |
| Batched Graph Classification | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-graph-batching.ipynb) |
| Hessian Vector Products | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-hessian-vector-product.ipynb) |
| Predict the Noise Too | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-heteroscedastic-regression.ipynb) |
| Estimate Mutual Information | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-infonce-mutual-information.ipynb) |
| Label Smoothing Cross Entropy | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-label-smoothing-loss.ipynb) |
| L-BFGS with a Closure | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-lbfgs-logistic-regression.ipynb) |
| Linear Autoencoder Meets PCA | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-linear-autoencoder.ipynb) |
| Forecast with an LSTM | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-lstm-forecaster.ipynb) |
| Monte Carlo Gradient Estimators | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-mc-gradient-estimators.ipynb) |
| Matrix Factorisation with Embeddings | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-mf-embeddings.ipynb) |
| Train a Classifier | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-mlp-classifier.ipynb) |
| Classify Padded Text with Masked Mean Pooling | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-padded-text-classifier.ipynb) |
| Poisson Regression by Maximum Likelihood | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-poisson-glm.ipynb) |
| REINFORCE with a Baseline | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-reinforce.ipynb) |
| Tune Ridge With a Hypergradient | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-ridge-hypergradient.ipynb) |
| Custom Autograd Function: SiLU | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-silu-function.ipynb) |
| Word2Vec with Negative Sampling | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-skipgram-negative-sampling.ipynb) |
| Softmax Regression on Digits | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-softmax-regression-digits.ipynb) |
| Low Rank Image Compression | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-svd-compression.ipynb) |
| Temperature Scaling | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-temperature-scaling.ipynb) |
| Train a Tiny GPT to Copy | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-tiny-gpt-copy.ipynb) |
| Train a Linear Model | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-train-linear.ipynb) |
| Two-Tower Retrieval with In-Batch Negatives | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-two-tower-retrieval.ipynb) |
| Train a VAE on Digits | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-vae-digits.ipynb) |
| Variational Bayes with the Reparameterisation Trick | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-variational-regression.ipynb) |
| Deep Ensemble with torch.func | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArneshBanerjee/mlcode-notebooks/blob/main/torch-vmap-ensemble.ipynb) |

Each notebook asks for a code from the problem page. That code is what fetches
the hidden tests at grade time and records the attempt against your account, so
the tests and the reference solutions never live in this repository.

Generated by `scripts/generate_notebooks.py` in the main repository. Edits here
are overwritten.
