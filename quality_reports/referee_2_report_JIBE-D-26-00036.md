# Referee 2 Report — JIBE-D-26-00036
**Date:** 2026-03-06
**Paper:** Impact of Global Value Chains on employment: A firm-level analysis of the Indian manufacturing sector
**Authors:** Anirudh Appala and Badri Narayan Rath (IIT Hyderabad)
**Journal:** Journal of Industrial and Business Economics (JIBE)
**Recommendation:** Reject (with encouragement to resubmit after major revision)
**Overall Score:** 59/100

---

## Summary

This paper investigates how GVC integration affects firm-level employment in Indian manufacturing, distinguishing between the extensive margin (a dummy for simultaneous exporting and importing) and the intensive margin (the product of import share and export intensity, adapting Hummels et al. 2001). Using CMIE ProwessIQ matched to ASI industry-level wages over 2009–2022 and a panel System GMM estimator, the authors find a positive employment effect at the extensive margin (Table 3, beta ≈ 0.169, significant at 10%) and a negative effect at the intensive margin among GVC firms (Table 4, beta ≈ −0.281, significant at 5%). The research question is important and the two-margin framework is conceptually coherent, but the paper has a fundamental flaw: the dependent variable (employment) is imputed from the firm wage bill divided by an industry-average wage, which conflates wage increases with employment growth and biases the GVC comparison in unknown ways. Beyond this, the GMM identification strategy is not credibly defended, the theoretical model is only loosely connected to the dynamic estimating equations, the COVID-19 period (2020–2021) is not addressed despite representing a regime change for GVC activity, and the paper does not decompose effects by GVC linkage direction or worker skill, both of which are standard in the GVC-employment literature. In its current form the paper falls below JIBE's standard for publication.

---

## Dimension Scores

| Dimension | Weight | Score | Notes |
|-----------|--------|-------|-------|
| Contribution & Novelty | 25% | 62 | Two-margin framework genuinely useful, but gap claim relative to Sasidharan et al. (2024) is overstated; no skill decomposition or forward/backward linkage distinction; policy conclusions are generic |
| Identification & Empirical Strategy | 30% | 55 | System GMM moment conditions not credibly defended; instrument count not reported; COVID-19 period entirely unaddressed; theory-to-estimation gap not bridged |
| Data & Evidence | 20% | 50 | Imputed employment is a fundamental validity threat; CMIE coverage bias for smaller firms unaddressed; robustness checks do not resolve either problem |
| Writing & Presentation | 15% | 68 | Generally readable; GMM diagnostics absent from tables; abstract lacks quantitative findings; notation inconsistent across theory and estimation sections |
| Journal Fit | 10% | 72 | Topic is appropriate for JIBE; current execution falls below journal bar on identification and data quality |
| **Weighted** | **100%** | **59** | (62×0.25) + (55×0.30) + (50×0.20) + (68×0.15) + (72×0.10) |

---

## Major Comments

**1. The dependent variable is imputed, not observed: a fundamental validity threat.**

The paper's employment variable L is constructed by dividing the firm wage bill (from CMIE ProwessIQ) by an industry-average wage from ASI at the 4-digit NIC level. This conflation creates at least three problems not acknowledged in the paper.

*First,* if GVC-participating firms systematically pay above the 4-digit industry average — which the exporter wage premium literature predicts (Verhoogen 2008, Amiti and Davis 2012) — then imputed L for GVC firms is systematically understated relative to non-GVC firms. The cross-sectional comparison underpinning Table 3 is biased in a direction that is not trivially signed.

*Second,* time-series variation in imputed L for a given firm reflects both actual employment changes and changes in the firm's wage relative to the (slowly-moving) ASI industry average. When firms deepen GVC integration and simultaneously raise wages (e.g., by hiring more skilled workers), the GMM estimator attributes the measured "decline" in L to the increase in embeddedness — even though actual headcount may have been unchanged or increased. This could produce the negative intensive margin result in Table 4 as a pure measurement artefact.

*Third,* the log real wage appears as a regressor in the same equation. If L = firm wage bill / ASI average wage, and the regression controls for log(real wage), the dependent variable and the control are mechanically related, biasing all coefficient estimates.

The authors must either obtain actual headcount data, provide a formal bounding exercise on the measurement error bias, or reframe the dependent variable as "wage-bill-adjusted labor input" while acknowledging the limitations for employment interpretation.

**2. The System GMM identification strategy is not credibly defended.**

For System GMM to be valid, three conditions must be met, none of which is adequately addressed.

