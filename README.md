# MedGemma QLoRA Radiology

**Fine-Tuning Vision-Language Model dengan QLoRA untuk Ekstraksi Temuan Radiologi Terstruktur pada Citra Rontgen Dada**

Repository ini berisi implementasi penelitian mengenai *fine-tuning* MedGemma 4B-IT menggunakan metode *Quantized Low-Rank Adaptation* (QLoRA) untuk mengekstraksi temuan radiologi dari citra rontgen dada (*Chest X-Ray*) dalam format JSON terstruktur.

Penelitian menggunakan dataset IU X-Ray/Open-i dan CheXpert Plus yang melalui proses pemrosesan awal dan harmonisasi label ke dalam 14 kategori CheXpert.

## 1. Research Overview

Penelitian ini bertujuan mengembangkan model ekstraksi temuan radiologi terstruktur menggunakan MedGemma 4B-IT dengan metode QLoRA.

Fokus penelitian meliputi:
1. Implementasi fine-tuning MedGemma 4B-IT menggunakan QLoRA.
2. Perbandingan kinerja dan efisiensi model fine-tuning dengan zero-shot.
3. Analisis pengaruh penggabungan dataset IU X-Ray dan CheXpert Plus.
4. Analisis pengaruh konfigurasi hyperparameter QLoRA terhadap kinerja model.

## 2. Model and Methods

| Component | Description |
|---|---|
| Base Model | MedGemma 4B-IT |
| Model Type | Vision-Language Model |
| Fine-Tuning | QLoRA |
| Quantization | 4-bit NF4 |
| LoRA Rank | 16 |
| LoRA Alpha | 32 |
| Dataset | IU X-Ray and CheXpert Plus |
| Input | Chest X-Ray Image |
| Output | Structured JSON |
| Label | 14 CheXpert Labels |

## 3. Datasets

Penelitian menggunakan dua dataset:

**IU X-Ray / Open-i**
- 7.470 citra dan 3.955 laporan radiologi.
- Menggunakan anotasi Medical Subject Headings (MeSH).
- Sekitar 3.800 citra digunakan dalam penelitian.

**CheXpert Plus**
- Lebih dari 223 ribu pasangan citra dan laporan.
- Memiliki 14 label berdasarkan skema CheXpert.
- Sekitar 14.200 citra digunakan dalam penelitian.

Total data yang direncanakan sekitar 18.000 citra.

## 4. Data Preprocessing

Tahapan pemrosesan data meliputi:

1. Seleksi dan validasi data.
2. Pemilihan citra dengan proyeksi frontal AP dan PA.
3. Konversi citra grayscale ke RGB.
4. Penyeragaman ukuran citra menjadi 896 × 896 piksel.
5. Harmonisasi label IU X-Ray dan CheXpert Plus.
6. Pembagian dataset menggunakan rasio 70:15:15 pada tingkat pasien (*patient-level split*).

Label *uncertain* diperlakukan menggunakan kebijakan U-Zero, yaitu diubah menjadi nilai 0.

## 5. Output Format

Model menghasilkan 14 temuan radiologi dalam format JSON dengan nilai biner:

- `0`: Tidak ditemukan temuan.
- `1`: Ditemukan temuan.

Daftar label:
1. Atelectasis
2. Cardiomegaly
3. Consolidation
4. Edema
5. Enlarged Cardiomediastinum
6. Fracture
7. Lung Lesion
8. Lung Opacity
9. No Finding
10. Pleural Effusion
11. Pleural Other
12. Pneumonia
13. Pneumothorax
14. Support Devices

Contoh keluaran:

```json
{
  "Atelectasis": 0,
  "Cardiomegaly": 1,
  "Consolidation": 0,
  "Edema": 0,
  "Enlarged Cardiomediastinum": 0,
  "Fracture": 0,
  "Lung Lesion": 0,
  "Lung Opacity": 1,
  "No Finding": 0,
  "Pleural Effusion": 0,
  "Pleural Other": 0,
  "Pneumonia": 0,
  "Pneumothorax": 0,
  "Support Devices": 0
}
```

## 6. Experimental Scenarios

Penelitian terdiri atas empat skenario eksperimen:

| Scenario | Description |
|---|---|
| E1 – Zero-Shot | Evaluasi MedGemma 4B-IT tanpa fine-tuning. |
| E2 – Main Fine-Tuning | Fine-tuning menggunakan QLoRA pada dataset gabungan. |
| E3 – Dataset Experiments | Perbandingan penggunaan IU X-Ray, CheXpert Plus, dan dataset gabungan. |
| E4 – Hyperparameter Ablation | Pengujian variasi rank, alpha, target module, dan kuantisasi. |

## 7. Evaluation Metrics

Evaluasi dilakukan berdasarkan dua aspek:

**Model Performance**
- Precision
- Recall
- F1-Score
- AUROC

**Computational Efficiency**
- Jumlah parameter yang dilatih.
- Waktu pelatihan.
- Waktu inferensi.

## 8. Repository Structure

```text
medgemma-qlora-radiology/
│
├── dataset/
│   ├── raw/
│   ├── processed/
│   └── splits/
│
├── notebooks/
│   ├── 01_data_preprocessing.ipynb
│   ├── 02_label_harmonization.ipynb
│   ├── 03_zeroshot_baseline.ipynb
│   ├── 04_model_finetuning.ipynb
│   └── 05_model_evaluation.ipynb
│
├── src/
│   ├── harmonization.py
│   ├── json_parser.py
│   └── metrics.py
│
├── configs/
├── results/
├── .gitignore
├── README.md
└── requirements.txt
```

## 9. Environment

Eksperimen menggunakan Python dan Google Colab sebagai lingkungan komputasi.

Library utama:
- PyTorch
- Transformers
- PEFT
- BitsAndBytes
- Accelerate
- Scikit-learn
- Pandas
- NumPy
- Pillow

Install dependencies:

```bash
pip install -r requirements.txt
```

## 10. Research Progress

- [ ] Dataset collection
- [ ] Data preprocessing
- [ ] Label harmonization
- [ ] Zero-shot baseline
- [ ] QLoRA fine-tuning
- [ ] Dataset experiments (E3)
- [ ] Hyperparameter experiments (E4)
- [ ] Model evaluation
- [ ] Results analysis

## 11. References

- Demner-Fushman et al. (2016). *Preparing a Collection of Radiology Examinations for Distribution and Retrieval.*
- Hu et al. (2021). *LoRA: Low-Rank Adaptation of Large Language Models.*
- Dettmers et al. (2023). *QLoRA: Efficient Finetuning of Quantized LLMs.*
- Chambon et al. (2024). *CheXpert Plus: Augmenting a Large Chest X-ray Dataset with Text Radiology Reports, Patient Demographics and Additional Image Formats.*

## Disclaimer

Repository ini dikembangkan untuk keperluan penelitian akademis dan bukan ditujukan untuk menggantikan interpretasi radiolog atau menjadi alat diagnosis medis mandiri.
