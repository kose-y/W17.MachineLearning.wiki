<img src="../raw/main/materials/qcbCollaboratory_logo.png" width="100"/>

<br />

### Classification, performance and cross-validation


- Slides are available [here](https://drive.google.com/file/d/1qKNwowukfbEU-EPk6iizUqnIobbJv8Vy/view?usp=sharing).

<a href="https://drive.google.com/file/d/1qKNwowukfbEU-EPk6iizUqnIobbJv8Vy/view?usp=sharing"><img src="../raw/main/materials/day_2/day2_thumbnail.png" width=150px /></a>

- The video is available [here](https://www.youtube.com/watch?v=7Iy1BylhlSE)

<a href="https://www.youtube.com/watch?v=6bxlABMc-10"><img src="
https://img.youtube.com/vi/6bxlABMc-10/2.jpg" width=150px /></a>  


<br />

## Class materials

* Here is a (static) [Jupyter Notebook](http://nbviewer.jupyter.org/github/kose-y/W17.MachineLearning/blob/main/materials/day_2/Day-2_notebook.ipynb) with the code from day 2

* For a _**LIVE and editable**_ version of Jupyter Notebook: [![Binder](https://mybinder.org/badge.svg)](https://mybinder.org/v2/gh/kose-y/W17.MachineLearning/main?filepath=materials%2Fday_2%2FDay-2_notebook.ipynb)

The live version above does not require accounts or virtually anything installed on your own computer. It usually takes a few minutes (on average 3 min., certainly less than 10) for the notebook to be ready. But once it's on your screen, it runs smoothly.



### Synthetic dataset to practice classification

* [Click here](../raw/main/materials/day_2/Day2_testdataset.zip) to download the dataset used with Decision Trees.

Because this dataset presents a very simple and obvious pattern, it is a great way to practice the construction of classifiers. Here is a plot of how this dataset looks like:

<img src="../raw/main/materials/day_2/syntheticDataset.png" width=300px /></a>

### After-the-class practice

* [Click here](../blob/main/materials/day_2/banana_dataset.csv) for the Banana Dataset.


<br />

## Resources to use Jupyter Notebooks with other languages

* [Julia language](https://github.com/JuliaLang/IJulia.jl) for jupyter
* [R language](http://blog.revolutionanalytics.com/2015/09/using-r-with-jupyter-notebooks.html) for jupyter
* Kernel connecting [Matlab with jupyter](https://github.com/calysto/matlab_kernel)


<br />

## Non-technical reading about overfitting in biology

Overfitting is a classical problem in the Machine Learning literature, but is often overlooked in applications. Here's a famous quote from [John von Neumann](https://en.wikipedia.org/wiki/John_von_Neumann):

> With four parameters I can fit an elephant and with five I can make him wiggle his trunk.

We provide below a list of papers that discuss overfitting and its impact on quantitative biology and medicine. These are, of course, just a few examples - if you know of any other interesting resource, [please let us know](https://github.com/kose-y/W17.MachineLearning/wiki#contact).

[What You See May Not Be What You Get: A Brief, Nontechnical Introduction to Overfitting in Regression-Type Models](https://journals.lww.com/psychosomaticmedicine/Abstract/2004/05000/What_You_See_May_Not_Be_What_You_Get__A_Brief,.21.aspx), by Dr. Babyak, published in Psychosomatic Medicine

> Statistical models, such as linear or logistic regression or survival analysis, are frequently used as a means to answer scientific questions in psychosomatic research. Many who use these techniques, however, apparently fail to appreciate fully the problem of overfitting, ie, capitalizing on the idiosyncrasies of the sample at hand. Overfitted models will fail to replicate in future samples, thus creating considerable uncertainty about the scientific merit of the finding.

[Rules of evidence for cancer molecular-marker discovery and validation](https://www.nature.com/articles/nrc1322), by Dr. Ransohoff, published in Nature Reviews Cancer.

> This paper focuses in depth on the problem of OVERFITTING that, in DISCOVERY-BASED RESEARCH, could lead to promising but non-reproducible, results. Other problems or challenges to validity, described briefly, should be considered in similar depth.

[Applications of machine learning in animal behaviour studies](https://www.sciencedirect.com/science/article/pii/S0003347216303360), by Dr. Valleta et al., published in Animal Behaviour.

> ML algorithms can deal with nonlinearities and interactions among variables because the models are flexible enough to fit the data (as opposed to rigid linear regression models, for example). However, this flexibility needs to be constrained to avoid fitting noise (overfitting). Hyperparameters, specific to the ML algorithm, are tuned by cross-validation to strike a balance between underfitting and overfitting, known as the bias–variance trade-off (see Fig. 2a).

<br />

Finally, we also selected a list of papers that apply specific methods to avoid overfitting in biological and medical applications.

* [Controlling the Overfitting of Heritability in Genomic Selection through Cross Validation](https://www.nature.com/articles/s41598-017-14070-z), published in Scientific Reports.
* [Structural biology: Proteins in dynamic equilibrium](https://www.nature.com/articles/4681046a), published in Nature.
* [Prediction of ovarian cancer prognosis and response to chemotherapy by a serum-based multiparametric biomarker panel](https://www.nature.com/articles/6604630), published in British Journal of Cancer 
* [Improved estimation of SNP heritability using Bayesian multiple-phenotype models](https://www.nature.com/articles/s41431-018-0100-z), published in European Journal of Human Genetics
* [Model-based analysis of multishell diffusion MR data for tractography: How to get over fitting problems](http://onlinelibrary.wiley.com/doi/10.1002/mrm.24204/full), published in Magnetic Resonance in Medicine (2012).
* [Prevention of overfitting in cryo-EM (electron cryomicroscopy) structure determination](https://www.nature.com/articles/nmeth.2115), by Dr. Scheres, published in Nature Methods
* [Automated pulse discrimination of two freely-swimming electric fish during dominance contest](https://www.sciencedirect.com/science/article/pii/S0928425717300050), published in Journal of Physiology Paris.
* [Parameter estimation in systems biology models using spline approximation](https://bmcsystbiol.biomedcentral.com/articles/10.1186/1752-0509-5-14), published in BCM Systems Biology.

<br />

## Beyond accuracy

Below you will find a list of recent publications that go beyond accuracy, exploring precision and recall as better descriptors of the performance of their models. These papers were "randomly" selected in the literature.

* [A method to predict the impact of regulatory variants from DNA sequence](https://www.nature.com/articles/ng.3331), by Dongwon Lee et al. in Nature Genetics.
* [Critical Assessment of Metagenome Interpretation—a benchmark of metagenomics software](https://www.nature.com/articles/nmeth.4458), by Alexander Sczyrba in Nature Genetics.
* [A CRISPR-based screen for Hedgehog signaling provides insights into ciliary function and ciliopathies](https://www.nature.com/articles/s41588-018-0054-7), by David K. Breslow in Nature Genetics.
* [The genomic landscape of Neanderthal ancestry in present-day humans](https://www.nature.com/articles/nature12961), by Sriram Sankararaman et al. in Nature.
* [MetaMass, a tool for meta-analysis of subcellular proteomics data](https://www.nature.com/articles/nmeth.3967), by Fridtjof Lund-Johansen et al. in Nature Methods.

One common approach to using precision and recall is the construction of [ROC curves](https://en.wikipedia.org/wiki/Receiver_operating_characteristic). Here are a few review papers that discuss how this is employed in bio-medical applications.

* [Evaluating the added predictive ability of a new marker: From area under the ROC curve to reclassification and beyond](http://onlinelibrary.wiley.com/doi/10.1002/sim.2929/full), by﻿ Michael Pencina et al. in Statistics in Medicine
* [Receiver-operating characteristic (ROC) plots: a fundamental evaluation tool in clinical medicine.](http://clinchem.aaccjnls.org/content/39/4/561.short), by M H Zweig and G Campbell in Clinical Chemistry.