(a) *No AR(2) serial correlation.* The Arellano-Bond AR(2) test statistic must be reported in all GMM tables. Its absence makes it impossible to assess whether the moment conditions are valid. (Note: the paper reports "AR(2) p-value" in the table notes — but the actual statistics are not visible in the submitted tables. If they are indeed reported and show no second-order correlation, this is not a concern; but the referee cannot confirm this from the submission as received.)

(b) *Instrument proliferation.* With T = 14 years and multiple endogenous variables, the instrument matrix is almost certainly very large. Sargan p-values of 0.45–0.59 across all four specifications are a red flag. The number of instruments and the number of firm groups (N = 2,293) must be reported. The Roodman (2009) "collapse" option and the Difference-in-Hansen test must be applied.

(c) *Mean-stationarity for the level equation.* System GMM requires that initial deviations of endogenous variables from their long-run means are uncorrelated with individual fixed effects. With GVC status exhibiting substantial entry and exit, this assumption is non-trivial and not discussed.

**3. The COVID-19 period (2020–2021) is entirely unaddressed.**

The sample runs to 2022, encompassing COVID-19. In 2020, global merchandise trade collapsed approximately 8% in volume, with supply chain disruptions for GVC-intensive firms. Imports and exports fell sharply in 2020 regardless of prior embeddedness strategy, so the GVC embeddedness measure would decline mechanically for deeply-integrated firms. Simultaneously, employment fell in Indian manufacturing due to lockdowns. This creates a spurious negative correlation between GVC embeddedness and employment in 2020–2021 that has nothing to do with the causal mechanism studied.

The paper contains no discussion of the pandemic, no sensitivity analysis restricting the sample to 2009–2019, no pandemic-year dummies, and no investigation of whether the Table 4 result is driven by 2020–2021 observations. A subsample robustness check excluding 2020–2021 is obligatory.

**4. No distinction between forward and backward GVC linkages.**

The authors cite Banga (2016), who finds at the industry level that backward GVC linkages have different employment effects from forward linkages. The paper's embeddedness measure is the product of import share and export intensity, collapsing both backward and forward elements into a single index without theoretical justification. If the sample is weighted toward one type of linkage (plausible for India, which is predominantly a backward integrator in automotive and electronics GVCs), the aggregate negative intensive margin effect may mask opposing effects. The paper should construct separate forward and backward embeddedness measures, or at minimum regress separately on import share and export intensity as distinct regressors.

**5. No skill decomposition of employment effects.**

Total employment is too aggregate a variable for the GVC-employment question. The literature — Feenstra and Hanson (1996), Mitra and Ranjan (2010), Bertulfo et al. (2019) which the authors cite — consistently shows that GVC integration has heterogeneous effects on skilled versus unskilled workers. A negative effect on total employment could mask a positive effect on skilled employment and a large negative effect on unskilled employment, with completely different welfare implications. CMIE ProwessIQ and ASI may provide some decomposition of wage bills by employee category. If feasible, the paper should undertake it; if not, it should explicitly acknowledge this aggregation as a limitation with implications for policy conclusions.

**6. Theory-to-estimation gap is not bridged.**

Section 3 derives a static labour demand from a Cobb-Douglas production function in which GVC activity enters via the TFP term A. However, the empirical specification in the estimation section includes lagged employment (log L_{i,t-1}) motivated verbally by "labour adjustment costs." This dynamic element is not derived from the theoretical model — adjustment costs are invoked without formal integration. The long-run GVC effect implied by the dynamic model is beta_GVC / (1 − lambda) where lambda is the coefficient on lagged employment; this long-run elasticity is not reported anywhere in the paper. The authors should either integrate adjustment costs into the theoretical model or acknowledge clearly that the empirical model is a reduced form.

**7. The novelty claim requires more careful bounding against Sasidharan et al. (2024).**

The paper claims to be the first study to examine both extensive and intensive margins of GVC integration on employment at the firm level for India, distinguishing itself from Sasidharan et al. (2024). However, the paper does not engage with the methodology of Sasidharan et al. (2024) in sufficient detail to establish where the boundaries lie. Does Sasidharan et al. (2024) examine the intensive margin at all? Does it use plant-level ASI data rather than firm-level CMIE? The claim to be "first" rests on the answer to these questions. The paper should explicitly characterise what Sasidharan et al. (2024) does and does not do.

**8. Policy section is generic and not connected to the quantitative findings.**

