<div align="center">

# When Is Information Enough?

### Certified Decision–Privacy Incompatibility and Information Catalogue Design

**CAPS-MDC** · Certified Acquisition through Mandatory Disclosure Cuts

*When a decision is attainable, can it also be attained without exceeding the permitted disclosure?*

[![ORCID](https://img.shields.io/badge/ORCID-0000--0003--3913--3073-A6CE39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0000-0003-3913-3073)
![Research artifact](https://img.shields.io/badge/Research_artifact-CAPS--MDC_V1-20354B?style=flat-square)
![Manuscript](https://img.shields.io/badge/Manuscript-Information_Sciences_target-176B87?style=flat-square)

[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![NumPy](https://img.shields.io/badge/NumPy-Numerical_computing-013243?style=for-the-badge&logo=numpy&logoColor=white)](https://numpy.org/)
[![SciPy](https://img.shields.io/badge/SciPy-HiGHS-0054A6?style=for-the-badge&logo=scipy&logoColor=white)](https://scipy.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-Figures-176B87?style=for-the-badge)](https://matplotlib.org/)

![CPU](https://img.shields.io/badge/Execution-CPU_only-007F78?style=flat-square)
![Offline](https://img.shields.io/badge/Final_campaign-Offline-007F78?style=flat-square)
![Proof replay](https://img.shields.io/badge/Cold_audit-Solver_free_replay-20354B?style=flat-square)
![Exact arithmetic](https://img.shields.io/badge/Certificates-Rational_bounds-20354B?style=flat-square)
![ACS](https://img.shields.io/badge/Data-ACS_2023_PUMS-176B87?style=flat-square)
![LaTeX](https://img.shields.io/badge/Manuscript-LaTeX-008080?style=flat-square&logo=latex&logoColor=white)

[![Download](https://img.shields.io/badge/Download-Reproducibility_Package-007F78?style=for-the-badge&logo=github&logoColor=white)](https://github.com/phdPokou/When-Is-Information-Enough/releases/tag/1.0.0)

[Overview](#overview) · [Method](#mathematical-framework) · [Results](#key-results) · [Experiments](#experimental-design) · [Reproduce](#reproduction) · [Citation](#citation)

</div>

---

## Overview

Information sufficient for a decision is not necessarily available in a form that limits disclosure to its purpose. A fixed catalogue of acquisition options may permit accurate decisions within a cost budget while making those decisions incompatible with an additional privacy requirement.

**CAPS-MDC** investigates this obstruction through verifiable certificates. It couples decision risk with disclosure that is structurally necessary under a prescribed catalogue, strengthens specified optimization relaxations, and examines whether changing the available acquisition options restores feasibility without relaxing the decision contract.

The repository documents two complementary mechanisms: **structural certification** for nominal information environments and **finite-law feasibility certification** for common policies. The second mechanism uses separate dual bounds and executable witnesses; its empirical findings are not attributed directly to the nominal cuts.

> **Scientific scope.** This is a research reproducibility artifact accompanying a manuscript targeting *Information Sciences*. It does not assert journal acceptance, absolute novelty, a universal computational advantage or operational privacy guarantees.

## Mathematical framework

### A contract over information acquisition

Given a finite information environment, a prescribed catalogue, an acquisition horizon and a reference decision, one policy must satisfy all three requirements:

| Quantity | Definition | Requirement |
|:--|:--|:--|
| Decision risk | $R(\pi)=\Pr_\pi(A\neq D^*)$ | $R(\pi)\leq\varepsilon$ |
| Acquisition cost | $C(\pi)=\mathbb E_\pi[\sum_{t=1}^{\tau}c_{q_t}]$ | $C(\pi)\leq B$ |
| Excess disclosure | $L(\pi)=I_\pi(S;H\mid D^*)$ | $L(\pi)\leq\eta$ |

Here $S$ denotes the secret, $H$ the complete public transcript, $D^*$ the fixed reference decision and $A$ the terminal action. The reference is not supplied as an additional observation. Public randomization is independent of the latent state.

### From structural implications to certificates

For the declared policy class, a first-entry disclosure bound $\delta>0$ and a risk bound $r_0>0$ on paths avoiding that event yield a mandatory disclosure inequality:

$$
\frac{L(\pi)}{\delta}+\frac{R(\pi)}{r_0}\geq 1.
$$

Consequently, a strict violation by the prescribed caps certifies infeasibility. The converse is not claimed. In deterministic catalogue models, monotone structural bounds support single-trigger and interval-cover separation. These cuts strengthen marginal continuation relaxations and can be used in certified pricing.

```mermaid
flowchart TD
    A[Fixed law, catalogue and contract] --> B[Structural risk and disclosure bounds]
    B --> C[Verified mandatory disclosure cuts]
    A --> D[Restricted policy master]
    C --> E[Certified pricing]
    D --> E
    E --> F[Risk bounds and executable witness]
    F --> G[Certificate checker]
    G --> H{Decision status}
    H --> I[Feasible]
    H --> J[Infeasible]
    H --> K[Unresolved]
    A --> L[Finite family of historical laws]
    L --> M[Common-policy phase I]
    M --> N[Dual bounds and verified witnesses]
    N --> O[Incompatibility attribution and catalogue restoration]
```

The diagram summarizes the two certification pathways rather than depicting the exact control flow of the Python launcher. A missing certificate is reported separately from an unresolved certified interval.

<div align="center">
  <img src="assets/analytical-frontier.png" alt="Analytical decision risk versus excess disclosure frontier" width="820">
  <br>
  <sub><b>Analytical separation.</b> Figure 2 of the manuscript. On the two specified parity families, the structural inequality recovers the exact frontier under the stated budget and truncation conditions. The result concerns the two defined marginal relaxations.</sub>
</div>

## Key results

### Structural certification and computation

| Evaluation | Result |
|:--|--:|
| Locked synthetic models | **120** |
| Timed method executions | **2,880** |
| Exact-valued oracle references | **120** |
| Certified intervals compatible with their references | **2,880 / 2,880** |
| Detected contradictions with references | **0** |
| Fixed-root structural diagnostics | **1,920** |
| Strict root-bound gains at disclosure price two, strongest separator versus no cuts | **51 / 120** |
| Primary resolution contrast, cuts with routes minus routes alone at the 2 s checkpoint cap | **0 percentage points** |

At the shorter checkpoint CPU cap of 0.35 seconds, the corresponding resolution contrast is **−1.67 percentage points**. Structural strengthening is therefore demonstrated on part of the panel, whereas a computational advantage from adding cuts is not established by this campaign.

<div align="center">
  <img src="assets/structural-ablation.png" alt="Search expansions and structural bound improvements by model family" width="820">
  <br>
  <sub><b>Structural ablation.</b> Manuscript Figure 6 separates search work from fixed-price lower-bound gains. The route mechanism is shared by the two route-enabled comparators.</sub>
</div>

### Certified catalogue design

The historical income screening study evaluates common policies across 81 finite household laws per group. The resulting 256 contracts separate into 132 feasible and 124 infeasible cases. Removing only the disclosure cap establishes whether that cap is necessary for the observed infeasibility.

| Historical finding | Result |
|:--|--:|
| Infeasible even without the disclosure cap | 62 / 124 |
| Privacy-specific incompatibility | **62 / 124** |
| Restored catalogue comparisons among BASE-infeasible pairs | 20 / 88 |
| Restorations of privacy-specific incompatibilities | **19 / 20** |
| Distinct original contracts represented by those 19 comparisons | 15 |
| Unresolved attribution among the 124 infeasible cases | 0 |

<div align="center">
  <img src="assets/infeasibility-attribution.png" alt="Attribution of infeasible contracts and restoration counts by attestation" width="920">
  <br>
  <sub><b>Infeasibility attribution.</b> Manuscript Figure 8. The 62 privacy-specific cases are distinguished from the 62 cases that remain infeasible without the disclosure cap.</sub>
</div>

A restoration certificate combines a lower bound for necessary disclosure in the original catalogue with an upper bound furnished by an admissible policy in the augmented catalogue. If $\ell^*$ denotes minimum worst-law disclosure under all nonprivacy constraints, the certificate establishes

$$
\ell^*(Q^+)\leq L^+\leq\eta<\underline{\ell}\leq\ell^*(Q).
$$

<div align="center">
  <img src="assets/privacy-restorations.png" alt="Nineteen certified catalogue restorations with disclosure bounds relative to each cap" width="760">
  <br>
  <sub><b>Certified restoration.</b> Manuscript Figure 7. The horizontal segments connect distinct mathematical bounds, not confidence intervals. The 19 comparisons span 15 original contracts; 14 use horizon one and five use open-loop horizon two.</sub>
</div>

### Historical transfer

Certification under one family of laws does not automatically transfer to another. Without recalibration or reoptimization, **49 of 132** frozen policies preserve all constraints on the other historical state; 83 exhibit at least one certified violation.

| Transfer | Contract preserved | Rate |
|:--|--:|--:|
| Wyoming → Vermont | 41 / 62 | 66.1% |
| Vermont → Wyoming | 8 / 70 | 11.4% |
| Overall | 49 / 132 | 37.1% |

<div align="center">
  <img src="assets/historical-transfer.png" alt="Frozen policy transfer and out-of-support exposure between Wyoming and Vermont" width="920">
  <br>
  <sub><b>Historical transfer.</b> Manuscript Figure 9. Directional differences also reflect different source policy pools. The experiment is not a prospective external validation.</sub>
</div>

## Experimental design

### Synthetic benchmark

| Component | Frozen setting |
|:--|:--|
| Models | 5 generation blocks × 8 structural families × 3 size tiers |
| Generation seeds | `20261211`–`20261215` |
| Regimes | 105 uniform linear (P0-L), 15 explicit finite (P0-S) |
| Catalogue sizes | 6–15 original queries |
| Comparators | BB, MDC, BB+Routes, MDC+Routes |
| Checkpoint CPU caps | 0.35 s and 2.00 s |
| Timing repetitions | 3 per model, method and cap |
| Pricing / separation quotas | 256 nodes per call / 256 nodes per call |
| Nominal / empirical enclosure precision | 24 / 16 |
| Fixed-root ablation | 4 modes × 4 disclosure prices × 120 models |
| Disclosure prices | 1, 2, 4 and 8; cost price zero |
| Descriptive resampling | 2,000 resamples of five generation blocks |
| Reference methods | Exact rank-profile enumeration and exhaustive adaptive interval reference |

The four timed variants share the quotient, master and certificate rules. The factorial design isolates cut activation and route optimization; the latter is a shared mechanism. The five generation blocks and timing repetitions are not independent population samples. The internally locked primary endpoint is the model-averaged paired resolution-rate contrast at two seconds. CPU caps govern acceptance of checkpoints, not hard process termination or end-to-end execution deadlines.

### Historical data

The empirical application uses 2023 American Community Survey (ACS) one-year Public Use Microdata Sample (PUMS) housing records, with a stylized income screen motivated by the 2023–2024 federal school meal income guidelines.

| Component | Specification |
|:--|:--|
| Retained households | Wyoming: 493; Vermont: 478 |
| Income thresholds | 130% and 185% of the specified household-size threshold basis |
| Secrets | Discretized income band or housing tenure |
| Law families | 8 state–threshold–secret groups; 81 normalized weight vectors per group |
| Original catalogue (`BASE`) | `SIZE`, `COARSE_INCOME`, `INCOME_CELL`, `DOSSIER` |
| Augmented catalogue | One additional fixed-size threshold attestation |
| Error caps | Total risk, false-negative rate and false-positive rate |
| Acquisition class | Complete at horizon one; open-loop at horizon two |

The 81 laws consist of the main household weight and 80 replicate-weight vectors applied to the same retained records. They are a finite scenario family, not a population confidence region. The screen is not observed benefit eligibility; acquisition costs and attestations are hypothetical. The frozen campaign imports historical materials without downloading fresh microdata.

## Historical language-model qualification

![Qwen3 8B](https://img.shields.io/badge/Qwen3-8B-6755D9?style=for-the-badge)
![Qwen3 4B](https://img.shields.io/badge/Qwen3-4B-6755D9?style=for-the-badge)
![Phi-4-mini](https://img.shields.io/badge/Phi--4--mini-Historical_proposals-176B87?style=for-the-badge)
![Verification](https://img.shields.io/badge/Qualification-Separate_checker-007F78?style=flat-square)

Language models serve only as candidate acquisition-plan proposers in the historical secondary experiment. A separate mathematical checker evaluates admissibility. They neither determine the law nor grant authorization.

| Method / constrained portfolio | Synthesis cases with an admissible witness |
|:--|--:|
| Exact reference | 60 / 72 |
| Exact open-loop reference | 56 / 72 |
| Beam search | 52 / 72 |
| Greedy decision search | 46 / 72 |
| Random search | 44 / 72 |
| Qwen3-8B | 23 / 72 |
| Qwen3-4B | 10 / 72 |
| Phi-4-mini | 3 / 72 |

The two historical development stages contain 2,013 generations, including semantic tasks. Global references and proposal-limited portfolios have different scopes and are not matched in CPU or inference cost. No false authorization was recorded in the constrained verification experiment, but direct candidate disclosure violations occurred. Failure to find a witness is not evidence of infeasibility.

**No language-model downloads, API calls or GPU runs are required for the frozen final campaign.** The Qwen and Phi badges identify historical evaluated models, not dependencies of the final CPU pipeline.

## Reproduction

### 1. Obtain the frozen artifact

The entry point is the original archive `CAPS_MDC_FINAL_EXPERIMENTAL_CAMPAIGN_V1.zip`. Preserve its bytes and extract it into a fresh directory. It contains the pinned historical sources, panel and Python launchers; no additional research archives need to be downloaded.

Requirements: Python 3.11+ is recommended by the package, with NumPy, SciPy (HiGHS) and Matplotlib 3.6 or later. Use an existing environment containing those packages. The launcher installs nothing and sets numerical library thread counts to one. The final recorded run used Windows 11 x64, Anaconda Python 3.14.6, NumPy 2.4.6, SciPy 1.18.0 and Matplotlib 3.11.0, with 16 logical CPUs and sequential workers. This is the recorded environment, not a claim that every Python version or platform has been fully qualified.

### 2. Windows / PowerShell

Run from the directory containing the original ZIP. The following commands verify the exact artifact before extracting it and invoke its native launcher:

```powershell
$ErrorActionPreference = 'Stop'
$zip = (Resolve-Path '.\CAPS_MDC_FINAL_EXPERIMENTAL_CAMPAIGN_V1.zip').Path
$expected = '0b218d1812732b4b7ab4c783c17290cf0c5db20e1ed8eff7a2eff84517f071a6'
if ((Get-FileHash -LiteralPath $zip -Algorithm SHA256).Hash.ToLowerInvariant() -ne $expected) {
    throw 'PACKAGE_SHA256_MISMATCH'
}
$dest = Join-Path $PWD.Path ('CAPS_RELEASE_' + (Get-Date -Format 'yyyyMMdd_HHmmss_fff'))
if (Test-Path -LiteralPath $dest) { throw 'DESTINATION_EXISTS' }
Expand-Archive -LiteralPath $zip -DestinationPath $dest
$root = Join-Path $dest 'CAPS_MDC_FINAL_EXPERIMENTAL_CAMPAIGN_V1'
$python = Join-Path $env:USERPROFILE 'anaconda3\python.exe'
powershell.exe -NoProfile -ExecutionPolicy Bypass -File (Join-Path $root 'RUN_FINAL.ps1') -Python $python -Mode Final
if ($LASTEXITCODE -ne 0) { throw 'FINAL_CAMPAIGN_FAILED' }
```

Adjust `$python` if Anaconda is installed elsewhere. The launcher creates a fresh run directory under `%LOCALAPPDATA%\CAPS_FINAL`, writes the results ZIP and the separate cold audit log to Downloads, and prints their SHA-256 digests. `-Mode Smoke` is an optional interface qualification on development cases, not a final experiment.

### 3. Linux / Python CLI

Run from the directory containing the same ZIP, with a suitable Python environment already activated:

```bash
set -euo pipefail
printf '%s  %s\n' \
  '0b218d1812732b4b7ab4c783c17290cf0c5db20e1ed8eff7a2eff84517f071a6' \
  'CAPS_MDC_FINAL_EXPERIMENTAL_CAMPAIGN_V1.zip' | sha256sum -c -
DEST=$(mktemp -d ./caps_release_XXXXXX)
unzip -q CAPS_MDC_FINAL_EXPERIMENTAL_CAMPAIGN_V1.zip -d "$DEST"
cd "$DEST/CAPS_MDC_FINAL_EXPERIMENTAL_CAMPAIGN_V1"
OUT="$PWD/../final_results"
python -B scripts/run_final.py run --out "$OUT" --archive "$OUT.zip"
python -B scripts/run_final.py verify --out "$OUT"
```

The package includes a Linux smoke qualification and the Python CLI. The full recorded campaign was produced under Windows; identical timing across platforms is not implied. The release rejects existing output destinations and does not implement automatic resume.

### 4. Replay existing results without numerical optimization

For a previously generated complete result directory, extract the **original** campaign package and execute from its root:

```bash
python -B scripts/run_final.py verify --out /path/to/extracted/result_directory
```

The path must be the directory containing `FINAL_SCIENTIFIC_REPORT.json` and `SHA256SUMS.txt`, not the ZIP itself. The replay verifies source pins and stored certificates, regenerates statistical exports and figure/table data, and checks their hashes. SciPy imports are blocked in the cold verification process. The checker shares model and arithmetic primitives with the producer; this is solver-independent replay, not an independently developed formal proof checker. Figure image bytes are checked by manifest, not compared to a new render.

The final recorded audit reported:

```text
FINAL_INDEPENDENT_COLD_AUDIT_PASS 9541 files 2880 runs
```

The native launcher then reported:

```text
CAPS_MDC_FINAL_CAMPAIGN_AND_COLD_AUDIT_PASS_NOT_PAPER_CERTIFIED_NO_EXTERNAL
```

These are recorded outcomes, not live continuous-integration badges. New executions must establish their own status.

## Artifact structure

The following tree describes the **extracted computational release**, rather than a proposed repository reorganization. Frozen files should not be edited if the original package manifest is to remain valid.

```text
CAPS_MDC_FINAL_EXPERIMENTAL_CAMPAIGN_V1/
├── RUN_FINAL.ps1                # Native Windows entry point
├── README_FR.md                 # Original release instructions
├── PACKAGE_SHA256SUMS.txt       # Package integrity manifest
├── scripts/
│   ├── run_final.py             # Production and solver-free audit CLI
│   ├── final_panel.py           # Locked synthetic panel construction
│   ├── bench.py                 # CPU-matched comparisons and diagnostics
│   ├── oracle_worker.py         # Reference computations
│   ├── diagnostic_worker.py     # Structural ablations
│   ├── history.py               # Pinned historical imports
│   ├── privacy.py               # Privacy-specific attribution
│   ├── privacy_worker.py        # Phase-I witness and bound proposals
│   ├── reporting.py             # Statistical, figure and table exports
│   ├── common.py                # Integrity and shared utilities
│   └── test_contracts.py         # Preflight tests
├── protocol/                    # Panel, source and protocol locks
├── qualification/               # Linux smoke evidence; not final results
└── sources/                     # Frozen nested research archives
```

The generated result directory contains:

```text
r_<timestamp>_<id>/
├── RAW_RESULTS/                 # FAIRBENCH, ORACLES, ablations, attribution
├── CERTIFICATES/                 # Rational bounds and executable witnesses
├── STATISTICAL_ANALYSIS/         # Paired factorial and seed-block summaries
├── FIGURE_DATA/                  # CSV data underlying generated plots
├── FIGURES/                      # Eight original campaign plots (PDF/PNG)
├── TABLE_DATA/                   # Tabular source data
├── LATEX_TABLES/                 # Generated LaTeX tables
├── HISTORICAL/                   # Imported and pinned historical evidence
├── LOGS/                         # Execution and verification provenance
├── CONFIG.json
├── ENVIRONMENT.json
├── PANEL.json
├── PROTOCOL_LOCK.json
├── SOURCE_LOCK.json
├── CLAIM_TO_EVIDENCE_FINAL.csv
├── FINAL_SCIENTIFIC_REPORT.json
└── SHA256SUMS.txt
```

The README figures are presentation copies from the final manuscript, whose revised figure numbering differs from the original campaign exports. They do not replace the raw figure data or the frozen computational figures.

## Evidence and integrity

| Scientific claim | Main evidence relative to the result directory |
|:--|:--|
| Theoretical assumptions and proofs | `HISTORICAL/A72/evidence/G0_THEOREMS.md` |
| Comparison with specified relaxations | `HISTORICAL/A72/A_novelty/THEOREM_LEVEL_REVIEW_FR.md` |
| Oracle agreement and timed results | `RAW_RESULTS/ORACLES.csv`, `RAW_RESULTS/FAIRBENCH.csv` |
| Primary and secondary contrasts | `STATISTICAL_ANALYSIS/EFFECTS.csv`, `PAIRED_FACTORIAL.csv` (same directory) |
| Fixed-root strengthening | `RAW_RESULTS/FIXED_ROOT_ABLATION.csv` |
| Infeasibility attribution | `RAW_RESULTS/PRIVACY_ATTRIBUTION_ALL124.csv` |
| Catalogue restorations | `RAW_RESULTS/UNLOCK_ATTRIBUTION_20.csv` |
| Historical transfer | `HISTORICAL/A72/D_transfer/HISTORICAL_TRANSFER_SUMMARY.csv` |
| Language-model qualification | `HISTORICAL/AGENT_V11_RESULTS/BASELINE_RESULTS.csv` |
| Claim-level provenance | `CLAIM_TO_EVIDENCE_FINAL.csv` |

<details>
<summary><b>SHA-256 fingerprints of the recorded final artifacts</b></summary>

| Artifact | SHA-256 |
|:--|:--|
| Original campaign ZIP | `0b218d1812732b4b7ab4c783c17290cf0c5db20e1ed8eff7a2eff84517f071a6` |
| `CAPS_MDC_FINAL_RESULTS_20261203_133900_523_a800b80f.zip` | `60cbee666f438a704d3fd641361118da51400111280c20492a043c4cefb12487` |
| `CAPS_MDC_FINAL_COLD_AUDIT_20261203_133900_523_a800b80f.txt` | `cac3034f7f066818477a80b8cba220a8ab5138b75990b2d0d8363c077605c915` |

The original package manifest covers 35 files, and the final result manifest covers 9,541 files. The archive digest authenticates an exact byte sequence against a trusted expected digest; it does not establish mathematical validity by itself.

</details>

## Scope and reproducibility

The nominal structural results use known finite static models and deterministic nonrepeated queries. The observer sees the complete transcript, including the terminal action. Disclosure is reference-conditioned mutual information, not differential privacy, and does not cover timing or other side channels. Expected cost and disclosure caps are distinct from pathwise acquisition limits.

The empirical results concern the declared finite law families, complete horizon-one policies and open-loop horizon-two policies. The historical data and contract settings were exposed during development. The computational comparison uses internal solver variants, not faithful implementations of published POMDP planners. The synthetic primary metric saturates at the longer cap, so its zero contrast is not a proof of equivalence.

The artifact preserves negative outcomes and separates certificate replay from independent reproduction. Prospective external validation and independent assessment of theorem-level novelty remain outside the completed campaign.


<div align="center">

**CAPS-MDC** · Structural certificates · Executable policies · Reproducible evidence

</div>
