Welcome to the RAA wiki!

TODO:
* Add learning curves for all results.
* Correct the normalized Adjacency matrix linear kernel (Avoid common neighbour problem).
* Write more general motivation targeted to people outside the Graph representation learning field.
* Train RAA on AA+LDM embeddings on YouTube dataset.

* Improve NMI for synthetic data. We should get a NMI above 0.9. A "hack" might be to increase N of the network however, we should investigate other solutions.
* Finalise codebase as a complete product:
...* Collect all classes in a primary class that allows for a sklearn-like use.
...* Streamline the Visualisation class so everything works for all models + Add features.
...* Add broader label functionality.
...* Ensure inheritance consistency. 
...* CUDA support for dense kernel representation (Jaccard etc.).
...* Publish codebase as a pip installable package (seems easy enough).
...* Write documentation - eg. a readthedocs.io page.
