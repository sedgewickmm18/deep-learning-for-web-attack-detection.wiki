### Introduction


### Approaches

The following article [Web Application Attack Detection using Deep Learning](https://www.researchgate.net/publication/345554621_Web_Application_Attack_Detection_using_Deep_Learning) proposes to convert the raw HTTP request data to a single fixed-length
string and pass it to an LSTM based autoencoder.
We could definitively do the same for stack traces.

Besides, the article proposes two separate LSTMs, an autoencoder to sift out anomalous requests that are potential attacks and a second one to classify attacks.

### Experiments

Applying gensim's word2vec to the selogger dataids.txt traces. 

There is nothing spectacular in this 
[notebook](https://github.com/sedgewickmm18/deep-learning-for-web-attack-detection/blob/main/PlayingAroundWithWord2Vec.ipynb), it serves as a starting point.


### Reference

* [word2vec for logs](https://chapeau.freevariable.com/2015/12/using-word2vec-on-log-messages.html)

* [Review of popular word embedding models for event log anomaly detection purposes](https://helda.helsinki.fi/bitstream/handle/10138/313630/Tuulio_Ville_Pro_gradu_2020.pdf?sequence=2&isAllowed=y):
Actually Ville compares various word embeddings and anomaly detectors. He looks into word2vec, facebook's FastText and doc2vec and because log messages tend to be short doc2vec is less efficient and Ville recommends to go with FastText, although he concedes that word2vec is almost as good. With word embeddings in place he can produce 300-dimensional vectors to pass to the actual anomaly detection.  

* [Automated Feature Learning for Intrusion Detection in Unstructured Log Data ](http://arno.uvt.nl/show.cgi?fid=147209)
This paper is a bit older than the previous one. Martijn settled for doc2vec implemented over gensim; the full architecture of his LSTM approach is shown on p. 21.

* [Word embedding with word2vec and fasttext](https://towardsdatascience.com/word-embedding-with-word2vec-and-fasttext-a209c1d3e12c)

* [RedHat's Log Anomaly Detector](https://log-anomaly-detector.readthedocs.io/en/latest/index.html#)
is based on word2vec as word embedding and self organizing maps to cluster the results.
