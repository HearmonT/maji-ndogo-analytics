\# Maji Ndogo Farm Survey: Statistical Audit Findings Report



\## 1. Executive Summary



This audit evaluates whether the Maji Ndogo Ministry of Agriculture's 5,654-field farm survey is statistically consistent with independent IoT weather station readings and reliable enough to support funding allocation. After resolving three structural ingestion anomalies, we profiled regional and physical distributions, validated parametric assumptions via the Central Limit Theorem, ran one-sample t-tests against published station rainfall averages, and re-tested all five weather stations using independent two-sample Welch's t-tests through a modular data pipeline. One-sample tests flagged statistically significant rainfall discrepancies at 4 of 5 stations against fixed reference constants ($p \\le 0.00549$), but two-sample Welch's t-tests comparing full field and sensor distributions found no statistically significant differences across any of the 15 station-variable comparisons ($p > 0.05$ throughout). The divergence reflects the difference between testing against zero-variance published constants versus comparing two noisy real-world measurement distributions. Conditional on enforcing the documented cleaning pipeline and resolving a low-elevation minimum-temperature anomaly, the survey dataset is sufficiently consistent with independent sensor records to support Ministry funding decisions.



\---



\## 2. Background



A government audit placed the Ministry of Agriculture's funding allocation on hold pending independent verification of the Maji Ndogo farm survey. Relying on ad-hoc visual inspection or arbitrary tolerance windows (such as an unverified 1.5% threshold) creates two operational risks: rejecting valid field records due to natural environmental noise, or approving corrupted records that misallocate public funds.



Two datasets were examined:

\- \*\*Farm Survey Database (`Maji\_Ndogo\_farm\_survey\_small.db`):\*\* 5,654 field records spanning 5 rural provinces and 8 crop types, joined across geographic, weather, soil/crop, and farm management tables (18 raw features; 19 after merging weather-station field mappings).

\- \*\*Independent IoT Weather Station Network:\*\* 1,843 structured sensor observations (`Temperature`, `Rainfall`, and `Pollution\_level`) extracted from free-text logs across 5 weather stations (Stations 0–4).



Before statistical testing, three deterministic ingestion errors in the raw survey database were corrected across all analyses:

1\. Swapped `Annual\_yield` and `Crop\_type` column headers were restored to their proper fields.

2\. Negative `Elevation` entries were corrected to positive magnitudes.

3\. Crop-label typographical errors (`cassaval` → `cassava`, `wheatn` → `wheat`, `teaa` → `tea`) and trailing whitespace were standardized.



\---



\## 3. Method



To ensure every statistical claim could survive audit cross-examination without relying on ad-hoc thresholds, the investigation progressed through four stages:



1\. \*\*Exploratory Profiling \& Physical Plausibility Checks:\*\* We summarized mean rainfall across provinces, crop composition across fields, and mean minimum/maximum temperatures across five 250 m elevation bands (`0–1,250 m`) to verify whether basic environmental patterns behaved sensibly before running formal tests.

2\. \*\*Sampling Distribution \& Interval Validation:\*\* Because agricultural survey measurements are not guaranteed to be normally distributed, we drew 1,000 random samples ($n = 30$) from `Standard\_yield` to verify Central Limit Theorem convergence empirically, then constructed 95% t-based confidence intervals for overall yield and Station 0 rainfall.

3\. \*\*One-Sample Hypothesis Testing ($\\alpha = 0.05$):\*\* We compared field survey rainfall at each station against five fixed, published station reference averages using two-sided one-sample t-tests (`scipy.stats.ttest\_1samp`), alongside a cross-check of Station 0 average temperature (`Ave\_temps`) against its published reference (`13.4039 °C`). This test treats each published constant as an exact, error-free benchmark.

4\. \*\*Pipeline Refactoring \& Independent Two-Sample Welch's Testing ($\\alpha = 0.05$):\*\* To eliminate script drift across notebooks and replace fixed constants with raw sensor distributions, we refactored all ingestion and cleaning steps into documented Python modules (`data\_ingestion.py`, `field\_data\_processor.py`, `weather\_data\_processor.py`) driven by a single `config\_params` dictionary. We then ran 15 two-sided Welch's independent-samples t-tests (`equal\_var=False`) comparing field measurements against raw IoT sensor distributions across all 5 stations and 3 shared variables (`Temperature`/`Ave\_temps`, `Rainfall`, and `Pollution\_level`). Welch's test does not assume equal variance or equal sample sizes between field surveys and IoT gauges.



