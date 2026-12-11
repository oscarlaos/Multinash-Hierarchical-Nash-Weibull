# JAIR submission-form notes — MultiNash v2

JAIR requires three answers in the online submission form. These are drafts, not part of the manuscript PDF. The final answer to Question 3 must be confirmed by the author.

## 1. Importance to Artificial Intelligence (draft; 119 words)

This work studies a computational problem at the intersection of multi-agent decision-making, multi-objective optimisation, and probabilistic reliability modelling. It proposes a hierarchical representation for composing issue-level bargaining alternatives when system reliability depends on a shared latent shock. The central technical device retains both parties' additive utility contributions and the two shock-conditional log-survival contributions, permitting incremental Pareto pruning before the final system-level mixture is evaluated. The paper provides a formal dominance argument under explicit assumptions and evaluates the implementation with exact finite references, deep grid reconstruction, cluster-bootstrap uncertainty, and a documented search budget. Researchers working on multi-objective planning, combinatorial search, multi-agent bargaining, or reliability-aware decision support may reuse the composition-safe state construction and its validation protocol.

## 2. Closest JAIR papers (draft; verify before submission)

1. Roijers, D. M., Vamplew, P., Whiteson, S., and Dazeley, R. (2013). “A Survey of Multi-Objective Sequential Decision-Making.” JAIR 48, 67–113. This work surveys multi-objective planning and learning; MultiNash instead formulates a finite-horizon contractual bargaining problem and a common-shock survival composition.
2. Biló, V., Flammini, M., Monaco, G., and Moscardelli, L. (2022). “Pricing Problems with Buyer Preselection.” JAIR 74, 1791–1822. This work studies stable market outcomes and buyer selection; MultiNash models bilateral multi-issue agreement selection with issue-level reliability and a three-objective Nash product.
3. Kuş, E., Akgün, Ö., Dang, N., Miguel, I., and Kotthoff, L. (2026). “Frugal Algorithm Selection for Combinatorial Search.” JAIR 86, Article 27. This work considers budget-aware algorithm selection and Pareto-based run selection; MultiNash instead develops a composition-safe frontier representation for a common-shock reliability objective within hierarchical bargaining.

The author should confirm these are the closest works after a final literature search and should add any newer or more directly related JAIR paper discovered during submission preparation.

## 3. Previous publication / concurrent review (AUTHOR MUST CONFIRM)

Replace this placeholder with one of the following only after verifying the publication history:

- `No` — if no part of this paper has previously been published and the manuscript is not under review elsewhere.
- A full disclosure — if any part has appeared in a conference/workshop paper, preprint with prior review status, or is currently under review. Identify the venue, date/status, and explain the additional material in this JAIR version.

Do not submit with this placeholder unresolved.

## Additional JAIR fit and release checks

- JAIR's submission guidelines warn against papers that merely apply known AI techniques to a narrow application without a methodological contribution of broader interest. The strongest methodological point here is the four-coordinate composition-safe state and its dominance argument. The author should make this contribution central and support it with the exact-reference and reconstruction evidence.
- Before submission, deposit the canonical optimiser source, validation suite, permitted unaggregated experiment outputs, environment information, and checksums in a persistent archive; choose explicit code and data licences; and record the CPU model and RAM/cache configuration in a fresh replication.
- Review the Stanford MCC CC BY-NC-SA 4.0 licence and the rights associated with contract-level derivatives before redistributing any generated scenario records.
- Have the complete manuscript, bibliography, equation numbering, and review PDF checked by a human subject-matter editor before submitting.


## 4. JAIR formatting and fit

The manuscript is arranged for JAIR's current `jair` LaTeX class, structured abstract, author-year BibLaTeX bibliography, numbered sectioning, and reproducibility checklist. JAIR's instructions request capitalized section and subsection headings, small caps for system names, and capitalized Figure/Table references. Official instructions: https://www.jair.org/index.php/jair/authorinstrs. Official Overleaf example: https://www.overleaf.com/read/hycbzkdksrzz.

The AI-journal fit is not automatic. The paper should foreground the general computational insight: the four-coordinate composition-safe state permits hierarchical pruning while preserving a two-state common-shock reliability mixture. The application domain is contractual bargaining, but the manuscript should explain why the representation and proof are useful for other multi-objective, reliability-aware combinatorial decision problems. The paper does not claim a new general-purpose Pareto algorithm or empirical breach prediction.