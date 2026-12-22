# Hi, I'm Badal

Neuroscience + Computer Science student at **Lake Forest College**.

I build models that read brain data: what a recording says about how we listen, remember and pay attention, and how that can help brain health. Right now I'm working on encoding models of naturalistic language in fMRI.

### Featured project

**[attention-narrative-encoding](https://github.com/badalgupta-ai/attention-narrative-encoding)**: an independent reproduction of Gao, Leong & Rosenberg (2026), testing whether a listener's sustained attention changes how their brain encodes a story, and extending it to three languages (Le Petit Prince fMRI, 112 listeners, GPT-2 features).

- Reproduces the main result in the original 49 English listeners: better sustained attention goes with stronger GPT-2 encoding (ρ = .50), led by the insula and salience network, and head motion doesn't explain it
- New result: the effect does not appear in 63 Chinese and French listeners (ρ = .00), in a test written down before analysing their data
- Finds that the paper's network-level test gives about 31% false positives instead of 5%, and that its shift toward high-level meaning does not hold up
- Head motion measured from the raw scans, random-network and untrained-GPT-2 controls, 192 analysis variants, 30 tests

<a href="https://github.com/badalgupta-ai/attention-narrative-encoding"><img src="https://raw.githubusercontent.com/badalgupta-ai/attention-narrative-encoding/main/figures/fig1_maps.png" width="640" alt="Where GPT-2 predicts the brain, and where attention tracks it"></a>

### More projects

| Project | What it does |
|---|---|
| [**narratives-encoding**](https://github.com/badalgupta-ai/narratives-encoding) | Predicts fMRI responses to spoken stories from GPT-2 and wav2vec features (Narratives, 59 scans). Significant in 299 of 400 cortical parcels, up to r = 0.48, with a layer sweep, noise ceiling and variance partitioning. |
| [**eeg-seizure-detection**](https://github.com/badalgupta-ai/eeg-seizure-detection) | ML on 11,500 EEG segments. Random forest detects seizures with 97.9% accuracy (ROC AUC 0.996), with an honest look at data leakage. |
| [**mice-protein-expression**](https://github.com/badalgupta-ai/mice-protein-expression) | Predicts which of 8 groups a mouse belongs to from brain protein levels. A random split gives 99.5%, but only because readings from the same mouse land in both train and test. On new mice it gets 69% (chance is 12.5%). With Sarah Sitoula. |
| [**bbb-permeability**](https://github.com/badalgupta-ai/bbb-permeability) | Predicts whether a drug reaches the brain, and shows how duplicate molecules and random splits inflate the score. ROC AUC drops from 0.960 to 0.879 on an honest scaffold split. |
| [**neurofuse**](https://github.com/badalgupta-ai/neurofuse) | State-space model fusing calcium imaging and electrophysiology into one shared latent brain state. Laplace-EM with a Kalman smoother, tested on a ground-truth simulator. |

### Interests
Computational neuroscience · naturalistic neuroimaging · neural data analysis · machine learning for brain health

### Tools
**Languages:** Python, R, HTML/JavaScript, SQL (learning)

**Neuro and ML:** NumPy, SciPy, pandas, scikit-learn, PyTorch, Hugging Face Transformers, nilearn, nibabel, MNE-Python

**Workflow:** Git, Jupyter, pytest, Linux

### Contact
[LinkedIn](https://www.linkedin.com/in/badal-gupta-1a9590216) · [contact.badalg@gmail.com](mailto:contact.badalg@gmail.com)
