# PIJ: Profiling, Investigation, and Judgment

**Before the Arrest: Benchmarking LLMs on Criminal Profiling from Incomplete Evidence**

EMNLP 2026 · NLP2CT Lab, University of Macau

This repository hosts the **PIJ** benchmark (code, prompts, and dataset access). PIJ evaluates large language models on pre-arrest criminal profiling from incomplete evidence, together with crime-process reconstruction and sentence prediction, using 2,500 real homicide cases from five countries.

> **Content warning.** Case materials describe violent crime.

---

## Current status

The **dataset is undergoing a final privacy and licensing review and is not released yet**. We will update this repository as soon as the release is ready.

| Resource | Status |
| --- | --- |
| Evaluation code and prompts | To be uploaded with the dataset |
| PIJ dataset (2,500 homicide cases, masked) | Pending review |
| Data-use agreement (DUA) | Will be required at release |
| Annotation guidelines | To be uploaded with the dataset |

If you need access before the public release for a legitimate research purpose, please email the authors (see [Contact](#contact)). We will consider requests on a case-by-case basis and cannot share raw or unmasked case texts.

---

## Intended use

PIJ is a **diagnostic and bias-auditing** benchmark. It is **not** a tool for identifying suspects, ranking investigative leads, allocating police resources, or making charging or sentencing decisions.

**Prohibited:** operational investigation, commercial use of the dataset, and law-enforcement deployment.

---

## License

| Material | License |
| --- | --- |
| **Code and prompts** in this repository | [MIT](LICENSE) |
| **Dataset** (upon release) | [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) **plus** a signed data-use agreement. The DUA will additionally prohibit commercial use and law-enforcement use. |

The dataset is **not** covered by the MIT license. Access after release will require agreeing to CC BY-NC 4.0 and the DUA.

---

## Contact

- **Yutong Yao** (first author): [nlp2ct.yutong@gmail.com](mailto:nlp2ct.yutong@gmail.com)
- **Derek F. Wong** (corresponding author): [derekfw@um.edu.mo](mailto:derekfw@um.edu.mo)

Please include “PIJ dataset request” in the subject line and a short description of the intended research use.

---

## Citation

If you use PIJ, please cite:

```bibtex
@inproceedings{yao-etal-2026-pij,
  title     = {Before the Arrest: Benchmarking {LLMs} on Criminal Profiling from Incomplete Evidence},
  author    = {Yao, Yutong and Cao, Yanjie and Chen, Guanhua and Yang, Xu and Wu, Junchao and Wu, Zeyu and Chao, Lidia S. and Wong, Derek F.},
  booktitle = {Proceedings of the 2026 Conference on Empirical Methods in Natural Language Processing},
  year      = {2026}
}
```

The Anthology URL and page numbers will be added after publication.

---

## Updates

- **2026-08** Repository created. Dataset and code will follow after review.
