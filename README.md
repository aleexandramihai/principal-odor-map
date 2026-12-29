# principal-odor-map
Reproducing results from POM "Odor Islands in PCA Space" visualisation, using OpenPOM implementation and the SMILES Odors dataset

Adapted from: Lee, Brian K., et al. - “A principal odor map unifies diverse tasks in olfactory perception.” *Science* 381.6661 (2023): 999-1006

This notebook aims to reproduce the POM "Odor Islands in PCA Space" visualization. For this, I used the publicly available OpenPOM implementation and the SMILES Odors dataset, which was constructed using odor annotations from the GoodScents and Leffingwell datasets.

**Model and Methodology**

The model predicts the 138 perceptual odors descriptors from molecular graphs (SMILES dataset) and reproduces the continuous perceptual embedding space of the Odor Islands in PCA space, based on Lee et al., (2023). It is based on a Message Passing Neural Network (MPNN) with a 10-model ensemble implemented using functions from OpenPOM and DeepChem.

**Results**

* Single MPNN Model (Test ROC-AUC): 0.8588
* 10-Model Ensemble (Test ROC-AUC): 0.8868

**Resources**

* [OpenPOM library](https://pypi.org/project/openpom/)
* [OpenPOM GitHub repository](https://github.com/ARY2260/openpom)
* [SMILES Odors Dataset](https://www.kaggle.com/datasets/aryanamitbarsainyan/multi-labelled-smiles-odors-dataset/data)
