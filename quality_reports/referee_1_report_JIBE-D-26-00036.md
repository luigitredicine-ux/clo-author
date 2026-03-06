# Referee 1 Report — JIBE-D-26-00036
**Date:** 2026-03-06
**Paper:** Impact of Global Value Chains on employment: A firm-level analysis of the Indian manufacturing sector
**Authors:** Anirudh Appala and Badri Narayan Rath (IIT Hyderabad)
**Journal:** Journal of Industrial and Business Economics (JIBE)
**Recommendation:** Major Revisions
**Overall Score:** 62/100

---

## Summary

This paper investigates how GVC integration affects firm-level employment in Indian manufacturing, distinguishing between the extensive margin (whether a firm participates in GVCs at all) and the intensive margin (depth of GVC integration). Using the CMIE ProwessIQ database matched with Annual Survey of Industries data for 2,293 firms over 2009–2022, the authors employ panel System GMM to find that GVC participation has a positive but weakly significant effect on employment (Table 3), while deeper GVC embeddedness among GVC-participating firms reduces employment (Table 4). The question is genuinely important for a large emerging economy, and the extensive-vs-intensive margin distinction is conceptually interesting. However, the paper faces several fundamental problems that must be resolved before it is publishable: the dependent variable is imputed rather than observed, the GVC embeddedness measure mixes stocks and flows in a way that is theoretically problematic, the subsample analysis in Table 4 ignores selection into GVC participation, the GMM instrument count appears excessive relative to the sample, and the mechanism attributed to the negative embeddedness result is asserted without any direct test.

---

## Dimension Scores

| Dimension | Weight | Score | Notes |
|-----------|--------|-------|-------|
| Contribution | 25% | 68 | Important question for an emerging economy; extensive-vs-intensive margin framing is useful but not deeply novel given Banga (2022) and related literature |
| Identification | 30% | 52 | System GMM appropriate in principle, but selection into GVC participation is unaddressed in Table 4; instrument proliferation is a serious concern; no quasi-experimental variation exploited |
| Data & Evidence | 20% | 55 | Employment is imputed, not observed; stock-flow mismatch in embeddedness variable; dramatic and unexplained sample collapse in Table 6; Table 3 result significant at 10% only |
| Writing | 15% | 70 | Paper is reasonably structured; key variable definitions require clarification; mechanisms section is too speculative |
| Journal Fit | 10% | 78 | Topic (GVCs, firm-level, emerging markets) fits JIBE well; empirical rigor currently below journal standard |
| **Weighted** | **100%** | **62** | (68×0.25) + (52×0.30) + (55×0.20) + (70×0.15) + (78×0.10) |

---

## Major Comments

**1. The dependent variable is imputed, not measured, and this conflation of wages and employment is a fundamental validity problem.**

The paper states that firm-level employment (L) is constructed by dividing the firm's wage bill from CMIE ProwessIQ by the industry-average wage from ASI at the 4-digit NIC level. This means the "employment" variable captures the ratio of a firm-level wage bill to an industry-average wage — it does not measure actual headcount. The critical econometric implication is that any result attributed to employment could instead be driven entirely by within-industry wage dispersion: if GVC-integrated firms pay wages above the industry average (which is plausible, given skill upgrading and technology adoption arguments the paper itself makes), the imputed employment will be biased downward relative to true headcount, creating a spurious negative relationship between GVC embeddedness and imputed employment (Table 4 result). Conversely, if GVC firms pay below-average wages, imputed employment is biased upward.

The authors must either (a) obtain actual headcount data from ProwessIQ (which does provide this for a subset of firms), (b) demonstrate with a validation exercise that imputed employment tracks actual headcount closely enough for their purposes, or (c) fundamentally reframe the dependent variable as "wage-bill-adjusted labor input" and acknowledge that their estimates are not directly interpretable as effects on the number of workers. Note also that log real wage appears as a control in the regression while being embedded in the construction of the dependent variable — this creates a mechanical relationship that will distort all coefficient estimates.

