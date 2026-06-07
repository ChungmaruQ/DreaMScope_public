# DreaMScope

![DreaMScope badge](assets/dreamscope_badge.svg)

**Embedding-guided discovery of novel natural product candidates from MS/MS data**

DreaMScope is a web tool for prioritizing novel natural product candidates from untargeted MS/MS spectra. It converts uploaded spectra into DreaMS embeddings, compares them against a reference pool built from GNPS and DN-studied natural product spectra, and ranks features by reference-neighborhood novelty, internal support, and MS/MS quality.

DreaMScope is not a structural-elucidation engine. Its purpose is narrower and practical: it helps researchers decide which LC-MS/MS features are worth follow-up by highlighting spectra that are sparse in known or heavily studied reference space while still having usable MS/MS evidence.

한국어 요약: DreaMScope는 MS/MS spectrum을 이용해 신규 천연물 후보를 우선순위화하는 웹 도구입니다. 구조 신규성을 확정하는 도구가 아니라, GNPS 및 자체 DN-studied reference pool과의 embedding 거리, 주변 밀도, 내부 데이터셋 support, MS/MS 품질을 이용해 후속 분석 가치가 높은 feature를 먼저 보여주는 도구입니다.

## Live Web App

- **DreaMScope web server:** https://dreamscope.datapharmacognosy.com/
- **Feedback and discussion:** please use the Issues tab in this repository.

The public server is intended for small exploratory jobs. For large MGF files, private datasets, or repeated batch processing, local or Docker deployment with a GPU is recommended.

## What DreaMScope Does

```mermaid
flowchart LR
    A[Upload MGF] --> B[DreaMS embedding]
    B --> C[Ion-mode aware reference search]
    C --> D[GNPS + DN-studied reference pool]
    B --> E[Internal query-neighborhood search]
    D --> F[Library novelty score]
    E --> G[Internal support score]
    A --> H[MS2 quality score]
    F --> I[Final priority]
    G --> I
    H --> I
    I --> J[Ranked candidate table]
    J --> K[Mirror plot / reference details]
    J --> L[CSV export / optional MZmine quant annotation]
```

Main functions:

- Upload an MGF file and score MS/MS spectra.
- Filter reference search by ion mode: auto, positive, negative, or all.
- Compare spectra against GNPS and DN-studied natural product reference embeddings.
- Rank features by final priority.
- Inspect uploaded spectra and nearest-reference mirror plots.
- Export scored results as CSV.
- Optionally annotate an MZmine quant table with novelty score columns for downstream molecular-networking workflows.
- Try cached literature-derived examples without rerunning the model.

## Why Reference-Neighborhood Novelty?

In natural product discovery, a useful novelty candidate is often not simply the most intense peak. It is more often a feature that is:

- far from known or heavily studied reference spectra,
- located in a sparse reference neighborhood,
- supported by related spectra within the submitted dataset,
- backed by enough fragment peaks to justify manual inspection,
- absent from obvious known-like spectral neighborhoods.

DreaMScope formalizes this idea as **reference-neighborhood novelty**. This is intentionally weaker than claiming structural novelty. A high score means the feature is worth follow-up, not that the molecule is definitively new.

## Reference Pool

DreaMScope currently uses a combined reference pool:

1. **GNPS library spectra** embedded with DreaMS.
2. **DN-studied natural product reference spectra** generated from an internal DN study set covering DN-001 to DN-233.

The DN-studied pool is included because these source materials are extensively studied medicinal/botanical materials. Across the DN materials, phytochemical literature coverage is high, approximately 200 publications on average and approximately 80 publications at the median per plant. Therefore, spectra close to this DN pool are conservatively treated as occupying well-explored natural product chemical space, even when they do not have formal MS/MS annotations.

The practical effect is important: adding DN-studied references can reduce false novelty calls for metabolites that are not annotated in GNPS but are likely to belong to already well-studied botanical chemistry.

## Scoring Model

DreaMScope reports a `Final priority` score from 0 to 1.

```text
Final priority =
    0.50 * Library novelty
  + 0.30 * Internal support
  + 0.20 * MS2 quality
```

### 1. Library Novelty

Library novelty is computed against the ion-mode-filtered GNPS + DN-studied reference pool.

```text
d1 = 1 - best cosine similarity
Ref nr = number of reference neighbors within distance <= 0.25
       = number of neighbors with cosine >= 0.75

S_distance = sigmoid((d1 - 0.20) / 0.05)
S_density  = 1 - min(Ref nr / 20, 1)

Library novelty = 0.60 * S_distance + 0.40 * S_density
```

Interpretation:

- Higher `d1`: farther from the nearest reference spectrum.
- Lower `Ref nr`: sparser local reference neighborhood.
- Higher library novelty: more reference-neighborhood novel.
- Lower library novelty: closer to known or heavily studied reference space.

### 2. Internal Support

