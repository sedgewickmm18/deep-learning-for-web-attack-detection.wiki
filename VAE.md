### Introduction

To get a good overview on variational inference I'd start with the following [introductory text](https://mpatacchiola.github.io/blog/2021/01/25/intro-variational-inference.html)

### First steps

I implemented a variation NN with regular ELBO and the importance weighted variant for a different use case: approximating the distribution of vibration with regard to speed. Hence it's not an autoencoder in the strict sense - because it doesn't need a decoder.

As with regular VAEs loss function is the negative ELBO = Eq[log p(x|z)]−KL(q(z)∥p(z)), computing the log likelihood of the observed data (Y-axis !) and balancing it with the KL divergence between the variational distribution and the prior. For the latter we take samples from the encoder for the observed data (X-axis) and compute the log likelihood difference for them.

I also implemented the importance weighted ELBO. It turned out that it took less than half the epochs to train on an IWAE ELBO with 10 samples compared to the regular ELBO and that the results are significantly better.

Here the corresponding notebook](https://github.com/sedgewickmm18/mmfunctions/blob/master/MonitorKDEAnomalyScorePump096.ipynb)

So I'm getting the following code-snippet for the iwae ELBO. 

<tiny> I'm including it here because I never get it right the first (or second or even third) time when I code stuff like that.</tiny>

```
    def iwae(self, x, y, k_samples):                                                                                                         
                                                                                                                                             
        log_iw = None                                                                                                                        
        for _ in range(k_samples):                                                                                                           
                                                                                                                                             
                                                                                                                                             
            # Encode - sample from the encoder                                                                                               
            #  Latent variables mean,variance: mu_enc, log_var_enc                                                                           
            # y_pred: Sample from q(z|x) by passing data through encoder and reparametrizing                                                
            y_pred, mu_enc, log_var_enc = self.forward(x)                                                                                    
                                                                                                                                             
            # there is not much of a decoder - hence we use the identity below as decoder 'stub'                                             
            dec_mu = mu_enc                                                                                                                  
            dec_log_var = log_var_enc                                                                                                        
                                                                                                                                             
            # Sample from p(x|z) by sampling from q(z|x), passing through decoder (y_pred)                                                   
            # likelihood of observing y given Variational decoder mu and sigma - reconstruction error                                        
            log_qzCx = ll_gaussian(y, dec_mu, dec_log_var)                                                                                   
                                                                                                                                             
            # KL (well, not true for IWAE) - prior probability of y_pred w.r.t. N(0,1)                                                       
            log_pz = ll_gaussian(y_pred, self.prior_mu, torch.log(torch.tensor(self.prior_sigma)))                                           
                                                                                                                                             
            # KL (well, not true for IWAE) - probability of y_pred w.r.t the decoded variational likelihood                                  
            log_pxCz = ll_gaussian(y_pred, dec_mu, dec_log_var)                                                                              
                                                                                                                                             
            i_sum = log_qzCx + log_pz - log_pxCz                                                                                             
            if log_iw is None:                                                                                                               
                log_iw = i_sum                                                                                                               
            else:                                                                                                                            
                log_iw = torch.cat([log_iw, i_sum], 1)                                                                                       
                                                                                                                                             
        # loss calculation                                                                                                                   
        log_iw = log_iw.reshape(-1, k_samples)                                                                                               
                                                                                                                                             
        iwelbo = torch.logsumexp(log_iw, dim=1) - np.log(k_samples)                                                                          
                                                                                                                                             
        return iwelbo.mean()                                    
```

### VAEs and Natural Language

[A Stable Variational Autoencoder for Text Modelling](https://www.aclweb.org/anthology/W19-8673.pdf)

together with the corresponding [github repo](https://github.com/ruizheliUOA/HR-VAE)

I'm looking into that tomorrow ... 


### References 

References that turned out to be useful. 

[Auto-Encoding Variational Bayes](https://arxiv.org/pdf/1312.6114)

[Important weighted autoencoders](https://arxiv.org/pdf/1509.00519.pdf)

[Tighter Variational Bounds are Not Necessarily Better](https://www.robots.ox.ac.uk/~mobile/Papers/2018ARXIV_rainforth.pdf)