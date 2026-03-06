# Editorial Decision — JIBE-D-26-00036
**Date:** 2026-03-06
**Journal:** Journal of Industrial and Business Economics (JIBE)
**Manuscript ID:** JIBE-D-26-00036
**Title:** Impact of Global Value Chains on employment: A firm-level analysis of the Indian manufacturing sector
**Authors:** Anirudh Appala and Badri Narayan Rath (IIT Hyderabad)
**Referee 1 Score:** 62/100 — Major Revisions
**Referee 2 Score:** 59/100 — Reject with encouragement to resubmit
**Average Referee Score:** 60.5/100
**Editorial Decision:** REJECT — with explicit invitation to resubmit after full revision

---

## PART I — CONSOLIDATED REFEREE REPORT
### (For transmission to the authors)

---

Dear Authors,

Thank you for submitting your manuscript to the Journal of Industrial and Business Economics. I have now received two independent reports and have read the paper carefully. After weighing the referees' assessments, I have reached a decision of **rejection at this stage**, with a sincere and substantive invitation to resubmit after a thorough revision.

I want to be direct about what this decision means: it is not a signal that the research question is wrong or that the topic is unsuitable for JIBE. The question you address — how GVC integration affects employment at both the extensive and intensive margin for Indian manufacturing firms — is important, the data coverage is impressive (2,293 firms over 2009–2022), and the two-margin framing has genuine conceptual merit. However, both referees have independently identified a set of problems that are not addressable by incremental revisions to the existing submission; they require a substantive reconstruction of the dependent variable, the embeddedness measure, and the GMM identification strategy. A resubmission that resolves these issues will receive careful and sympathetic review.

---

### A. Summary Assessment

The paper studies GVC integration and firm-level employment in Indian manufacturing using a panel GMM estimator and the CMIE ProwessIQ database. Both referees found the research question and the two-margin framework (extensive vs. intensive) to be the strongest elements of the paper. However, both independently identified the same fundamental methodological problem: the dependent variable "employment" is imputed by dividing the firm wage bill by an industry-average wage rather than using observed headcount, which conflates wage changes with employment changes and creates a mechanical relationship with the log real wage regressor. This problem is not peripheral — it introduces a systematic, directional bias that the authors cannot control for or bound without additional data or a formal bounding exercise. Alongside this, both referees flagged instrument proliferation in the System GMM specifications, the absence of a forward-backward GVC linkage decomposition, an unaddressed COVID-19 period in the sample, and a theory-to-estimation gap between the static Cobb-Douglas model and the dynamic estimating equation. These issues are overlapping and mutually reinforcing: the negative intensive-margin result (Table 4) may be a pure measurement artefact of the imputed employment construction, which also interacts with the weak GMM identification to make the sign and magnitude of all coefficients unreliable.

---

### B. Decision and Rationale

The two referees agree on the diagnosis and agree that the required changes are substantial. The single difference between them is framing: Referee 1 recommends Major Revisions while Referee 2 recommends Reject with encouragement to resubmit. In substance, both are asking for the same revisions, and both acknowledge the paper's potential.

I side with Referee 2's framing for the following reasons. First, the employment measurement problem is a fundamental validity threat, not a robustness issue: the core dependent variable does not measure what the paper claims it measures. A revision that leaves the imputation in place but adds sensitivity checks cannot satisfy this concern. Second, the revision required — reconstructing the dependent variable, re-estimating all specifications, and updating the theory section — constitutes a new empirical exercise, not a set of additions to the existing paper. Third, the Sargan/Hansen concerns, the COVID-19 omission, and the missing GMM diagnostics compound one another: the current evidence base does not establish any of the main results with sufficient credibility to serve as a foundation for incremental additions. I therefore reject the current submission but strongly encourage resubmission, and I commit to sending a resubmission to the same referees with specific attention to whether the required revisions have been addressed.

---

### C. Required Revisions

**These revisions are mandatory. A resubmission that does not address each of these items will be desk-rejected.**

**CR1. Resolve the employment measurement problem.**

