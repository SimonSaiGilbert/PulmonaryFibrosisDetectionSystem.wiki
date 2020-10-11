# Sprint 1

This project was completed for BU ENG EC601's term project during the Fall 2020 semester. This project is focussed on the [Kaggle OSIC Pulmonary Fibrosis Progression challenge](https://www.kaggle.com/c/osic-pulmonary-fibrosis-progression). We have named out product **F-PuPS**, which stands for *Fibrotic Pulmonary Prediction System*.

## Product Mission

Our product mission is as follows:

> F-PuPS (Fibrotic Pulmonary Prediction System) is a secure machine learning system that allows clinicians to provide Idiopathic Pulmonary Fibrosis patients with an accurate prognosis. F-PuPS improves prognosis accuracy by utilizing machine learning and requires only a single lung scan whereas conventional methods require multiple.

## Minimum Viable Product

A system that has the following features:

- Security: patients’ data cannot be accessed except by them or their physician
- Speed: patients’ data should be analyzed quickly to expediently give them a diagnosis
- Accuracy: prognosis should be as accurate (or better) than conventional methods that require multiple scans
- Practical interface: doctor should be able to feed scans into system with minimal preprocessing (ideally none)

## MVP User Stories

- As a radiologist I want to rapidly analyze a given CT scan and predict IPF progression for my patients.
- As a patient I want to know the progress of my disease without having to go to multiple doctor visits to get multiple scans.
- As a patient I want to understand my disease’s progression over time and what my expected quality of life will be.
- Both doctors and patients want their data to be secure and for the prognosis to be accurate.

## Background on Computers + Medical Imaging

- Several attempts in the 1960s were made to develop computer systems that could replace radiologists
    - Ultimately these systems had very little value
    - Summing up 30 years of experience, one physician wrote “[A]fter many years we have concluded that we should stop trying to make computers act like diagnosticians.”
- In the early 1980s, systematic research and development of CAD began
    - CAD: Computer-Aided Diagnosis (equally consider the role of physicians and computers)
    - It was assumed that computer algorithms should be developed based on an understanding of how radiologists read images
    - First CAD patent: 1987
    - CAD promotion was required, confidence was low, skepticism was high
- The 21st century has seen the emergence of machine learning for CAD

*Doi et. al.: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC1955762/*

*Engle: https://muse.jhu.edu/article/402657*

## Existing Technologies

- Machine learning based technologies provide the greatest performance for modern medical imaging analysis tools
- Existing Work
    - ChexNet (Rajpurkar et. al.) - Identified pneumonia in CT images using a convolutional neural network (CNN)
        - Showed that specific pathologies could be identified more accurately than human radiologists using CNNs
    - DeepLung (Zhu et. al.) - Identified pulmonary lung nodules in MRI images
        - Used 3D Convolutions in the CNN, which allowed better spatial correlation of voxels
    - Hu et. al. - Identified schizophrenia from structural MRI scans of the brain
        - Showed that CNNs can identify non-structural pathologies from medical imaging scans

*Rajpurkar et. al.: https://arxiv.org/pdf/1711.05225.pdf*

*Zhu et. al.: https://arxiv.org/pdf/1801.09555.pdf*

*Hu et. al.: https://arxiv.org/pdf/2003.08818.pdf*

## Measuring Algorithm Performance

- For medical image analysis, this is a nontrivial task
- For a segmentation task, we can use the Dice Coefficient (F1 Score)
    - This is because we are comparing pixel areas against each other
- For the FVC measurement task, we are comparing two continuous values against each other
    - The Kaggle competition calls for a “modified Laplace Log Likelihood”

![](https://miro.medium.com/max/700/1*YZudFQ0ChAUV1TycWc3C-A.png)

*Dice Coefficient Image From: https://towardsdatascience.com/metrics-to-evaluate-your-semantic-segmentation-model-6bcb99639aa2*

*Laplace Log Likelihood Calculation From: https://www.kaggle.com/c/osic-pulmonary-fibrosis-progression/overview/evaluation*

## Environment Setup

- As a group, we have decided to use the Anaconda Python distribution
    - This allows us easier environment control
    - Rapid recreation of environment on servers
- Our Github repository contains an environment.yml file which can be used to recreate the environment with a single command
    - Responsibility falls to developers to keep it updated
    - Integrates well into Github branching model - if a developer makes a change in a branch, it can be reconciled with other developers through a PR