The conclusion offers recommendations such as "policymakers should take steps to mitigate negative employment effects of deeper GVC integration." These do not follow from the specific quantitative findings. The extensive margin coefficient in Table 3 (beta ≈ 0.169) implies that GVC participation raises employment by approximately 18 log-percent — a large effect. Does this suggest that India's Production-Linked Incentive (PLI) scheme, export promotion zones, or trade facilitation measures yield substantial employment co-benefits? The paper does not say. The policy section should translate the estimated coefficients into magnitudes relevant to specific Indian policy instruments currently under discussion.

---

## Minor Comments

1. **GMM diagnostic statistics must be in the tables.** All GMM tables must report: AR(1) and AR(2) test statistics and p-values, Hansen J statistic and p-value, and the number of instruments used. These are non-negotiable for any System GMM paper.

2. **Summary statistics should be split by GVC status.** Table 1 reports pooled statistics. Splitting by GVC Dummy = 1 vs 0 with t-tests for differences in means would allow the reader to assess pre-treatment comparability.

3. **The Hummels et al. (2001) VS measure adaptation requires formal documentation.** The firm-level VS measure is not equivalent to the original industry-level measure. The mapping via Banga (2022) should be formally described.

4. **Always-in-GVC firms (n = 193) contribute no within-firm variation to the participation dummy.** Their influence on the intensive margin estimates (Table 4) should be examined with a robustness check excluding them.

5. **Abstract should state quantitative findings.** Standard practice is to state the sign, magnitude, and significance of main findings in the abstract. The abstract currently reports none of these.

6. **Notation is inconsistent.** The production function in Section 3 uses A for TFP and G for GVC; the estimation equation uses G for the GVC dummy and a separate embeddedness variable. These should be harmonised.

7. **Standard references on GVC measurement are not cited.** Koopman, Wang, and Wei (2014) on measuring GVC participation and Timmer et al. (2014) on GVC income are standard references for any paper on this topic. Goldberg and Pavcnik (2007) on trade and labour in developing countries is directly relevant.

8. **COVID years and structural break years should be addressed.** The sample includes GST introduction (2017), demonetization (2016), US-China trade tensions (2018–2019), and COVID (2020–2021). Robustness checks by sub-period are necessary.

9. **CMIE coverage limitations should be stated explicitly.** ProwessIQ covers primarily listed firms. Findings may not generalise to MSMEs that account for the bulk of Indian manufacturing employment. External validity limitations should be acknowledged in the introduction and conclusion.

10. **Reference errors to correct.** "Tagloni" → "Taglioni"; "Bundell" → "Blundell"; "Feenstra and Hansan" → "Feenstra and Hanson"; these appear inconsistently throughout.

---

## Questions for the Authors

1. **Employment imputation validation:** For any subsample of firms where actual employment headcount data are available, can the authors compare imputed and actual employment? If GVC firms pay 20–30% above the 4-digit ASI average, the imputed employment for GVC firms would be understated by 17–23%. Does this bias overturn the sign of Table 3?

2. **GMM diagnostics:** What are the AR(2) test p-value and the Hansen test p-value for Tables 3 and 4? How many instruments are used in each specification relative to N = 2,293?

3. **COVID-19 robustness:** When re-estimated on 2009–2019, what happens to the sign and significance of the GVC coefficients?

4. **Forward vs. backward decomposition:** When import intensity and export intensity are included as separate regressors in place of their product, what signs and magnitudes do the coefficients take?

5. **Long-run elasticities:** What is the long-run employment elasticity with respect to GVC participation and embeddedness, computed as beta/(1−lambda)?

6. **Always-in-GVC firms:** When the 193 always-in-GVC firms are excluded from Table 4, does the negative intensive margin coefficient change in sign or magnitude?

7. **Table 6 sample collapse:** Why does Table 6 contain only 2,857 observations versus 10,906 in Table 4? Is the alternative embeddedness measure available only for a subset of years or firms?

---

## Summary Recommendation

The paper tackles an important and policy-relevant question, and the two-margin framework is conceptually sound. However, the imputed employment variable represents a fundamental validity threat that must be resolved — not robustness-checked around — before the paper can contribute reliable evidence to the GVC-employment debate. Beyond this, the GMM identification requires a credible defence of the moment conditions, the pandemic period must be addressed, and the paper must engage with forward/backward linkage decomposition and skill heterogeneity. I recommend rejection at this stage, with encouragement to the authors to resubmit after a substantial revision addressing these core issues. The paper has the potential to make a meaningful contribution to the GVC-employment literature for emerging economies if these issues are properly addressed.
