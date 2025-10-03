# High-Dimensional Feature (Biomarker) Selection

Modern cancer studies often generate **large-scale biomarker data** (e.g., genomics, proteomics, imaging). In many cases, the **number of biomarkers (`p`) far exceeds the number of samples (`n`)**. This imbalance (the “large p, small n” problem) makes traditional regression or survival analysis methods inapplicable.

Classical approaches such as **LASSO** and **Elastic Net** help by penalizing coefficients to select features, but these methods are:

* **Mean-based:** They focus on average effects and may miss heterogeneous signals.
* **Limited in scalability:** As the number of features (p) grows faster than the sample size (n), especially at an exponential rate, the space becomes increasingly sparse. This makes it harder to distinguish signal from noise.
* **Marginal in nature:** Evaluate associations between each feature and the outcome one at a time, without accounting for other covariates. This simplicity makes them scalable but also limits their ability to detect predictors that are only important conditionally or through interactions.

To address these limitations, **alternative selective methods** have been developed. These methods are tailored to **different research goals** such as:

* Capturing **time-varying genetic effects** in cancer progression.
* Identifying **biomarkers associated with survival** across different quantiles.
* Improving detection of **weak but important predictors** hidden in high-dimensional noise.

Below is a collection of advanced methods, organized as references for cancer researchers interested in **biomarker discovery**.

---

