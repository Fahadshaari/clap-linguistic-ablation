# What Words Matter in Text-to-Audio Retrieval?
A CLAP-Based Ablation Study — Columbia COMS W4705, Fall 2026.

## Start here
This is the team's shared H1 research code and preliminary results. H2 (learned residual projection) is still pending verification. No final held-out results are claimed.

1. Clone this repository using Git (or download the ZIP).
2. Use Python 3.10 or 3.11 in a fresh environment; install the dependencies.
3. Launch JupyterLab and open [notebooks/02_reproducible_h1.ipynb](notebooks/02_reproducible_h1.ipynb). Restart kernel and run all cells in order.
4. The notebook downloads Clotho validation data and the CLAP checkpoint, validates the audio archive, caches embeddings, and exports retrieval and statistical tables under `clotho_data/results/` relative to the notebook's working directory. No personal machine paths or shared cache are required.

```bash
git clone https://github.com/Fahadshaari/clap-linguistic-ablation.git
cd clap-linguistic-ablation
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m spacy download en_core_web_sm
python -m jupyter lab
```

On Windows use `.venv\Scripts\activate` instead of the source command. Internet access and several GB of free disk space are needed. The original reproducible notebook uses CPU explicitly. CLAP dependency versions may need adjustment depending on platform; no new end-to-end run has been performed for this handoff.

## Research and collaboration
- [Research design and methods](docs/research_design.md)
- [Progress and remaining work](docs/progress.md)
- [Course guidance summary](docs/course_requirements.md)
- [Literature](docs/literature.md)
- [Results and provenance](results/README.md)
- [Proposed H2 training configuration](configs/proposed_training.json)
- [Collaboration guide](CONTRIBUTING.md)

Full validation baseline: 1,045 audio candidates, 5,225 captions; R@1 15.98%, R@5 39.83%, R@10 53.09%, MRR 0.2782. These are historical milestone results, not a fresh run.

The repository is public at the time of handoff. Original reports containing student email addresses, course handouts, and historical notebook outputs are kept in the separate private archive. Do not commit credentials, raw audio, model checkpoints, private paths or student identifiers.
