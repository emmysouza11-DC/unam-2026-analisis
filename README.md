# UNAM 2026 Admission Exam — Statistical Anomaly Detection

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)
![SciPy](https://img.shields.io/badge/SciPy-stats-8CAAE6?logo=scipy)
![LaTeX](https://img.shields.io/badge/Paper-LaTeX-008080?logo=latex)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

In 2026 UNAM ran its undergraduate admission exam **online for the first time**, and published results showed an unusual rise in high scores. This project tests, with open data, whether that change fits the exam's historical variation or is a genuine anomaly.

**Answer:** it is an anomaly. The 2026 score distribution diverges from the 2021–2025 baseline by **80–160×** the normal year-to-year variation, and the shape of the change points to an external factor rather than a generational improvement.

| Key result | Value |
|---|---|
| Valid scores analyzed | **873,895** (2021–2026, from 1,027,716 raw rows) |
| KL divergence, 2026 vs. 2021–2025 | **0.339 nats** (normal year-to-year range: 0.002–0.004) |
| Kolmogorov–Smirnov statistic D | **0.293** (normal range: 0.009–0.031) |
| Change in median score | **52 → 71** correct answers (+19) |
| Consistency | Same pattern in all **4 knowledge areas** |

![2021–2025 vs. 2026 score distributions](Dist_2021-2025_vs_2026.png)

## Method

- **Data cleaning:** removed null and zero scores (absentees and invalid records); kept the "accredited" variable's nulls because dropping them would keep only admitted applicants and bias the distribution upward.
- **Distributions:** one histogram bin per correct answer (0–120), normalized to probabilities, with ε = 1e-9 smoothing to avoid log(0).
- **KL divergence** D<sub>KL</sub>(P‖Q), with 2026 as P and the 2021–2025 baseline as Q, compared against the KL between historical years to define what "normal" variation looks like.
- **Kolmogorov–Smirnov test:** the D statistic is used as an **effect size**, because with ~874K observations the p-value collapses to zero for almost any difference.
- **Shape analysis:** skewness, kurtosis, median and per-area breakdown.

![Historical KL variation vs. 2026](KL_contrast.png)

## Findings

1. **The shift is drastic.** KL and KS both place 2026 far outside the historical range.
2. **It is not a uniform improvement.** The low-to-mid part of the distribution is almost identical to previous years, while a **second population emerges at high scores** (skewness ≈ 0.8 → 0; kurtosis ≈ 0 → −1.1).
3. **It happens in every area,** ranked identically by KL and KS: Social Sciences (0.444 nats) → Biology / Chemistry / Health → Physics / Math / Engineering → Humanities / Arts (0.207 nats).

![Score distributions by knowledge area](Distribution_by_area.png)

## Limitations

- Third-party data collected by web scraping, not audited for accuracy.
- KL and KS detect the anomaly and its shape, not its cause; the "external factor" reading rests on the shape of the change, not on a causal test.
- The analysis is by knowledge area; a degree-program × campus breakdown would better locate where the anomaly concentrates.
- Results of the in-person control exam are not available as open data.

## Repository structure

| File | Content |
|---|---|
| `UNAM.ipynb` | Full analysis: loading, cleaning, descriptive statistics, KL / KS |
| [`Atypical_score_analysis_UNAM_2026.pdf`](Atypical_score_analysis_UNAM_2026.pdf) | Research paper with methodology and results |
| `analysis_unam_2026.tex` | LaTeX source of the paper |
| `*.png` | Figures used in the paper and this README |
| [`es/`](es/) | Original Spanish version of the paper (PDF, LaTeX source and figures) |

## Reproducibility

1. Download the data from the source repository (below).
2. Place the CSV in the path set at the top of the notebook.
3. Run all cells in order.

Dependencies: `pandas`, `numpy`, `scipy`, `matplotlib`, `seaborn`.

## Data source

Community repository [agn3si/ResultadosUNAM---data](https://github.com/agn3si/ResultadosUNAM---data), built by scraping the public results pages of DGAE-UNAM. This project links to the original source and does not re-host the data.

## Author

**Emmanuel Ramírez Souza** · Business Engineering student (Universidad de Guadalajara) · Applied AI & Data Science (MIT Professional Education)
[LinkedIn](https://www.linkedin.com/in/emmanuel-souza-ab9259341/) · [GitHub](https://github.com/emmysouza11-DC) · Independent project, not affiliated with UNAM.

---

<details>
<summary><b>Versión en español</b></summary>

### Análisis estadístico del examen de admisión UNAM 2026

En 2026 la UNAM aplicó por primera vez su examen de admisión a licenciatura en línea, y los resultados mostraron un incremento inusual en los puntajes altos. Este proyecto examina, con datos abiertos, si ese cambio es compatible con la variación histórica del examen o constituye una desviación atípica.

**Hallazgos principales**

- La divergencia KL de 2026 frente al histórico 2021–2025 alcanzó **0.339 nats**, entre **80 y 160 veces** la variación normal año a año.
- El estadístico D de Kolmogórov–Smirnov fue de **0.293**, frente a un rango histórico de 0.009–0.031.
- El cambio no es un desplazamiento uniforme: la parte baja-media de la distribución se mantiene casi idéntica al histórico, mientras emerge una **segunda población** en los puntajes altos. La mediana pasó de 52 a 71 aciertos.
- El patrón es consistente en las cuatro áreas de conocimiento, con mayor magnitud en Ciencias Sociales.

**Método.** Se analizaron 873,895 puntajes válidos (2021–2026). Se compararon las distribuciones con divergencia KL y prueba KS, usando el estadístico D como tamaño de efecto, porque con una muestra tan grande el p-valor se vuelve cero ante casi cualquier diferencia.

**Limitaciones.** Datos de terceros obtenidos por web-scraping; las pruebas detectan la anomalía y su forma, pero no su causa; el análisis es por área y no por carrera-plantel; no incluye el examen presencial de control.

**Reproducibilidad.** Descarga los datos del repositorio fuente, coloca el CSV en la ruta indicada al inicio del notebook `UNAM.ipynb` y ejecuta las celdas en orden. El documento completo en español está en [`es/Análisis_puntajes_atípicos_UNAM_.pdf`](es/An%C3%A1lisis_puntajes_at%C3%ADpicos_UNAM_.pdf).

**Fuente de datos:** [agn3si/ResultadosUNAM---data](https://github.com/agn3si/ResultadosUNAM---data). Proyecto independiente, sin afiliación con la UNAM.
</details>
