# BPAC: Bangla Parallel Accent Corpus

<div align="center">

[![python](https://img.shields.io/badge/Python-3.9-blue?logo=python&logoColor=white)](https://www.python.org/)
[![pytorch](https://img.shields.io/badge/PyTorch-2.8.0-ee4c2c?logo=pytorch&logoColor=white)](https://pytorch.org/get-started/locally/)
[![cuda](https://img.shields.io/badge/CUDA-12.8-green?logo=nvidia&logoColor=white)](https://developer.nvidia.com/cuda-toolkit-archive)
[![cudnn](https://img.shields.io/badge/cuDNN-8.9.7-orange?logo=nvidia&logoColor=white)](https://developer.nvidia.com/rdp/cudnn-archive) <br>
[![dataset](https://img.shields.io/badge/🤗%20Dataset-BPAC-yellow)](https://huggingface.co/datasets/ArfatulAsif/BPAC)
[![doi](https://img.shields.io/badge/DOI-10.57967%2Fhf%2F10299-blue)](https://doi.org/10.57967/hf/10299)
[![license](https://img.shields.io/badge/Code-MIT-green.svg?labelColor=gray)](LICENSE)
[![data license](https://img.shields.io/badge/Data-CC%20BY--NC%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc/4.0/)

</div>

Code for building, verifying and analyzing **BPAC**: 51 native speakers from
eight regions of Bangladesh, each reading the same 250-sentence standard Bangla
script.

---

## Corpus

| Property | Value |
|---|---|
| Regions | Sylhet, Faridpur, Dhaka, Chattogram, Khulna, Rajshahi, Mymensingh, Rangpur |
| Speakers | 51 (26 male, 25 female), aged 19–25 |
| Script | 250 sentences, same for all speakers |
| Utterances | 12,750 recorded, 12,747 released (3 empty recordings excluded) |
| Audio | 27.7 h; 23.0–48.3 min per speaker |
| Recording | Male: sound-treated laboratory, 44.1/48 kHz stereo · Female: SUST Kotha Android app, 44.1 kHz mono |
| Working copy | 16 kHz mono, peak-normalized to −1 dBFS |

> Recording setup and gender coincide (laboratory = male, app = female).

**Composition by region** · `Part_A/A1`–`A3`

| Region | Male | Female | Speakers | Utterances | Audio (min) | Mean utterance (s) |
|---|---|---|---|---|---|---|
| Sylhet | 6 | 4 | 10 | 2,500 | 297.2 | 7.13 |
| Faridpur | 4 | 3 | 7 | 1,749 | 231.1 | 7.92 |
| Dhaka | 3 | 3 | 6 | 1,500 | 210.2 | 8.41 |
| Chattogram | 3 | 3 | 6 | 1,500 | 206.7 | 8.27 |
| Khulna | 3 | 3 | 6 | 1,500 | 200.3 | 8.01 |
| Rajshahi | 3 | 3 | 6 | 1,500 | 190.3 | 7.61 |
| Mymensingh | 2 | 3 | 5 | 1,248 | 167.0 | 8.02 |
| Rangpur | 2 | 3 | 5 | 1,250 | 161.6 | 7.76 |
| **Total** | **26** | **25** | **51** | **12,747** | **1,664.5 (27.7 h)** | **7.83** |

**Script properties** · `Part_A/A4`–`A5`

| Property | Value | | Property | Value |
|---|---|---|---|---|
| Sentences | 250 | | Distinct characters | 81 |
| Word tokens | 3,385 | | Grapheme clusters | 10,844 |
| Unique word types | 2,012 | | Unicode code points | 19,113 (non-space) |
| Type–token ratio | 0.594 | | Vowel:consonant ratio | 0.578 |
| Hapax legomena | 1,485 | | Sentence length | 13.5 words (2–122) |

Script selected from text in 12 domains for lexical diversity
(`Dataset collection/Dataset Part.pdf`).

---

## Corpus checks

| Check | Result | Source |
|---|---|---|
| Empty recordings | 3 excluded | `mark_empty_files.py`, `empty_files_report/` |
| Recording–sentence verification | Every transcript compared with all 250 sentences; flagged files reviewed by hand; 29 mislabeled files relabeled | `Part_B/alignment_verification`, `verified_manifest.csv` |
| Pronunciation dictionary | All 2,011 script words covered | `Part_D/D0` |
| Forced alignment (MFA) | 12,635 / 12,747 utterances aligned (99.1%); 2.33% of phones < 10 ms | `Part_D/D1` |
| Region-bias check | Model trained without Sylhet vs. full model: 82.2% of boundaries within 10 ms, 96.5% within 30 ms | `Part_D/D1/heldout_align_and_compare.py` |
| Speaking rate (VAD) | 128.8 words/min, 6.46 syllables/s (12,508 utterances) | `Part_A/A7` |
| F0 | Region means: male 140.8–173.7 Hz, female 210.3–248.0 Hz | `Part_A/A6` |
| SNR (WADA-style, R² = 0.808) | Median 32.81 dB; region medians 30.00–34.44 dB | `Part_A/A8` |
| Denoising check | Noise reduction shifts s/sh spectral center of gravity by 5.4 Hz and shrinks regional differences by 4.3%; corpus left undenoised | `Part_E/E1` |

`verified_manifest.csv` is the corrected audio–sentence mapping used by all
analyses (`corrected` and `original_sentence_id` record the changes).

---

## ASR benchmark

Two standard-Bangla ASR models on the 16 kHz copy, sorted by wav2vec2 CER ·
`Part_B/wav2vec2_stt`, `Part_B/whisper_stt`, `Part_B/create_report.py`

| Region | Utterances | wav2vec2 WER | wav2vec2 CER | Whisper WER | Whisper CER |
|---|---|---|---|---|---|
| Sylhet | 2,500 | 0.2799 | 0.0931 | 0.1933 | 0.0840 |
| Khulna | 1,500 | 0.2622 | 0.0817 | 0.1764 | 0.0699 |
| Dhaka | 1,500 | 0.2566 | 0.0766 | 0.1782 | 0.0695 |
| Chattogram | 1,500 | 0.2545 | 0.0736 | 0.1776 | 0.0696 |
| Rajshahi | 1,500 | 0.2452 | 0.0725 | 0.1722 | 0.0673 |
| Rangpur | 1,250 | 0.2454 | 0.0711 | 0.1718 | 0.0659 |
| Faridpur | 1,749 | 0.2389 | 0.0681 | 0.1661 | 0.0638 |
| Mymensingh | 1,248 | 0.2314 | 0.0675 | 0.1590 | 0.0604 |
| **All regions** | **12,747** | **0.2542** | **0.0770** | **0.1760** | **0.0701** |

Models: wav2vec2-xls-r-300m-bengali-commonvoice (CTC) and
bengaliAI/tugstugi_bengaliai-asr_whisper-medium (encoder–decoder).

---

## Further experiments

| Question | Result | Source |
|---|---|---|
| Region classifiable on unseen speakers (LOSO)? | Pooled 0.2233 (1.69× chance), *p* = 0.386 | `Part_C/C3_LOSO_within_gender/` |
| …laboratory (male) half | 0.3111 (2.19× chance), *p* = 0.0099; carried by 2 of 8 regions | `Part_C/C3_LOSO_within_gender/` |
| …app (female) half | 0.1153 (0.91× chance) | `Part_C/C3_LOSO_within_gender/` |
| Speaker-identity leakage? | ECAPA 1.28× vs. WavLM 1.69× chance | `Part_C/C3_.../ecapa_control.json` |
| Region distances in embedding space | Distance matrix, dendrogram, resampling intervals, Mantel vs. geography | `Part_C/C1`, `Part_C/C4` |
| Does noise explain the ASR ranking? | SNR vs. WER: Spearman ρ = −0.327, *p* = 0.43 | `Part_A/A8` |
| Sibilant shift | 51,059 tokens; named regions deviate opposite to prediction | `Part_D/D4_consonants/` |
| Duration, rhythm, vowels, intonation | Duration models, %V/ΔC/nPVI, Lobanov vowel space, Pillai, F0 contours | `Part_D/D2`, `D3`, `D5` |
| Which dimension organizes regions? | Dropping duration changes the fused matrix most (*r* = 0.511) | `Part_D/D6_phonetic_distance/` |
| Neural vs. phonetic agreement | Mantel *r* = 0.138, *p* = 0.46; neither tracks geography | `Part_D/D7_convergence/` |

Caveats: 100 permutations (*p* floor 0.0099), run on PCA-20 with ≤ 60
utterances per speaker; resampling intervals are stability checks, not CIs;
PCA fitted once before the LOSO loop; no per-phone duration effect survives FDR
correction; the duration ranking is confounded with block size and gender
ratio; VOT is provisional and not used.

---

## Privacy

- Speakers are identified only by `<region>_<gender>_<NN>` codes; utterance IDs
  are built from these codes.
- The locally derived `speaker_name` column is removed from all released files.
- Forced-alignment files (`.lab`, `.TextGrid`) are not tracked; regenerate them
  with `Part_D/D1_alignment/`.
- Local paths in reports are replaced with `<PROJECT_ROOT>`.
- Blank consent templates: `Dataset collection/`.

---

## Repository layout

```
.
├── Part_A/              Corpus description: A1–A8
├── Part_B/              ASR benchmark + recording–sentence verification
├── Part_C/              Normalized corpus (C0) + embedding analyses (C1–C4)
├── Part_D/              Lexicon, forced alignment (D0–D1) + phonetic analyses (D2–D7)
├── Part_E/              Denoising check (E1)
├── common/              Shared manifest / provenance / consistency-check code
├── Dataset collection/  Consent templates + dataset-construction methodology
├── Literature Review/   Source PDFs
├── release/             Figure-collection helper
├── verified_manifest.csv   Corrected utterance manifest
├── audio_quality_report/, empty_files_report/   Audio QA output
├── check_audio_quality.py, mark_empty_files.py   Audio QA utilities
├── Makefile, requirements-lock.txt
└── CITATION.cff, LICENSE
```

Each Part has its own `config.yml`, `requirements.txt`, `analyze.py` scripts,
`reports/` and `README.md`.

---

## Data

🤗 [huggingface.co/datasets/ArfatulAsif/BPAC](https://huggingface.co/datasets/ArfatulAsif/BPAC)
· DOI [10.57967/hf/10299](https://doi.org/10.57967/hf/10299) · CC BY-NC 4.0

```
BPAC/
├── data/              16 kHz mono (peak −1 dBFS)
│   ├── metadata.csv
│   └── <region>/<region>_<gender>_<NNN>_<sentence>.wav
└── data_original/     original recordings
    ├── metadata.csv
    └── <region>/...
```

Hugging Face speaker numbers do not necessarily match the codes in this
repository: join on the dataset's `metadata.csv` for released audio and on
`verified_manifest.csv` for this codebase.

To run on raw recordings, place them as:

```
data/
├── BPAC/<region>/speaker_<gender>_<NN>/sound_001.wav … sound_250.wav
└── best_diverse_sentences.csv      (id,sentence)
```

---

## Running

Python 3.9; exact versions in `requirements-lock.txt`. GPU recommended for
Parts B and C; Part D needs the Montreal Forced Aligner (conda). Each
`analyze.py` reads its Part's `config.yml`.

```bash
git clone https://github.com/ArfatulAsif/BPAC-Exploratory-Data-analysis-of-the-novel-dataset.git
cd BPAC-Exploratory-Data-analysis-of-the-novel-dataset
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
```

**Part A: corpus description**

```bash
cd Part_A && pip install -r requirements.txt
python A1_unique_sentences/analyze.py       # sentence coverage per speaker
python A2_audio_length/analyze.py           # audio duration
python A3_utterance_count/analyze.py        # utterance counts
python A4_character_count/analyze.py        # character profile of the script
python A5_word_count/analyze.py             # word profile of the script
python A6_speaking_rate_pitch/analyze.py    # F0 by region and gender
python A7_vad_speaking_rate/analyze.py      # VAD speaking rate
python A8_audio_quality_snr/analyze.py      # SNR + SNR-vs-WER
cd ..
```

**Part B: ASR benchmark and verification**

```bash
cd Part_B && pip install -r requirements.txt
python wav2vec2_stt/analyze.py
python whisper_stt/analyze.py
python create_report.py
python alignment_verification/analyze.py                            # compare transcripts with all 250 sentences
python alignment_verification/spotcheck.py --reviewer <your-name>   # review flagged utterances
python alignment_verification/resolve.py                            # write ../verified_manifest.csv
cd ..
```

**Part C: normalized corpus and embedding analyses**

```bash
cd Part_C && pip install -r requirements.txt
python C0_Normalize_corpus/analyze.py                             # 16 kHz normalized corpus (run first)
python C1_Region_accent_distance_matrix/analyze.py
python C2_Speaker_vs_accent_embedding_separability/analyze.py
python C3_LOSO_within_gender/analyze.py
python C4_distance_statistics/analyze.py
cd ..
```

**Part D: lexicon, alignment and phonetic analyses**

```bash
cd Part_D && pip install -r requirements.txt
python D0_lexicon/analyze.py
python D1_alignment/prepare_corpus.py
conda run -n aligner mfa train D1_alignment/mfa_corpus \
    D0_lexicon/reports/bpac_lexicon.txt \
    D1_alignment/reports/bpac_mfa_acoustic_model.zip \
    --output_directory D1_alignment/reports/textgrids --clean
python D1_alignment/finalize.py

# region-bias check (train without Sylhet, align Sylhet)
python D1_alignment/prepare_heldout_split.py
conda run -n aligner mfa train D1_alignment/mfa_corpus_no_sylhet \
    D0_lexicon/reports/bpac_lexicon.txt \
    D1_alignment/reports/bpac_mfa_acoustic_model_no_sylhet.zip \
    --output_directory D1_alignment/reports/textgrids_no_sylhet --clean
conda run -n aligner mfa align D1_alignment/mfa_corpus_sylhet_only \
    D0_lexicon/reports/bpac_lexicon.txt \
    D1_alignment/reports/bpac_mfa_acoustic_model_no_sylhet.zip \
    D1_alignment/reports/textgrids_sylhet_heldout --clean
python D1_alignment/heldout_align_and_compare.py

python D2_duration_rhythm/analyze.py
python D3_vowel_space/analyze.py
python D4_consonants/analyze.py            # also provides s/sh tokens for Part E
python D5_intonation/analyze.py
python D6_phonetic_distance/analyze.py
python D7_convergence/analyze.py
cd ..
```

**Part E: denoising check**

```bash
cd Part_E && pip install -r requirements.txt
python E1_denoise_check/analyze.py
cd ..
```

`make all` runs each Part's `run_all.sh` (core steps only); `make clean`
removes generated reports.

---

## Citation

```bibtex
@dataset{bpac2026,
  title     = {BPAC: Bangla Parallel Accent Corpus},
  author    = {Asif, Arfatul Islam and Khan, Unayes Ahmed and
               Joy, Sanjoy Das and Rahman, Mohammad Shahidur},
  year      = {2026},
  publisher = {Hugging Face},
  doi       = {10.57967/hf/10299},
  url       = {https://huggingface.co/datasets/ArfatulAsif/BPAC}
}
```

Code: Zenodo [doi.org/10.5281/zenodo.25104092](https://doi.org/10.5281/zenodo.25104092) · [`CITATION.cff`](CITATION.cff)

## License

Code: MIT ([`LICENSE`](LICENSE)) · Corpus: CC BY-NC 4.0

## Acknowledgements

We thank all participants, and Towhidul Islam Tayef for assistance with
recording at the SUST Audio Laboratory, Department of Computer Science and
Engineering, Shahjalal University of Science and Technology.
