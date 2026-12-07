# Progress — 2026-12-07

- [x] Proposal and literature review
- [x] Frozen CLAP full validation baseline
- [x] v4 linguistic extraction and five matched random controls
- [x] Preliminary H1 paired statistical analysis and milestone report
- [ ] Verify/complete residual MLP implementation and training (H2)
- [ ] Compare frozen and trained systems on identical perturbations
- [ ] Qualitative error analysis and random-control sensitivity checks
- [ ] Final held-out evaluation after locking configuration
- [ ] Final report, poster requirements and reproducibility checks

Milestone planned Dec 7 for model comparison, Dec 13 for statistical analysis and held-out evaluation, Dec 17 for reporting. Proposal states Dec 17 11:59 PM final deadline; check course announcements for official deliverable requirements.

## Reconciliation
- Proposal and reports state 2,000 bootstrap resamples; supplied reproducible H1 notebook sets 3,000. Confirm actual run provenance and report the actual value.
- Earlier proposal draft used a linear projection; later proposal and milestone specify residual MLP. Follow the later design.
- Common eligible subset: 604 captions; spatial analysis has 601 complete groups. Use a common complete subset for direct cross-category contrasts and explain exclusions.
- H1 validation results are preliminary. No H2 checkpoint or held-out result is verified.
- Public repo intentionally omits original private documents and raw historical outputs. A separate archive contains source documents.
