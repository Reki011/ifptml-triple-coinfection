<div align="center">

# 🔺 IFPTML · Triple co-infection predictor

**Which compound can act against three pathogens at once?**

[![Open the web](https://img.shields.io/badge/▶_Open_the_web-live_demo-2f7d16?style=for-the-badge)](https://reki011.github.io/ifptml-triple-coinfection/)

![models](https://img.shields.io/badge/models-LDA%20·%20ANN%20·%20RF-064238)
![cases](https://img.shields.io/badge/cases-358%2C008-58ab23)
![compounds](https://img.shields.io/badge/compounds-154%2C991-58ab23)
![triples](https://img.shields.io/badge/organism%20triples-2%2C191-58ab23)
![runs](https://img.shields.io/badge/runs%20in-your%20browser-blue)

<a href="https://reki011.github.io/ifptml-triple-coinfection/"><img src="docs/overview.png" alt="Overview of the web tool" width="820"></a>

</div>

## ✨ What is it?

Co-infections with three pathogens (for example HIV-1, *Rhodococcus equi* and *Mycobacterium tuberculosis*) are hard to treat. This tool estimates the probability that **a single compound is active against all three**, using the **IFPTML** approach: **I**nformation **F**usion of ChEMBL assays + **P**erturbation **T**heory operators of LogP and PSA + **M**achine **L**earning.

*(ES) Herramienta web que predice si un compuesto puede ser activo frente a tres patógenos a la vez. Todo se calcula en el navegador, sin servidor.*

## 🧭 How to use it

| | Step | What you do |
|---|---|---|
| 1️⃣ | **Compound** | Pick one from the list, type a ChEMBL id, or enter your own LogP and PSA |
| 2️⃣ | **Three pathogens** | Choose organism, assay conditions, activity type and data quality for each |
| 3️⃣ | **Model** | Switch between LDA, ANN and RF |
| 4️⃣ | **Read the result** | Probability, class 0/1, what pushes the prediction, what-if maps |

## 🗺️ Scanning and heat map

* **Scan all compounds** – ranks the 154,991 compounds of the database for your three pathogens.
* **Scan all triples** – ranks the 2,191 organism triples for your compound.

The colour is the predicted probability on a fixed scale: 🟥 0 % → 🟧 25 % → 🟨 50 % → 🟩 75 % → 🟢 100 %.

<div align="center"><img src="docs/heatmap.png" alt="Heat map of organism triples" width="820"></div>

## 🤖 Models

| Model | Inputs | Sensitivity | Specificity | AUC |
|---|---|---|---|---|
| **LDA** | 6 variables (thesis equation) | 80.5 % | 84.8 % | 0.915 |
| **ANN** | 13 – 16 – 8 – 1 | 94.0 % | 82.3 % | 0.936 |
| **RF** | 100 trees | 73.5 % | 87.2 % | 0.927 |

Validation subset: 89,525 cases (2,348 positives). Coefficients, weight matrices and confusion matrices are in the **Equations and matrices** section of the web.

## 📚 Background

Built from the Master's thesis *Modelos Quimioinformáticos para el descubrimiento de fármacos en infecciones víricas múltiples* (Iker Zurutuza Basauri; directors Sonia Arrasate Gil and Humberto González-Díaz, EHU, 2024-2025), extended with ANN and RF models. Data from [ChEMBL](https://www.ebi.ac.uk/chembl/).

> ⚠️ Research tool. Predictions are computational estimates on preclinical data, not clinical advice.

## 📬 Contact

humberto.gonzalezdiaz@ehu.eus · iker.zurutuza@ehu.eus
