# Hi, I'm Badal Gupta

Neuroscience + Computer Science student at **Lake Forest College**.

I build models that read brain data: what a recording says about how we listen, remember and pay attention, and how that can help brain health. Right now I'm working on encoding models of naturalistic language in fMRI.

### Featured project

**[narratives-encoding](https://github.com/badalgupta-ai/narratives-encoding)**: predicting fMRI responses to spoken stories from GPT-2 and wav2vec features (Narratives dataset, 59 scans, 4 stories).

- Predicts held-out brain activity in 299 of 400 cortical parcels (permutation test, FDR q < .05), up to r = 0.48 in language cortex
- Layer sweep shows middle-to-late GPT-2 layers (8 to 9) predict the brain best
- Speech features beat language features in auditory cortex; variance partitioning separates the two
- Noise ceiling, held-out subjects, nested cross-validation, timing checks, 14 tests

<a href="https://github.com/badalgupta-ai/narratives-encoding"><img src="https://raw.githubusercontent.com/badalgupta-ai/narratives-encoding/main/docs/results/brain_r.png" width="420" alt="Held-out prediction accuracy on the cortex"></a>

### More projects

| Project | What it does |
|---|---|
| [**eeg-seizure-detection**](https://github.com/badalgupta-ai/eeg-seizure-detection) | ML on 11,500 EEG segments. Random forest detects seizures with 97.9% accuracy (ROC AUC 0.996), with an honest look at data leakage. |
| [**neurofuse**](https://github.com/badalgupta-ai/neurofuse) | State-space model fusing calcium imaging and electrophysiology into one shared latent brain state. Laplace-EM with a Kalman smoother, tested on a ground-truth simulator. |

### Interests
Computational neuroscience · naturalistic neuroimaging · neural data analysis · machine learning for brain health

### Tools
**Languages:** Python, R, SQL, HTML/JavaScript

**Neuro and ML:** NumPy, SciPy, pandas, scikit-learn, PyTorch, Hugging Face Transformers, nilearn, nibabel, MNE-Python

**Workflow:** Git, Jupyter, pytest, Linux

### Contact
[LinkedIn](https://www.linkedin.com/in/badal-gupta-1a9590216) · [contact.badalg@gmail.com](mailto:contact.badalg@gmail.com)
