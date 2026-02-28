# chf-qrs-ml-comparison
CHF Morphology Detection from ECG
Beat-level Binary Classification using BIDMC-CHF Database

Paper: "Beat-level Detection of CHF-associated ECG Morphology using Multi-domain Features and Ensemble Classifiers"
Author: ALLR
Status: Under review — MDPI

Overview
This repository contains the full reproducible pipeline for beat-level binary classification of CHF-associated ECG morphology from the BIDMC Congestive Heart Failure Database.
Important: The task is not patient-level CHF diagnosis. All records in BIDMC-CHF come from confirmed CHF patients. The classifier distinguishes:

Class 0 — Normal: Beat annotated with symbol N (normal sinus morphology)
Class 1 — CHF-morphology: Any beat annotated with a symbol other than N (abnormal morphology associated with CHF)

