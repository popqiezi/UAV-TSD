
---

# 🚁 UAV Inland Waterway Dataset (Partial Release)

## 📌 Overview

This repository provides a **partial release** of the UAV dataset used in the paper:

**LLM-RuleVST: A Rule-Guided Visual-Sequence Transformer Framework for UAV-Based Vessel Trajectory and Risk Prediction in Inland Waterways**

The dataset is collected from **real UAV aerial surveillance of inland waterways** (Yangtze River, Jiangsu section, China) and is used for:

* Vessel detection
* Multi-object tracking
* Trajectory extraction
* Collision risk analysis

⚠️ Due to **data size and ongoing experiments**, only a subset of the full dataset is released at this stage.

---

## 🎯 Dataset Description

The dataset contains UAV-captured aerial images/videos of inland waterway traffic, including:

* Single-vessel navigation scenarios
* Vessel encounter situations (head-on, crossing, overtaking)
* Dense multi-vessel traffic scenes
* Complex environmental conditions (lighting variation, occlusion, water reflections)

These scenarios are designed to reflect **real-world inland waterway monitoring conditions**.

---

## 📦 Why Only Partial Release?

We release only a subset of the full dataset for the following reasons:

### 1. Large Data Volume

The original dataset is **very large in scale**, including high-resolution UAV video frames and multi-session recordings.
Uploading the full dataset is not practical for standard repository storage limits.

### 2. Ongoing Research and Experiments

The dataset is still actively used in ongoing experiments for:

* trajectory prediction refinement
* risk assessment evaluation
* additional model ablation studies

Therefore, the full dataset will continue to evolve.

### 3. Reproducibility Support

The released subset is sufficient to:

* verify the YOLO-based detection module
* reproduce key experimental results
* support baseline evaluation in the paper

---

## 📊 Data Collection Details

* **Platform:** UAV aerial surveillance system
* **Location:** Yangtze River (Jiangsu section), China
* **Resolution:** High-resolution aerial imagery
* **Time Periods:** Multiple field collection sessions (different seasons and lighting conditions)

---

## 📁 Data Content (Released Part)

The released subset includes:

* Representative UAV image frames
* Typical navigation scenarios
* Annotated vessel detection samples (if applicable)
* Selected sequences for testing and validation

⚠️ Full temporal sequences and raw video streams are not included in this release.

---

## 🚀 Intended Usage

This dataset is intended for research purposes only, including:

* UAV-based vessel detection
* Object tracking in waterway environments
* Trajectory modeling research
* Risk prediction and maritime safety studies

---

## 📌 Notes

* This is a **research dataset**, not a commercial dataset
* Data is provided for academic reproducibility only
* Full dataset may be released in a future version after organization and anonymization
* Please cite the associated paper if used

---

## 📖 Citation

If you use this dataset, please cite:

```bibtex id="datasetcite"
@article{LLM-RuleVST,
  title={LLM-RuleVST: A Rule-Guided Visual-Sequence Transformer Framework for UAV-Based Vessel Trajectory and Risk Prediction in Inland Waterways},
  author={Ang Li},
  year={2026}
}
```

---

## 📬 Contact

For questions or collaboration:

📧 [popqiezi@gmail.com](mailto:popqiezi@gmail.com)

---


