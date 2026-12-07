# Research design (proposal and milestone summary)

H1: deleting sound-source noun phrases, sound-event verbs and spatial expressions produces different retrieval effects relative to length-matched random deletions.

H2: a trained text-side alignment module changes category-specific sensitivities.

Use Clotho v2.1 official development (3,839 recordings / 19,195 captions) for training, validation (1,045 / 5,225) for model selection and evaluation (1,045 / 5,225) only for final testing. Keep audio IDs separated. Frozen LAION-CLAP checkpoint: 630k-audioset-fusion-best.pt, fusion enabled. Rank recordings by cosine similarity. spaCy and lexical rules produce one deletion per eligible category, with five length-matched random contiguous span controls when available.

Primary effect E(m,c) = R@5(m,category-deleted) - R@5(m,random-deleted). Negative values mean targeted deletion is more harmful. Secondary metrics: R@1 and MRR; report intact-caption retrieval too. H2 interaction I(c) = E(MLP,c) - E(frozen,c), using identical queries, controls and audio candidates. Cluster bootstrap by audio ID and Holm correction. Compare across categories on a common complete-control subset when possible.

Proposed H2: frozen embeddings, residual 512-256-512 ReLU MLP, zero-initialized output layer, L2 normalization of x + f(x), text-to-audio InfoNCE, 64 distinct audio IDs per minibatch, rotate full captions across epochs. AdamW, validation R@5 early stopping. See configuration. This is a plan, not a completed training result.

Interpret deletions as perturbation sensitivity, not definitive evidence of language understanding. Spatial deletion is less damaging than matched random deletion, not better than intact captions.