Internal support measures whether the query has related spectra within the uploaded dataset.

```text
Internal nr = number of uploaded query spectra within distance <= 0.25
S_internal  = min(log1p(Internal nr) / log1p(10), 1)
```

A higher value suggests the feature is not an isolated singleton and may belong to a coherent spectral family. This is useful because high library novelty without any internal support may simply reflect noise, poor spectra, or acquisition artifacts.

### 3. MS2 Quality

For MGF-only input, DreaMScope currently uses a lightweight peak-count proxy:

```text
S_ms2_quality = min(fragment peak count / 20, 1)
```

This is intentionally simple. It does not replace signal-to-noise, precursor isolation purity, replicate similarity, or manual spectrum inspection. When richer metadata are available, these additional quality terms should be incorporated.

## Result Interpretation

DreaMScope uses the final priority score to organize candidates into action-oriented groups.

| Group | Current rule | Interpretation |
|---|---:|---|
| High-priority novel-like | `final_priority >= 0.80` | Core candidates for manual inspection and follow-up. |
| Follow-up | `0.55 <= final_priority < 0.80`, not known-like | Moderate-priority candidates; useful when sample novelty is limited. |
| Known-like | `best cosine >= 0.85` or low library novelty | Likely close to known or well-studied reference space. |
| Low-priority / uncertain | low priority or weak MS2 quality | Deprioritize or reacquire better MS/MS. |

Recommended interpretation language:

> This feature is a high-priority novel compound candidate because it is sparse in the GNPS + DN-studied reference embedding neighborhood, has usable MS/MS evidence, and is supported by related spectra in the submitted dataset.

Avoid overinterpreting the score as structural proof. Final structural novelty requires downstream evidence such as GNPS library search, SIRIUS/CSI:FingerID, CANOPUS, MS-FINDER, isotope/adduct checks, targeted MS/MS, purification, and NMR.

## Input Files

### Required: MGF

DreaMScope expects standard MS/MS MGF files. Useful fields include:

```text
BEGIN IONS
TITLE=feature_001
PEPMASS=457.1139
RTINSECONDS=320.5
IONMODE=Positive
100.075 12.3
145.049 33.1
...
END IONS
```

Recommended metadata:

- `PEPMASS`: precursor m/z
- `RTINSECONDS` or `RTINMINUTES`: retention time
- `IONMODE`, `POLARITY`, `CHARGE`, or informative adduct/title text
- centroided fragment peak list

### Optional: MZmine Quant Table

An optional MZmine quant table can be uploaded with the MGF. DreaMScope adds novelty-related columns and returns an annotated CSV. This is useful for downstream molecular networking or feature-table visualization.

Example added columns:

- `novelty_final_priority`
- `novelty_library`
- `novelty_internal`
- `novelty_ms2_quality`
- `novelty_nearest_distance`
- `novelty_best_cosine`
- `novelty_ref_neighbor_count`
- `novelty_internal_neighbor_count`
- `novelty_nearest_reference_id`
- `novelty_nearest_reference_library`
- `novelty_query_ionmode`

## Ion Mode Handling

DreaMScope supports ion-mode-aware reference search.

| Mode | Behavior |
|---|---|
| Auto | Use query ion mode parsed from MGF metadata. |
| Positive | Force search against positive-mode references. |
| Negative | Force search against negative-mode references. |
| All | Search all references regardless of ion mode. |

If query mode cannot be parsed, DreaMScope treats it as unknown. For older MZmine outputs or manually edited MGF files, selecting the mode manually can prevent incorrect reference filtering.

## Web Interface

The web interface is designed for quick candidate review:

- Dashboard summary of scored spectra.
- Priority distribution.
- Sample composition chart: known-like, follow-up, high-priority novel-like, and low-priority/uncertain.
- Sortable result table.
- Uploaded spectrum popup.
- Nearest-reference mirror plot popup.
- Reference structure display when structure metadata are available.
- CSV export with or without an uploaded quant table.

## Cached Example Cases

The public web app includes cached literature-derived examples. These examples are intended for demonstration and interpretation, not as claims that DreaMScope alone rediscovered the reported compounds.

