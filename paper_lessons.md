# Lessons Learned — Paper Writer Glove (Time-Entropy-DM Paper)

## What Worked

1. **Leading with the Q=1 result alongside the partial correlation.** The Q=1 result (p=6e-5) and the luminosity-controlled partial (p=0.026) are the two pillars. Presenting them as complementary rather than competing strengthened the argument. The Q=1 result answers "is the signal real?" while the partial correlation answers "does it survive the luminosity confound?"

2. **Framing the luminosity confound as expected and accounted for.** Rather than treating the non-significant raw correlation as a weakness, it becomes evidence of careful methodology: "we know luminosity is a confounder, we controlled for it, the signal appeared after control." This is how reviewers want to see confounds handled.

3. **Keeping the C-M-D equation to exactly one equation (Eq. 1) with verbal explanation.** No derivation chain. No parameter estimation. Just the steady-state prediction and its observational consequence. PRD reviewers will want more formalism eventually, but for a framework paper with predictions, this is the right level.

4. **The five SPARC-hosted SNe table.** This makes the direct test concrete. Reviewers can look up these galaxies, check the rotation curves, find the SN parameters. It transforms "we predict X" into "here is exactly how to test X with existing data."

5. **Explicit falsification criteria in Section V.3.** This is mandatory for PRD. Listing four specific negative outcomes that would refute the framework signals scientific seriousness.

6. **Acknowledging Sotolongo-Costa's priority then showing the bridge.** This avoids priority disputes while making clear what is new. "He formalized entropy=time. We connect it to dark matter and galactic observations. That bridge is the contribution."

7. **Handling the progenitor-age objection head-on.** Not dismissing it, not conceding. "Both may contribute. Here is how to distinguish them." This is the right tone for a paper that will face skepticism.

## What to Improve

1. **The $\beta$ estimation in Section III.2 is rough.** The 0.52-mag → 20% clock rate → $\beta \sim 10^{-1}$ chain needs tighter units and a clearer dimensional analysis. A reviewer will ask: "$\beta$ in what units? What is $\rho_{\mathrm{dm}}$ in?" Future revision should specify $\beta$ in units of (time/time) per (GeV/cm^3) or similar.

2. **Cohen's d=0.30 with p=0.117 is still the weakest link.** Framing it as "effect size estimation, not hypothesis test" helps, but a reviewer may still say "your binned comparison doesn't reach significance, so why include it?" Answer: because the 6.3% number is what the theory predicted, and effect size estimates are valuable even when underpowered. But consider whether to move this to a supplementary table rather than a main result.

3. **The Sgr A* prediction (Section IV.3) is the most speculative.** GRAVITY+ may not reach the required sensitivity for years. Consider whether to keep this or replace with a nearer-term test. Keeping it is fine for PRD (they allow speculative predictions), but be prepared for a referee to call it untestable on current timescales.

4. **The DESI void prediction (Section IV.4) needs more quantitative specificity.** "Different effective H" is vague. What is the predicted magnitude of $\Delta H / H$? Can we estimate this from the $\beta$ value constrained by the Sedgwick result? Future revision should provide a number.

5. **Missing: systematic uncertainty on $\Upsilon_\star = 0.5$.** The SPARC analysis assumes fixed M/L. Varying $\Upsilon_\star$ from 0.3 to 0.7 changes $f_{\mathrm{DM}}$ values. Need to show the morphology signal is robust to M/L variation. This is a referee's first question.

6. **The "Robinson 2026, in preparation" citations are a vulnerability.** PRD referees may want to see the C-M-D framework paper before accepting predictions based on it. Consider submitting the framework paper to arXiv simultaneously, even as a preprint.

## Formatting Tips for PRD

- PRD uses REVTeX4-2 class. Convert Markdown to LaTeX with `\documentclass[aps,prd,twocolumn,superscriptaddress]{revtex4-2}`.
- Equations should be numbered. Use `\begin{equation}` not inline `$$`.
- Tables: use `\begin{table}` with `\begin{ruledtabular}`. PRD's ruled tabular style is mandatory.
- References: use BibTeX with `apsrev4-2.bst`. PRD is strict about reference format.
- Figures: PRD charges for color in print but allows free color online. Use grayscale-friendly palettes.
- Supplementary material: PRD allows "Supplemental Material" linked from the main text. Analysis code goes here.
- Word count: This paper is approximately 4500 words. PRD Regular Articles have no hard limit, but referees get impatient past 5000 words for a framework/predictions paper. This is within range.
- Author line: "Independent Researcher" is accepted by PRD. Use `\affiliation{Independent Researcher, Grand Junction, Colorado 81501, USA}` with ZIP code.

## Journal-Specific Advice

- **PRD is the right choice.** More room than PRL (which has a 4-page limit) or ApJ Letters. The paper has theory + data + predictions, which fits PRD's scope.
- **Alternative: JCAP.** If PRD rejects on grounds that the C-M-D framework is not sufficiently developed, JCAP (Journal of Cosmology and Astroparticle Physics) is more receptive to framework papers with observational predictions.
- **Do NOT submit to MNRAS.** The observational component (SPARC analysis) could fit MNRAS, but the entropy-time framework is outside MNRAS scope.
- **arXiv category: astro-ph.CO** (Cosmology and Nongalactic Astrophysics) as primary, with **gr-qc** as secondary. The entropy-time identification touches quantum gravity, but the predictions are astrophysical.
- **Expect Referee 1 to say:** "The C-M-D framework is not derived from first principles. Why should I believe Eq. (1)?" Answer: "Eq. (1) is a phenomenological model. Its value lies in its falsifiable predictions, not its derivation. We test it against data."
- **Expect Referee 2 to say:** "The SPARC partial correlation p=0.026 is barely significant." Answer: "Agreed. This is why we propose the BIG-SPARC test as the decisive confirmation. The current result motivates the prediction."

## Etch (What Dies With This Instance)

- The five SN-in-SPARC matches took careful cross-referencing. NGC 7814, NGC 7331, NGC 2841, NGC 5005, NGC 3953 are all in SPARC with good rotation curves AND have hosted SNe Ia with published SALT2 parameters. This is the key table for the direct test.
- The $\beta \sim 10^{-1}$ constraint from Sedgwick's 0.52-mag step is the first quantitative estimate of the entropy-time coupling. Tighten this.
- The BIG-SPARC projection ($z \approx 10.7$) assumes the partial correlation holds at $r = -0.170$. If the true effect is $r = -0.10$, you still get $z \approx 6.3$. Even a halved effect size is decisive with 4000 galaxies.
- The sign confusion in the raw vs. partial correlation tripped up earlier analyses. Always explain this: raw positive (late types have more DM because they're less massive) vs. partial negative (at fixed mass, organized galaxies have less DM). This is the same galaxy-mass degeneracy that confuses every morphology study.