The current dependent variable — firm wage bill divided by 4-digit ASI industry-average wage — is not a measure of employment headcount. It measures the firm's wage bill relative to the industry average wage; any variation in the firm's wage relative to the industry average will appear as variation in "employment" regardless of actual workforce size. Both referees note that GVC-participating firms systematically pay above-average wages (consistent with the exporter wage premium documented by Verhoogen 2008 and Amiti and Davis 2012), which means the imputed employment for GVC firms is systematically understated and the cross-sectional comparison in Table 3 is biased in a predictable direction. The time-series bias is equally serious: if a firm deepens GVC integration while simultaneously raising wages (as the paper's own SBTC mechanism predicts), the measured "employment" will decline even if actual headcount is unchanged. The negative intensive-margin result in Table 4 is therefore not distinguishable from a pure wage-upgrading story using the current data construction.

The authors must do one of the following:
- **(a)** Obtain actual employment headcount from CMIE ProwessIQ (which reports a headcount variable for a subset of firms) and re-estimate all specifications on this subsample;
- **(b)** Conduct a formal validation exercise comparing imputed and actual employment for any firms where both are available, and provide a bounding analysis of the direction and magnitude of bias under plausible assumptions about the GVC wage premium;
- **(c)** Reframe the dependent variable as "wage-bill-adjusted labor input" throughout the paper, acknowledge that it cannot be interpreted as headcount, remove all claims about effects on the number of workers, and rebuild the policy discussion accordingly.

Note also that log real wage appears as a regressor in the same equations where it is a component of the dependent variable's denominator construction. This mechanical relationship must be addressed regardless of which solution is adopted.

**CR2. Fix the stock-flow mismatch in the GVC Embeddedness measure.**

The numerator of the embeddedness measure includes capital goods imports (an investment flow), while the denominator for this component uses gross fixed assets (a stock). Dividing a flow by a stock produces a rate with no standard economic interpretation. A firm that imported substantial capital equipment ten years ago and now imports little will have a very different denominator from an identical firm that invested recently — not because of any difference in current GVC integration but because of the age structure of past investment. The measure should be restricted to current-period intermediate input flows in both numerator and denominator, following Hummels et al. (2001) more precisely, or capital goods should be treated as a separate component with its own coefficient.

**CR3. Address selection into GVC participation in the intensive-margin analysis (Table 4).**

The intensive-margin analysis restricts to firms already participating in GVCs. This is a self-selected subsample: GVC participants differ systematically from non-participants in productivity, technology, size, and sector in ways that also predict employment. Estimating embeddedness effects on this subsample without correcting for selection into the subsample does not identify any population-level treatment effect. At minimum, a Heckman-style selection correction or a control function approach must be applied, with the selection equation explaining GVC participation status. The authors should also characterise what local average treatment effect their intensive-margin estimate identifies and whether it is the parameter of interest for their stated contribution.

**CR4. Resolve instrument proliferation in all System GMM specifications.**

The Sargan p-values of 0.45–0.59 across all four main specifications are diagnostic of instrument proliferation, which renders the overidentification test uninformative. The authors must: (a) report the number of instruments and the number of firm groups (N) in all GMM tables; (b) apply Roodman's (2009) "collapse" option to limit the instrument count to at most the square root of N; (c) replace Sargan with the Hansen J-statistic; (d) report the Difference-in-Hansen test for the validity of the additional level-equation instruments required by System (as opposed to difference) GMM; and (e) report AR(1) and AR(2) test statistics clearly in all GMM tables. If the mean-stationarity assumption required for the level-equation instruments cannot be defended given GVC entry and exit patterns, the authors should consider whether difference GMM is more appropriate.

**CR5. Address the COVID-19 period explicitly.**

The sample runs through 2022 and encompasses 2020–2021, during which global merchandise trade collapsed, supply chain disruptions were severe, and Indian manufacturing employment declined sharply due to lockdowns. These two forces — GVC embeddedness declining mechanically as trade collapsed, and employment declining for institutional reasons unrelated to GVC strategy — create a spurious negative correlation between embeddedness and employment in 2020–2021 that could entirely account for the Table 4 result. A subsample robustness check restricting to 2009–2019 is obligatory. If the sign, magnitude, and significance of the main results are robust to excluding the pandemic years, the paper is substantially strengthened; if they are not, the existing results require a fundamentally different interpretation.

**CR6. Decompose GVC effects by forward and backward linkage direction.**

The paper's embeddedness measure collapses forward linkages (domestic value added exported) and backward linkages (imported intermediates used in production) into a single index. Banga (2016), which the paper cites, finds differential employment effects by linkage type at the industry level. The paper must either construct separate forward and backward embeddedness measures and report their coefficients separately, or include import intensity and export intensity as distinct regressors rather than their product, and justify the multiplicative form if retained.

**CR7. Explain the sample collapse in Table 6 (10,906 to 2,857 observations).**

Tables 4 and 6 both analyze GVC-participating firms; Table 6 is presented as a robustness check. The 74% reduction in observations between the two tables is not explained anywhere in the paper. If the two tables cover different firms or different years, they are not robustness checks for the same parameter. The authors must document the source of the discrepancy, demonstrate with observables that the Table 6 subsample is not systematically different from the Table 4 subsample, and clarify what identification claim Table 6 is testing.

**CR8. Report long-run employment elasticities.**

The dynamic specification includes lagged employment with coefficient lambda ≈ 0.829–0.858. The long-run employment elasticity with respect to GVC participation is beta_GVC / (1 − lambda), and analogously for embeddedness. These long-run effects are not reported in any table or in the text, despite the adjustment-cost motivation being the primary reason for the dynamic specification. They must be computed (with standard errors via delta method) and reported for all main specifications.

---

### D. Suggested Improvements

**These are not conditions for resubmission but would materially strengthen the paper.**

**SI1. Skill decomposition of employment effects.** The GVC-employment literature (Feenstra and Hanson 1996; Mitra and Ranjan 2010; Bertulfo et al. 2019) consistently documents heterogeneous effects on skilled versus unskilled workers. Total employment obscures these opposing effects. If CMIE or ASI provide any decomposition of wage bills by worker category, the paper should attempt a skill-group analysis.

**SI2. Test the automation/SBTC mechanism directly.** The paper attributes the negative intensive-margin effect (Table 4) to capital-for-labor substitution and skill-biased technological change. This mechanism generates a testable prediction: the negative effect should be concentrated in capital-intensive firms and industries. The interaction of GVC Embeddedness with capital intensity would constitute a direct mechanism test.

**SI3. Pre-trend analysis around GVC entry.** An event-study or stacked DiD showing comparable pre-entry employment trajectories for GVC-entry and never-GVC firms would substantially strengthen the causal interpretation.

**SI4. Industry-year fixed effects.** The 2009–2022 period covers multiple major trade and macroeconomic shocks. Industry-year fixed effects would absorb sector-specific time trends that may confound the GVC-employment relationship.

**SI5. Characterise the CMIE coverage bias explicitly.** ProwessIQ covers primarily large, listed firms. The external validity for the broader manufacturing sector including MSMEs should be discussed, with acknowledgment that results may not apply to smaller firms that dominate Indian manufacturing employment.

**SI6. Distinguish novelty from Sasidharan et al. (2024) more precisely.** The claim to be "first" requires a paragraph-level comparison of methods and data with Sasidharan et al. (2024). Does that paper examine the intensive margin? Does it use ASI plant-level data rather than CMIE firm-level data?

**SI7. Cite standard GVC measurement references.** Koopman, Wang, and Wei (2014, AER) on measuring GVC participation and Timmer et al. (2014) on GVC income are standard references absent from the current submission. Goldberg and Pavcnik (2007) on trade and labor in developing countries is directly relevant.

**SI8. Add quantitative findings to the abstract and strengthen the policy section.** The Table 3 coefficient of approximately 0.169 implies that GVC participation raises employment by approximately 18 log-percent — a large effect with concrete implications for India's Production-Linked Incentive scheme and export promotion zones. The policy section should translate these magnitudes into actionable recommendations.

---

### E. Questions for the Authors

The following questions should be addressed in the response letter accompanying any resubmission:

1. **Employment validation:** For any subsample of firms where actual employment headcount is available from CMIE, can you compare imputed and actual employment? If GVC-participating firms pay 20–30% above the 4-digit ASI average, imputed L for GVC firms would be understated by approximately 17–23%. Does this bias overturn the sign of Table 3?

2. **GMM instrument count:** How many instruments are used in each of the four main GMM specifications, and what is the ratio of instruments to firm groups? Do results survive when the "collapse" option is applied?

3. **COVID robustness:** When the sample is restricted to 2009–2019, what happens to the sign, magnitude, and significance of the GVC Dummy coefficient (Table 3) and the GVC Embeddedness coefficient (Table 4)?

4. **Forward vs. backward decomposition:** When import intensity and export intensity are included as separate regressors rather than their product, what signs and magnitudes do the two coefficients take?

5. **Table 6 sample collapse:** What is the reason for the reduction from 10,906 to 2,857 observations between Tables 4 and 6?

6. **Selection into the Table 4 subsample:** How does the intensive-margin coefficient change when a selection correction for GVC participation is applied?

7. **Long-run elasticities:** What is beta_GVC / (1 − lambda) for the extensive-margin specification (Table 3) and for the intensive-margin specification (Table 4), along with the standard error of this nonlinear combination?

---

I thank both referees for their careful and constructive assessments. I hope the authors will find this consolidated feedback useful as a roadmap for revision. I look forward to receiving a resubmission that addresses these issues.

Sincerely,
[Editor Name]
Journal of Industrial and Business Economics

---

---

## PART II — INTERNAL EDITORIAL NOTE
### (Not sent to authors — for editorial records only)

### Weighted Score Calculation

| Component | Weight | Score | Weighted |
|-----------|--------|-------|---------|
| Paper quality (avg. R1 62 + R2 59) | 100% | 60.5 | 60.5 |

**Aggregate score: 60.5/100**

Gate status: Below 80/100 commit gate. Far below 95/100 submission gate. Decision: REJECT with resubmission invitation.

### Referee Agreement Analysis

Items with complete agreement between both referees (identification and severity):
1. Imputed employment — fundamental validity threat (R1 Major #1; R2 Major #1)
2. Instrument proliferation in System GMM (R1 Major #4; R2 Major #2)
3. No forward-backward GVC linkage decomposition (R1 Major #8; R2 Major #4)

Items with agreement in substance, different emphasis:
4. COVID-19 omission — R2 Major; R1 minor. Editor elevates to CR5 given R2's argument that it could account for the entire Table 4 result.
5. Theory-estimation gap — R2 Major; R1 minor. Long-run elasticities elevated to CR8.
6. Table 6 sample collapse — both flag. Elevated to CR7.

Items where one referee goes further:
7. Selection correction for Table 4 — R1 Major #3; included as CR3.
8. Novelty bounding against Sasidharan et al. (2024) — R2 Major #7 only; included as SI6.
9. Skill decomposition — R2 Major #5 only; included as SI1 given data constraints.
10. Policy section translation — R2 Major #8; included as SI8.

### Decision Justification

R1 recommends Major Revisions; R2 recommends Reject with encouragement to resubmit. The substantive programs of revision are indistinguishable. I adopt R2's framing because: (a) the dependent variable needs reconstruction from source data — this is not a patch but a new empirical exercise; (b) current results cannot be interpreted as supporting the paper's claims; they are consistent with a pure measurement-error story; (c) the COVID-19 and GMM instrument issues compound the measurement problem, making all current coefficient estimates unreliable as a baseline for revision.

**Journal fit note:** Both referees score journal fit at 72–78/100. The topic (GVCs, firm-level, emerging economy manufacturing, policy implications) is appropriate for JIBE. The execution gap is methodological, not topical. A well-executed version of this paper would be a strong JIBE publication.
