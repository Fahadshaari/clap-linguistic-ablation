# Team workflow
Use separate branches for new work; avoid committing generated caches or replacing historical results. Open a pull request with environment versions, seeds, exact split, candidate count, commands and output tables. Store new aggregate results under distinct filenames; retain the original milestone tables. Do not tune on the evaluation split.

Suggested parallel workstreams (not assigned roles): H2 training, perturbation/error analysis, final evaluation/statistics. Coordinate changes to shared query IDs and audio ordering before integration.

Repository owner: invite teammates via Settings > Collaborators > Add people if they need write access. Public visibility allows reading/cloning, not automatic write access. Consider making the repository private for coursework.
