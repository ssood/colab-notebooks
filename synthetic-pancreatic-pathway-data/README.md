# Synthetic Pancreatic Cancer Pathway Data

Notebooks that generate and quality-assure **synthetic** patient-pathway data for pancreatic cancer care (multidisciplinary-team / MDT state generation, REDCap-style records, NSW pathway simulation). All data is synthetic/simulated — no real patient records — but the domain is health research, so treat with care before wide sharing.

> ⚠️ **Synthetic health-research data.** No real patient/individual records — all data is simulated — but this folder covers a health-related research topic.

## Notebooks

| Notebook | What it does | Key libraries | Runtime |
|---|---|---|---|
| [`Conditional_MDT_State_Generator_v2_Colab.ipynb`](./Conditional_MDT_State_Generator_v2_Colab.ipynb) | Conditional MDT-State Generator v2 | `google`, `zipfile` | Colab |
| [`IM_Score_Analysis-4.ipynb`](./IM_Score_Analysis-4.ipynb) | CELL 1 — INSTALL DEPENDENCIES | `IPython`, `collections`, `datetime`, `google`, `ipywidgets`, `matplotlib` | Colab |
| [`Pancreatic QA colab notebook_v2.ipynb`](./Pancreatic%20QA%20colab%20notebook_v2.ipynb) | QA Notebook for Pancreatic Synthetic Data | `datetime`, `google`, `matplotlib`, `numpy`, `os`, `pandas` | Colab |
| [`Synthetic Pathway Generator v1 Colab.ipynb`](./Synthetic%20Pathway%20Generator%20v1%20Colab.ipynb) | Synthetic Pathway Generator v1 Upload the ZIP package, unzip it, run the generator, and download outputs. | `google`, `zipfile` | Colab |
| [`Synthetic Pathway Generator.ipynb`](./Synthetic%20Pathway%20Generator.ipynb) | Synthetic Pathway Generator v1 — Single Colab Notebook | `google`, `numpy`, `pandas` | Colab |
| [`Synthetic_Pathway_Generator_(with_comments)-2.ipynb`](./Synthetic_Pathway_Generator_(with_comments)-2.ipynb) | Synthetic Pathway Generator v1 with comments— Single Colab Notebook | `google`, `numpy`, `pandas` | Colab |
| [`Synthetic_Pathway_Generator_Single_Colab.ipynb`](./Synthetic_Pathway_Generator_Single_Colab.ipynb) | Synthetic Pathway Generator v1 — Single Colab Notebook | `google`, `numpy`, `pandas` | Colab |
| [`Synthetic_v5_Data_Assurance_Colab.ipynb`](./Synthetic_v5_Data_Assurance_Colab.ipynb) | Synthetic v5 REDCap MDT Data Assurance Notebook | `google`, `numpy`, `pandas` | Colab |
| [`Synthetic_v5_REDCap_MDT_Generator_Colab.ipynb`](./Synthetic_v5_REDCap_MDT_Generator_Colab.ipynb) | Synthetic v5 REDCap-Mirrored MDT Generator | `google` | Colab |
| [`one_click_pancreatic_QA_colab_notebook (2).ipynb`](./one_click_pancreatic_QA_colab_notebook%20(2).ipynb) | One-click QA Notebook for Pancreatic Synthetic Data | `datetime`, `google`, `matplotlib`, `numpy`, `os`, `pandas` | Colab |
| [`one_click_pancreatic_QA_colab_notebook_v2.ipynb`](./one_click_pancreatic_QA_colab_notebook_v2.ipynb) | One-click QA Notebook for Pancreatic Synthetic Data | `datetime`, `google`, `matplotlib`, `numpy`, `os`, `pandas` | Colab |
| [`simulate_synthetic_pancreatic_nsw.ipynb`](./simulate_synthetic_pancreatic_nsw.ipynb) | simulate synthetic pancreatic nsw | `dataclasses`, `math`, `numpy`, `pandas`, `typing` | Colab |