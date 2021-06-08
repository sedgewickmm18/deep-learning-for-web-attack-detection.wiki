### Introduction


### Approaches

The following article [Web Application Attack Detection using Deep Learning](https://www.researchgate.net/publication/345554621_Web_Application_Attack_Detection_using_Deep_Learning) proposes to convert the raw HTTP request data to a single fixed-length
string and pass it to an LSTM based autoencoder.
We could definitively do the same for stack traces.

Besides, the article proposes two separate LSTMs, an autoencoder to sift out anomalous requests that are potential attacks and a second one to classify attacks.

### Reference

* [word2vec for logs](https://chapeau.freevariable.com/2015/12/using-word2vec-on-log-messages.html)

* [Word embedding with word2vec and fasttext](https://towardsdatascience.com/word-embedding-with-word2vec-and-fasttext-a209c1d3e12c)