\---



\## 4. Findings



\### F-1: Survey rainfall exhibits a more than twofold spread across rural provinces, establishing strong regional heterogeneity



!\[Exhibit A — Mean Rainfall by Province](exhibits/exhibit-a-rainfall-by-province.png)



Computed provincial averages range from \*\*723.63 mm\*\* in `Rural\_Amanzi` and \*\*791.35 mm\*\* in `Rural\_Kilimani` to \*\*1,325.94 mm\*\* in `Rural\_Hawassa`, \*\*1,584.88 mm\*\* in `Rural\_Akatsi`, and \*\*1,705.08 mm\*\* in `Rural\_Sokoto`. This computed fact confirms that Maji Ndogo spans distinct arid and high-rainfall agro-climatic zones rather than a uniform rainfall regime. Consequently, evaluating rainfall accuracy at the national level would mask local variance; all formal verification had to be stratified by individual weather station.



\---



\### F-2: Maximum temperatures decline consistently with elevation as physically expected, but minimum temperatures trend upward and high-elevation coverage is sparse



!\[Exhibit B — Mean Min and Max Temperature by Elevation Band](exhibits/exhibit-b-temperature-by-elevation.png)



Across the five 250 m elevation bands, mean `Max\_temperature\_C` decreases monotonically from \*\*33.76 °C\*\* (`0–250 m`) to \*\*28.28 °C\*\* (`1,000–1,250 m`), which is consistent with expected atmospheric cooling at higher altitudes. In contrast, mean `Min\_temperature\_C` rises monotonically from \*\*-8.22 °C\*\* in the lowest band to \*\*-1.18 °C\*\* in the highest band—a counterintuitive pattern that warrants metadata verification (such as checking whether regional latitude or nocturnal inversion effects explain colder lowland minima). Furthermore, the `1,000–1,250 m` band contains only \*\*17 fields\*\* compared to \*\*2,832 fields\*\* in the `500–750 m` band, so estimates at the upper elevation extreme carry substantially higher uncertainty and should not be over-interpreted.



\---



\### F-3: Empirical sampling behavior of survey yields closely matches Central Limit Theorem predictions, supporting parametric t-based inference



!\[Exhibit C — Central Limit Theorem Sampling Distribution of Standard Yield](exhibits/exhibit-c-clt-distribution.png)



Across 1,000 random samples of $n = 30$ drawn from all 5,654 fields (population `Standard\_yield` mean = \*\*0.5344\*\*, population variance = \*\*0.012498\*\*, 95% CI: \*\*0.5315 to 0.5373\*\*), the distribution of sample means forms a symmetric bell curve centered at \*\*0.5343\*\*. The empirical standard deviation of those sample means (\*\*0.0207\*\*) closely aligns with the theoretical standard error (\*\*0.0204\*\*). This computed result supports using t-based confidence intervals and hypothesis tests on station-level sample means even when raw field measurements are skewed.



\---



\### F-4: One-sample t-tests flag statistically significant rainfall discrepancies against fixed published reference averages at 4 of 5 weather stations



!\[Exhibit D — One-Sample t-Test Results Across All Five Weather Stations](exhibits/exhibit-d-one-sample-ttests.png)



When field rainfall was tested against published station reference means at $\\alpha = 0.05$, the null hypothesis was rejected at \*\*Station 0\*\* (field mean `1,522.89 mm`, $n = 1,375$, 95% CI `\[1,499.83, 1,545.96] mm` vs. published `1,575.95 mm`; $t = -4.51238$, $p = 0.00001$), \*\*Station 2\*\* (ref `1,690.96 mm`, $p = 0.00542$), \*\*Station 3\*\* (ref `905.19 mm`, $p = 0.00549$), and \*\*Station 4\*\* (ref `1,200.18 mm`, $p = 0.00064$); only \*\*Station 1\*\* (ref `577.38 mm`, $p = 0.06741$) showed no statistically significant difference. Under a true null hypothesis at $\\alpha = 0.05$, the probability of observing four or more false positives across five independent tests by chance alone is approximately \*\*0.003%\*\* (about 1 in 33,333), ruling out random Type I error as a plausible explanation. Notably, Station 0's average temperature (`Ave\_temps`) showed no significant departure from its published reference of `13.4039 °C` ($t = -0.48144$, $p = 0.63028$), indicating that the one-sample discrepancy was isolated to the rainfall benchmark comparison rather than a blanket station-mapping failure.