**2. The GVC Embeddedness variable has a stock-flow mismatch that is not theoretically justified.**

The embeddedness measure adapts Hummels et al. (2001) vertical specialization (VS) to the firm level following Banga (2022). As constructed, the numerator includes imports of raw materials, stores/spares, and capital goods (a flow for the first two, but capital goods purchases are investment — a stock-augmenting flow), while the denominator for the capital goods term uses gross fixed assets (a stock). Dividing a flow (capital goods imports) by a stock (gross fixed assets) produces a rate with no natural economic interpretation: it is not a utilization rate, not a cost share, and not a VS ratio. A firm that invested heavily in imported capital equipment a decade ago and now imports little will have a very different denominator than an identical firm that invested recently. The paper should either (a) use only current-period import flows in both numerator and denominator, restricting attention to intermediate inputs, (b) compute a separate measure for capital goods vs. intermediate inputs, or (c) follow Hummels et al. (2001) more precisely, restricting to intermediate inputs only.

**3. Table 4 uses a selected subsample of GVC-participating firms without correcting for selection.**

The intensive-margin analysis (Table 4) restricts to firms that are already GVC participants. This subsample is not randomly drawn — firms that choose to participate in GVCs differ systematically from non-participants on dimensions that also predict employment (productivity, technology access, size). The coefficient on GVC Embeddedness in Table 4 is therefore estimating the effect of embeddedness depth conditional on self-selected GVC participation, which is generally not a consistent estimate of any population-level treatment effect. The paper should at minimum: (a) run a Heckman or control function to model selection into GVC participation and include the inverse Mills ratio in the Table 4 specification; (b) consider a two-part or sample selection model; or (c) explicitly characterise the local average treatment effect being estimated and defend why it is the parameter of interest.

**4. Instrument proliferation in System GMM undermines validity of the Sargan test.**

System GMM with many instruments is a well-documented problem (Roodman 2009, "A Note on the Theme of Too Many Instruments"). The Sargan test p-values are 0.50 (Table 3), 0.45 (Table 4), 0.59 (Table 5), and 0.57 (Table 6) — values uniformly above 0.40, consistent with instrument proliferation. When instrument count approaches group count, the Sargan statistic becomes mechanically uninformative. The paper does not report the number of instruments or the number of groups. The authors must: (a) report instrument counts alongside group counts in all tables; (b) apply Roodman's "collapse" option; (c) use the Hansen J-test rather than Sargan; and (d) report the Difference-in-Hansen test for the validity of System GMM level equation instruments specifically.

**5. The key Table 3 result is statistically significant only at the 10% level.**

The paper's core positive claim rests on a coefficient of 0.169 significant at p < 0.10 only (Table 3). The abstract and introduction present this as a firm result. Given the sample size of over 32,000 observations, a 10%-significant coefficient is puzzling — it suggests either a noisy estimate, weak identification, or meaningful endogeneity. The paper should (a) be transparent that the extensive-margin effect is marginally significant; (b) explain why the large sample does not deliver precision; and (c) consider whether the specification is over-controlled (log real wage appears as both a control and a component of the dependent variable).

**6. The dramatic sample collapse in Table 6 (10,906 to 2,857 observations) is unexplained.**

Table 4 and Table 6 both analyze GVC-participating firms. Table 4 uses 10,906 observations, while Table 6 uses only 2,857 — a 74% reduction. The paper provides no explanation. If Table 6 covers a qualitatively different set of firms, the two estimates cannot be interpreted as robustness checks for the same parameter. The authors must document the cause, demonstrate that the Table 6 sample is not systematically different from the Table 4 sample on observables, and acknowledge the implications for comparability.

**7. The negative embeddedness-employment relationship is attributed to automation but not tested.**