## Selective Methods for High-Dimensional Data
- [Mixed Modeling Approach for Genetic Effects in Longitudinal Phenotypes (2025)](#mixed-2025)
- [Discovery of Gene-Specific Time Effects on Survival (2024)](#gene-time-2024)
- [Inference for High-Dimensional Censored Quantile Regression (2023)](#hd-cqr-2023)
- [Quantile Forward Regression for High-Dimensional Survival Data (2023)](#qfr-2023)
- [Varying-Coefficient Regional Quantile via KNN–LASSO (2023)](#vc-knn-lasso-2023)
- [Sequentially Conditional GLMs (2020)](#sc-glm-2020)
- [Multiclass LDA with Ultrahigh-Dimensional Features (2019)](#lda-2019)
- [Forward Regression for Cox Models (2019)](#cox-forward-2019)
- [Lq-Norm Learning (2018)](#lq-2018)
- [IPOD Screening (2018)](#ipod-2018)
- [Conditional Screening (2018)](#cs-2018)
- [Partition-Based Screening (2017)](#partition-2017)
- [Quantile-Adaptive Model-Free Screening (2013)](#qa-2013)


<a id="mixed-2025"></a>
### Mixed Modeling Approach for Genetic Effects in Longitudinal Phenotypes (2025)  
**Summary:** Mixed-effects framework for **genetic association studies** using longitudinal biomarkers (e.g., repeated lab measures). Captures within-subject correlation and time trends to improve detection of genetic signals.  
Zhang, P., Albert, P. S., & Hong, H. G. (2025). *Annals of Applied Statistics*, 19(3), 2070–2087. [DOI](https://doi.org/10.1214/25-aoas2033) · PMID: [40893136](https://pubmed.ncbi.nlm.nih.gov/40893136/) · PMCID: [PMC12395449](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12395449/)

<a id="gene-time-2024"></a>
### Discovery of Gene-Specific Time Effects on Survival (2024)  
**Summary:** Book chapter describing methods to uncover **gene-specific, time-dependent survival effects**, important for personalized prognosis.  
Hong, H. G. (2024). In *Statistics in Precision Health* (pp. 501–511). Springer. [DOI](http://dx.doi.org/10.1007/978-3-031-50690-1_20)

<a id="hd-cqr-2023"></a>
### Inference for High-Dimensional Censored Quantile Regression (2023)  
**Summary:** Extends quantile regression to censored survival data with high-dimensional features. Provides **valid inference tools** with theoretical guarantees, enabling robust analysis beyond mean effects.  
Fei, Z., Zheng, Q., Hong, H. G., & Li, Y. (2023). *JASA*, 118(542), 898–912. [DOI](https://doi.org/10.1080/01621459.2021.1957900) · PMID: [37309513](https://pubmed.ncbi.nlm.nih.gov/37309513/) · PMCID: [PMC10259833](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10259833/)

<a id="qfr-2023"></a>
### Quantile Forward Regression for High-Dimensional Survival Data (2023)  
**Summary:** A **quantile-specific feature selection** method for censored outcomes. Allows biomarker effects to differ across survival quantiles (short vs long survival), with applications to cancer disparity analysis.  
Lee, E. R., Park, S., Lee, S. K., & Hong, H. G. (2023). *Lifetime Data Analysis*, 29(4), 769–806. [DOI](https://doi.org/10.1007/s10985-023-09603-w) · PMID: [37393569](https://pubmed.ncbi.nlm.nih.gov/37393569/) · PMCID: [PMC12128792](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12128792/)

<a id="vc-knn-lasso-2023"></a>
### Varying-Coefficient Regional Quantile via KNN–LASSO (2023)  
**Summary:** Dynamic modeling framework combining KNN-based local smoothing with LASSO. Captures **time-varying and region-specific effects** (e.g., age-related changes in risk).  
Park, S., Lee, E. R., & Hong, H. G. (2023). *Statistics in Medicine*, 42(22), 3903–3918. [DOI](https://doi.org/10.1002/sim.9839) · PMID: [37365909](https://pubmed.ncbi.nlm.nih.gov/37365909/) · PMCID: [PMC11370892](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11370892/)

<a id="sc-glm-2020"></a>
### Sequentially Conditional GLMs (2020)  
**Summary:** Sequential screening approach for ultrahigh-dimensional predictors in GLMs. Useful when biomarkers jointly matter but have weak marginal signals.  
Zheng, Q., Hong, H. G., & Li, Y. (2020). *Biometrics*, 76(1), 47–60. [DOI](https://doi.org/10.1111/biom.13122) · PMID: [31350909](https://pubmed.ncbi.nlm.nih.gov/31350909/) · PMCID: [PMC7136011](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7136011/)

<a id="lda-2019"></a>
### Multiclass LDA with Ultrahigh-Dimensional Features (2019)  
**Summary:** Extends linear discriminant analysis to **multiclass cancer classification** in ultrahigh-dimensional genomic data.  
Li, Y., Hong, H. G., & Li, Y. (2019). *Biometrics*, 75(4), 1086–1097. [DOI](https://doi.org/10.1111/biom.13065) · PMID: [31009070](https://pubmed.ncbi.nlm.nih.gov/31009070/) · PMCID: [PMC6810714](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6810714/)

<a id="cox-forward-2019"></a>
### Forward Regression for Cox Models (2019)  
**Summary:** Efficient forward-selection method for Cox models with high-dimensional covariates. Improves interpretability in survival studies with many candidate biomarkers.  
Hong, H. G., Zheng, Q., & Li, Y. (2019). *J Multivar Anal*, 173, 268–290. [DOI](https://doi.org/10.1016/j.jmva.2019.02.011) · PMID: [31007300](https://pubmed.ncbi.nlm.nih.gov/31007300/) · PMCID: [PMC6469712](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6469712/)

<a id="lq-2018"></a>
### Lq-Norm Learning (2018)  
**Summary:** Detects predictors with **heterogeneous short- vs long-term effects** on censored survival outcomes.  
Hong, H. G., Chen, X., Kang, J., & Li, Y. (2018). *Statistica Sinica*, 30(3), 1213–1233 (2020 print). [DOI](https://doi.org/10.5705/ss.202017.0537) · PMCID: [PMC7394456](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7394456/)

<a id="ipod-2018"></a>
### IPOD Screening (2018)  
**Summary:** Flexible, weighted screening method (Kolmogorov as a special case). Sensitive to **early vs late survival effects** in ultrahigh-dimensional data.  
Hong, H. G., Chen, X., Christiani, D. C., & Li, Y. (2018). *Biometrics*, 74(2), 421–429. [DOI](https://doi.org/10.1111/biom.12820) · PMCID: [PMC6495533](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6495533/)

<a id="cs-2018"></a>
### Conditional Screening (2018)  
**Summary:** Improves detection of **jointly important but marginally weak biomarkers** by conditioning on prior biological knowledge.  
Hong, H. G., Kang, J., & Li, Y. (2018). *Lifetime Data Analysis*, 24(1), 45–71. [DOI](https://doi.org/10.1007/s10985-016-9387-7) · PMCID: [PMC5494024](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5494024/)

<a id="partition-2017"></a>
### Partition-Based Screening (2017)  
**Summary:** Screening strategy that partitions covariates into groups, improving power to detect signals in ultrahigh-dimensional settings.  
Kang, J., Hong, H. G., & Li, Y. (2017). *Biometrika*, 104(4), 785–800. [DOI](https://doi.org/10.1093/biomet/asx052) · PMID: [29643546](https://pubmed.ncbi.nlm.nih.gov/29643546/) · PMCID: [PMC5890472](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5890472/)

<a id="qa-2013"></a>
### Quantile-Adaptive Model-Free Screening (2013)  
**Summary:** Model-free procedure using splines at quantile levels of interest. Identifies biomarkers that influence **specific parts of the outcome distribution** (e.g., extreme survival).  
He, X., Wang, L., & Hong, H. G. (2013). *Annals of Statistics*, 41(1), 342–369. [arXiv](https://arxiv.org/abs/1304.2186)


