Accumulated knowledge
---------------------
* Parameters and architecture
    * Capacity of the layers/latent space
    * Receptive field size
    * Learning rate
    * BN
    * Alpha
    * Initialization
    * Optimization
    * Regularization

TODO LIST
---------
* [ ] Profile the code and look for speedups
* [ ] Plot curves for loss, KLs, norm of gradient (per-layer), norm of activation (per-layer)
* [ ] Try random walks on the latent space: does the VAE separate relevant properties of the data on different dimensions?
* [ ] batchnorm?
* [ ] Prove that the multilayer architecture improves the performance of the model
    * [ ] Train two models with similar capacity
        * [ ] Nice images
        * [ ] Likelihood
    * [ ] Measure the contribution of the two pathways
        * [ ] Assess how much of the top layer is used
        * [ ] Assess how much we lose in terms of samples quality and likelihood if we disable it
* [ ] MNIST
    * [ ] Nice images
    * [ ] Likelihood
* [ ] Cifar10
    * [ ] Nice images
    * [ ] Likelihood
* [ ] Bedroom 32x32
    * [ ] Nice images
    * [ ] Likelihood
* [ ] Bedroom 64x64
    * [ ] Nice images
    * [ ] Likelihood
* [ ] Semi-supervised setting

SOTA
----
* MNIST
* Cifar10
* LSUN bedrooms