Section 7 attributes the negative coefficient in Table 4 to capital-for-labor substitution and skill-biased technological change. This is plausible, but the paper provides no empirical evidence. If automation is driving the effect, it should be concentrated among capital-intensive industries or high-capital-intensity firms. Capital intensity and R&D intensity are already included as controls and could be interacted with GVC Embeddedness to test the mechanism. Asserting the mechanism without testing it reduces the contribution to a descriptive result with a speculative interpretation.

**8. No forward-backward GVC linkage decomposition.**

The GVC literature distinguishes between forward linkages (domestic VA in exports) and backward linkages (imported inputs used in production). The paper's embeddedness measure conflates both. Banga (2016) — which the authors cite — found differential employment effects by linkage type at the industry level. At the firm level, this distinction is even more important: firms primarily engaged in assembly (backward-intensive) face different labor demand pressures than firms exporting high-value-added intermediates (forward-intensive). The paper should attempt to decompose the measure into its backward and forward components.

---

## Minor Comments

1. **Log real wage as regressor is mechanically related to the imputed dependent variable.** Clarify whether "log real wage" is the firm-specific wage or the industry-average ASI wage. If the former, and L = firm wage bill / ASI industry wage, then the firm wage enters both numerator (wage bill) and as a regressor.

2. **No theoretical framework linked to dynamic estimation.** The Cobb-Douglas derivation in Section 3 yields a static model; the lagged employment term in Section 5 is introduced verbally (adjustment costs) without formal derivation. Long-run employment elasticities (beta/(1-lambda)) should be reported.

3. **Unbalanced panel not discussed.** With 2,293 firms and 32,102 observations over 14 years, mean spell is approximately 14 years — close to the maximum. The distribution of spell lengths and potential attrition bias should be documented.

4. **No pre-trend analysis around GVC adoption.** The causal interpretation would be strengthened by showing that GVC-participating and non-participating firms had comparable pre-GVC employment trajectories.

5. **Industry fixed effects classification unspecified.** 2-digit vs 4-digit NIC? Industry-year fixed effects (preferable given India's major trade policy shifts in this period) are not tested.

6. **No sub-period robustness.** The 2009–2022 period includes demonetization (2016), GST (2017), US-China trade tensions (2018–2019), and COVID-19 (2020–2021). Robustness excluding the pandemic years is obligatory.

7. **CMIE coverage bias unaddressed.** ProwessIQ covers larger, primarily listed firms. External validity limitations for the broader manufacturing sector (including MSMEs) should be acknowledged.

8. **Two-step vs one-step GMM not justified.** One-step with robust SEs is often preferred for better finite-sample properties. Both specifications should be reported.

9. **Table notes incomplete.** Instrument counts, group counts, and clarification of whether parentheses report standard errors or t-statistics are missing.

10. **Reference inconsistencies.** "Bundell" should be "Blundell"; "Tagloni" should be "Taglioni"; "Feenstra and Hansan" vs "Feenstra and Hansen" appear inconsistently. These should be corrected throughout.

---

## Questions for the Authors

1. What fraction of CMIE firms have directly reported employment headcount? Can imputed and actual employment be validated for a subsample?
2. How many instruments are used in each GMM specification, and is the count less than the number of groups?
3. Why does Table 6 contain only 2,857 observations versus 10,906 in Table 4?
4. Do results survive when actual headcount (where available) is used as the dependent variable?
5. Are results robust to industry-year fixed effects?
6. Is the negative embeddedness effect concentrated in capital-intensive sectors, as the automation mechanism predicts?
7. Can instrument exogeneity for lagged GVC Embeddedness be defended given high persistence of GVC status?

---

The paper addresses an important question and the India-manufacturing context is well-motivated for JIBE. The authors should treat this report as a roadmap for substantial revision. The most critical issues — employment measurement, stock-flow mismatch, selection into the Table 4 subsample, and instrument proliferation — must each be resolved before the paper can be accepted.
