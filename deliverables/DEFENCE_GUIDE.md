# Defence preparation

**Why use grouped validation?** Multiple observations share a location or customer profile. Ordinary random splits can put related records in both development and test data. Group separation measures generalization to unseen groups.

**Why use ROC-AUC?** It measures ranking across decision thresholds. Accuracy depends on the threshold and can be misleading when classes are imbalanced.

**What is data leakage?** Using information from validation or test records to train, select or calibrate a model. Preprocessing is fitted inside training folds.

**Why LightGBM?** It had the best development selection metric among the tested fixed configurations. The held-out results were assessed after selection.

**What is SHAP?** A feature attribution method explaining how predictors contribute to model scores. It does not prove causation.

**What does the target mean?** The model classifies climate-sensitive recorded deaths; it is not estimating population mortality incidence. Age and year are the leading SHAP features; they may reflect underlying clinical and reporting factors.

Read the actual output tables and notebook code before a defence. These materials are AI-assisted; the portal prohibits AI-generated assessed content.
