# Open-Source Checklist

Before sharing publicly, add or tighten:

- A short project statement: what this predicts, what it does not predict, and how the tracker should be read.
- A license for original code and prose, such as MIT or Apache-2.0.
- Third-party data provenance: upstream URL, license, snapshot date or commit, and any modifications.
- A clean Colab entry point with a badge, run-all instructions, and no hidden local path assumptions.
- A reproducible environment: pinned `requirements.txt` or `environment.yml`.
- Model documentation: features, training window, validation method, metrics, and baseline comparisons.
- Output schema documentation for the prediction CSV and Google Sheet tabs.
- Known limitations: no player availability, no market odds, group stage only, and W-D-L rather than scoreline modeling.
- A lightweight roadmap for V3, especially scoreline/Poisson modeling, rolling tournament updates, and live scoring evaluation.
- A contribution note if you want outside help.
