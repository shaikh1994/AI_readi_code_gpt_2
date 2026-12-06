# Figure captions (generated 2026-12-04 21:52)

**fig1_study_design**

Figure 1. Overview of the proposed study design. Clinical, CGM, wearable, environmental and questionnaire data from AI-READI are preprocessed with a leakage audit and a participant-level split, then evaluated through a staged modality-ablation programme (M0-M6) against a clinical-only baseline, followed by reliability and utility checks.

**fig2_cohort_overview**

Figure 2. AI-READI cohort. (a) Participants per diabetes study group, by clinical site. (b) Composition of the recommended train/validation/test partitions by study group (% of each partition).

**fig3_modality_availability**

Figure 3. Modality availability. (a) Participants with at least one observed feature per modality. (b) Most common combinations of available modalities (dots = modality present).

**fig4_missingness**

Figure 4. Missing data. (a) Distribution of per-feature missingness within each modality (box: IQR; each dot is one feature; number of features in brackets). (b) The twelve features with the highest missingness.

**fig5_distributions_by_group**

Figure 5. Distribution of HbA1c, BMI and mean CGM glucose across the four AI-READI study groups. Boxes show the interquartile range and median; dots are individual participants.

**fig6_leakage_audit**

Figure 6. Target-leakage audit. (a) Most important features of a model given unrestricted access to all numeric variables, coloured by modality. (b) Macro-F1 with unrestricted versus questionnaire-excluded features. Any performance difference requires investigation for potential target leakage.

**fig7_modality_ablation**

Figure 7. Modality ablation (XGBoost, preliminary). (a) Macro-F1 for each modality combination with 95% bootstrap confidence intervals (number of features in brackets); dashed line = clinical-only baseline. (b) Paired bootstrap difference in macro-F1 versus clinical only. Preliminary results; to be regenerated once environmental preprocessing is complete.

**fig8_shap_modality_share**

Figure 8. SHAP explainability for the clinical + wearable + CGM model (preliminary). (a) Top features by mean absolute SHAP value across participants and classes. (b) Share of total attribution contributed by each modality.

**fig9_timeline_PLACEHOLDER**

Figure 9. Indicative project timeline (PLACEHOLDER durations; to be confirmed with supervisors).

