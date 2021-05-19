### Introduction

Please see the project's [README](https://github.com/sedgewickmm18/deep-learning-for-web-attack-detection) for an introduction on what should be achieved here.

### Stack trace recording

So far I've located an open source candidate, [NOD4J](https://github.com/k-shimari/nod4j) together with [selogger](https://github.com/takashi-ishio/selogger). NOD4J stands for Near-omniscient debugging tool for Java. It is described in some detail [here](https://www.sciencedirect.com/science/article/pii/S016764232100023X#!).


The Java flight recorder unfortunately takes samples periodically and thus misses calls, so it's not suitable for that task.

**Caveat**: We don't know the performance impact of stack recording.

### Anomaly detection

The initial idea came from the article [Detecting web attacks with end-to-end deep learning](https://www.researchgate.net/publication/335441100_Detecting_web_attacks_with_end-to-end_deep_learning). It describes how to build a call tree (a call hypergraph that takes the last N calls into account) and derive features from it. The authors apply a stacked denoising autoencoder and claim to achieve higher accuracy than non deep learning approaches such as SVM or Naive Bayes.

### Caveat

Some pages won't render properly if the Mediawiki math extensions are not installed. Please follow the instructions found [here](https://www.mediawiki.org/wiki/Extension:Math)