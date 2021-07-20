### Transformers

For a gentle introduction see Jay Alammar's blog entry ["The illustrated transformer"](https://jalammar.github.io/illustrated-transformer/). Transformers implement attention seeking in a 


Of course the transformer element can be combined with other well known Deep Learning elements like VAEs, see for example the [Transformer VAE github repo](https://github.com/Fraser-Greenlee/transformer-vae) to implement the following architecture.

<img src=https://github.com/Fraser-Greenlee/transformer-vae/raw/master/t-vae.png alt='t-vae'>
<tiny>(C) Fraser Greenlee</tiny>

For background see Fraser's article [Transformers as Variational Autoencoders](http://fras.uk/ml/large%20prior-free%20models/transformer-vae/2020/08/13/Transformers-as-Variational-Autoencoders.html) where he explain how to deal with posterior collapse. He implements a Maximum Mean Discrepancy Variational Autoencoder (MMD-VAE) with Transformers as encoders and decoders. MMD-VAE replace the standard reconstruction error with a moment matching expression. See the following [tutorial on MMD VAEs](https://ermongroup.github.io/blog/a-tutorial-on-mmd-variational-autoencoders/) and find a sample implementation in the following [github repo](