| Example | DOI | Ion mode in cached results | Spectra | High-priority novel-like | Mean priority | Median priority |
|---|---|---:|---:|---:|---:|---:|
| Streptomyces targetis natural-products case | [10.3389/fmicb.2024.1361583](https://doi.org/10.3389/fmicb.2024.1361583) | negative | 23 | 0 | 0.402 | 0.381 |
| Citrus unshiu metabolomics case | [10.3390/plants13233401](https://doi.org/10.3390/plants13233401) | positive | 10 | 0 | 0.431 | 0.390 |
| Paenidepsins case | [10.1021/acs.jnatprod.5c01579](https://doi.org/10.1021/acs.jnatprod.5c01579) | positive | 1667 | 444 | 0.690 | 0.684 |
| Paraisariamides case | [10.1021/acs.jnatprod.5c01111](https://doi.org/10.1021/acs.jnatprod.5c01111) | positive / unknown | 1001 | 183 | 0.696 | 0.679 |
| Rumex sanguineus molecular-networking case | [10.1007/s11306-024-02210-2](https://doi.org/10.1007/s11306-024-02210-2) | positive / unknown | 1118 | 110 | 0.580 | 0.582 |

These examples also test whether cached results can still provide useful review features such as uploaded-spectrum visualization, nearest-reference details, and mirror plots.

## Validation and Benchmarking Status

DreaMScope is being evaluated as a prioritization strategy, not as a standalone structure-identification method. The current validation plan has three complementary components.

### 1. Structure-Aware Leave-Out Validation

Natural product novelty often means that close neighbors are missing or rare in the reference library. To mimic that situation, a structure-aware leave-out validation removes structurally related reference neighborhoods and tests whether query spectra from the held-out neighborhood receive higher library-neighborhood novelty.

Current design:

- Use a MassSpecGym-derived dataset with molecular structure information.
- Compute molecular fingerprints.
- Project fingerprints with UMAP.
- Cluster structural neighborhoods with DBSCAN.
- Hold out one structural neighborhood from the reference set.
- Score held-out spectra against the reduced reference pool.
- Compare library novelty and priority against spectra whose neighborhoods remain represented.

This validation asks whether DreaMScope behaves sensibly when close structural analogs are intentionally absent from the reference pool.

### 2. GNPS-Only vs GNPS + DN-Studied Reference Pool

A key hypothesis behind DreaMScope is that the DN-studied pool expands practical natural-product reference space beyond directly annotated GNPS hits. The comparison of GNPS-only and GNPS + DN-studied scoring is designed to test whether DN references reduce apparent novelty for spectra that are close to well-studied botanical chemical space.

Expected useful outcomes:

- Features close to DN-studied spectra should move from novel-like toward known/studied-like.
- Some high-priority calls under GNPS-only scoring may become lower-priority after DN pool expansion.
- This would support the idea that DN-studied references improve conservative candidate prioritization.

### 3. Public Case Studies

The cached public cases provide real-world interpretation checks across microbial, plant, peptide, and molecular-networking examples. These cases are useful for verifying that the UI, scoring, ion-mode filtering, mirror plots, and candidate-ranking behavior remain interpretable on literature-derived datasets.

### Runtime and Deployment Notes

- GPU execution is recommended for practical use.
- The current public server uses CUDA and is intended for small jobs.
- Public jobs should be limited to approximately 100 spectra to avoid excessive shared GPU load.
- Larger MGF files should be processed locally or with Docker on an internal GPU machine.
- CPU-only operation is possible in principle, but it is not recommended for public hosting or large batches.

## Limitations

DreaMScope has several important limitations:

- It does not prove structural novelty.
- It depends on the coverage and quality of the reference pool.
- Ion mode parsing can be unreliable for older or incomplete MGF exports.
- The current MS2 quality score is a peak-count proxy, not a full spectrum-quality model.
- Chimeric spectra, poor precursor isolation, adduct redundancy, and in-source fragments can affect interpretation.
- A high priority score should trigger follow-up, not publication-level structural claims.

## How to Use the Public Server

1. Open the web app: https://dreamscope.datapharmacognosy.com/
2. Upload an MGF file.
3. Select ion mode. Use `Auto` when the MGF contains reliable polarity metadata; otherwise choose positive or negative manually.
4. Optionally upload an MZmine quant table.
5. Click Analyze.
6. Review the sample composition chart and sortable results table.
7. Click a nearest reference to inspect the mirror plot and reference information.
8. Export the results CSV or annotated quant table.

## Feedback Wanted

This public repository is intended as a documentation and feedback hub. Please open an Issue if you have:

- an MGF file that does not parse correctly,
- ion-mode metadata that DreaMScope misreads,
- a dataset where scoring seems counterintuitive,
- suggestions for score calibration or thresholds,
- requests for additional export formats,
- reference-library contribution ideas,
- UI/UX feedback from actual use.

When reporting a dataset issue, please include:

- instrument/vendor if known,
- MGF export software and version,
- ion mode,
- approximate number of spectra,
- whether a quant table was used,
- a small anonymized example if possible.

## Citation and Attribution

DreaMScope uses DreaMS embeddings and should cite the original DreaMS work when used in research. GNPS and any other reference libraries should also be cited according to their respective terms.

This public repository is a documentation and feedback hub. It does not redistribute DreaMS pretrained checkpoints, GNPS library files, or generated reference embedding shards.

## Short Disclaimer

DreaMScope prioritizes candidates for follow-up. It does not replace expert MS/MS interpretation, orthogonal annotation tools, purification, or NMR-based structural elucidation.