\---



\### F-5: Independent two-sample Welch's t-tests comparing full field and IoT sensor distributions find no statistically significant discrepancies across all 15 station-variable pairs



!\[Exhibit E — Two-Sample Welch's t-Test Results Across All Stations and Variables](exhibits/exhibit-e-welch-ttest-results.png)



Re-testing all five stations through the standardized pipeline against the raw IoT sensor distributions (`1,843` observations across `Temperature`, `Rainfall`, and `Pollution\_level`) yielded \*\*zero rejections out of 15 tests\*\* at $\\alpha = 0.05$ (for example, Station 0 returned $p = 0.90761$ for Temperature, $p = 0.21621$ for Rainfall, and $p = 0.56418$ for Pollution\_level; Station 1 Temperature returned $p = 0.47241$, with every remaining station-variable pair also exceeding $0.05$). This resolves the apparent contradiction with F-4: the one-sample test treated each published station average as an exact constant with zero uncertainty, magnifying small offsets caused by rounding, differing time windows, or aggregation methods, whereas Welch's two-sample test accounted for the real sampling variance present in both the field survey and the IoT sensors. Because the audit question asks whether two real-world measurement systems agree within natural variability, the two-sample Welch's comparison provides the more appropriate evidential basis.



\---



\## 5. Limitations



This audit supports statistical consistency between the cleaned survey and IoT sensors, but five boundaries constrain what it can claim:



\- \*\*Unverified Provenance of Published Reference Constants:\*\* We do not have metadata explaining how the five fixed station averages used in F-4 were computed (e.g., whether they represent multi-year historical baselines, rounded summaries, or a different seasonal window). While F-5 confirms alignment with the active IoT sensor logs, the exact source of the published-constant offset remains unverified.

\- \*\*Failure to Reject $H\_0$ Is Not Proof of Exact Equivalence:\*\* Across all 15 Welch's tests in F-5, $p > 0.05$ indicates insufficient statistical evidence of a mean discrepancy—not mathematical proof that field and sensor means are identical. Smaller station-variable subsets in the 1,843-row IoT dataset carry wider standard errors, which reduces statistical power to detect subtle calibration drifts (Type II error risk).

\- \*\*Sparse Subgroups in Exploratory Slices:\*\* High-altitude fields (`1,000–1,250 m`, $n = 17$) and rare crops such as `rice` ($n = 265$, 4.7% of fields—despite ranking among the top three crops by mean annual tonnage alongside `potato` and `tea`) represent small shares of the dataset. Subgroup decisions targeting these segments should not rely solely on aggregate averages without accounting for sample size.

\- \*\*Observational, Non-Causal Data:\*\* Survey associations (such as total `Yield\_tonnes` scaling with `Plot\_size\_ha`, which is largely an arithmetic effect of field area rather than productivity per hectare) are strictly descriptive and cannot establish causal drivers of crop yield.

\- \*\*Conventional Significance Threshold ($\\alpha = 0.05$):\*\* The 0.05 cutoff is an analytical convention rather than a physical law, and no formal multiple-testing adjustment (e.g., Bonferroni) was applied across the 15 two-sample tests; however, because none of the 15 unadjusted p-values fell below 0.05, a stricter family-wise correction would not alter the conclusion of F-5.



\---



\## 6. Verdict



I conclude that the cleaned Maji Ndogo farm survey dataset is \*\*statistically consistent with the independent IoT weather station records and is defensible for Ministry funding allocation\*\*, provided the documented data-cleaning pipeline is enforced as the mandatory ingestion layer. The initial rainfall red flags in F-4 came from comparing field averages against fixed published constants with zero modeled variance; once full IoT sensor distributions were tested directly through the production pipeline in F-5, all 15 comparisons across Temperature, Rainfall, and Pollution\_level showed no statistically significant divergence. Before releasing funds, I recommend the Ministry take two concrete follow-up actions: (1) retire ad-hoc notebook scripts in favor of the modular `FieldDataProcessor` and `WeatherDataProcessor` pipeline so the swapped-column, elevation-sign, and crop-typo fixes cannot regress, and (2) conduct a targeted metadata audit on the published station rainfall constants (F-4) and the lowland minimum-temperature readings (F-2) to close out the two remaining anomalies.



\*— Signed: Hearmon Tesfay\*



