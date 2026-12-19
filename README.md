<h1 align="center">Estimate Source Activity with an Inverse Operator</h1>

<p align="center">
  Applies a pre-computed inverse operator to evoked MEG/EEG data (or to averaged epochs) with MNE-Python and produces source estimates (STCs), optionally morphed to fsaverage, with QC figures and an HTML report.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.906"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.906-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Applies a pre-computed inverse operator to evoked MEG/EEG data (or to averaged epochs) with MNE-Python and produces source estimates (STCs), optionally morphed to fsaverage, with QC figures and an HTML report.**

Calls `mne.minimum_norm.apply_inverse` once per evoked condition and saves one STC per condition, named after the `comment` of each evoked object. The sensor data come from `epo` (averaged to a single grand-average evoked) if that file is given, otherwise from `evoked` (single or multi-condition). Each evoked gets an EEG average-reference projection (if it has EEG channels), a `(None, 0)` baseline correction and an optional crop to `tmin`-`tmax`. With `morph_to_fsaverage` the STCs are also morphed to the fsaverage ico-5 grid, the same for every subject, so that STCs can be averaged across subjects. The FreeSurfer subject (`freesurfer`) is used for the brain-surface plots and the morph; without it the fsaverage template is used for the plots. Writes the STCs to `out_dir`, figures to `out_figs`, `out_report/report.html` and a `product.json` with status messages, the peak vertex of the grand average and figure thumbnails. Use it as the last step of the source reconstruction pipeline, after the Inverse Operator app.

| | |
|---|---|
| **Inputs** | `neuro/meeg/mne/forward-inverse` · `neuro/meeg/mne/epochs` (optional) · `neuro/meeg/mne/evoked` (optional) · `neuro/freesurfer` (optional) |
| **Outputs** | `neuro/meeg/stc` · `generic/image/png` · `report/html` |
| **Container** | `brainlifemeeg/mne-freesurfer:1.12.1-7.4.1` |
| **Resources** | 1 CPU · 40 GB memory · 4 h walltime |
| **Requires** | `FS_LICENSE` or `FREESURFER_LICENSE` |
| **Run it** | [doi.org/10.25663/brainlife.app.906](https://doi.org/10.25663/brainlife.app.906) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `inverse` | `neuro/meeg/mne/forward-inverse` | yes | Inverse operator from the Inverse Operator app (read with `mne.minimum_norm.read_inverse_operator`). |
| `epo` | `neuro/meeg/mne/epochs` | no | Epoched data, averaged to a single grand-average evoked. Takes priority over `evoked` when its file exists (also accepted under the key `epochs`). One of `epo`/`evoked` is required. |
| `evoked` | `neuro/meeg/mne/evoked` | no | Evoked data, single or multi-condition; one STC per condition. Used when no `epo` file is given. One of `epo`/`evoked` is required. |
| `freesurfer` | `neuro/freesurfer` | no | FreeSurfer subject directory, used for the brain-surface plots and for morphing to fsaverage. The registration on brainlife.io delivers it under the key `output`, which `main.py` also reads. Without it the fsaverage template is used for the plots. |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_dir` | `neuro/meeg/stc` (tag `stc`) | Source estimates: `inv-lh.stc` / `inv-rh.stc` (the names the `neuro/meeg/stc` datatype requires) for a single condition; with several conditions one pair per condition, `inv_<label>-lh.stc` / `-rh.stc`. Plus copies morphed to the fsaverage ico-5 grid (`inv_fsaverage[_<label>]-lh.stc` / `-rh.stc`, 10242 vertices per hemisphere) if `morph_to_fsaverage` is true. |
| `out_figs` | `generic/image/png` | Evoked butterfly plot, source time courses per condition (and grand average), brain-surface filmstrips (`brain_lh.png`, `brain_rh.png` and their `_thumb` versions). |
| `out_report` | `report/html` | HTML QC report (`report.html`) with the figures and an interactive STC viewer per condition. |

<details>
<summary><b>Parameters</b> (8)</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| `method` | enum | `dSPM` | Inverse method: `dSPM`, `sLORETA`, `MNE` or `eLORETA`. Blank = `dSPM`. |
| `snr` | number | `3.0` | Assumed signal-to-noise ratio; sets the regularization `lambda2 = 1/snr^2`. Blank = 3.0. |
| `pick_ori` | string | `None` | Source orientation passed to `apply_inverse`: blank/`None` combines the orientations, `normal` keeps the surface-normal component. |
| `tmin` | number | `None` | If set, crops each evoked to start at `tmin` (s) before applying the inverse. Blank = no crop at the start. |
| `tmax` | number | `None` | If set, crops each evoked to end at `tmax` (s) before applying the inverse. Blank = no crop at the end. |
| `morph_to_fsaverage` | boolean | `false` | If true, also saves each STC morphed to the fsaverage ico-5 grid, fsaverage subjects included. |
| `subject` | string | `None` | FreeSurfer subject name. Blank = detected from the `freesurfer` directory, or `fsaverage` without one. |
| `subjects_dir` | string | `None` | FreeSurfer `SUBJECTS_DIR`. Blank = detected from the `freesurfer` directory, or the fsaverage template location without one. |

</details>

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

1. Open the App page: [doi.org/10.25663/brainlife.app.906](https://doi.org/10.25663/brainlife.app.906).
2. Select the inverse operator (`inverse`) and either epochs (`epo`) or evoked data (`evoked`); if both are selected, `epo` is used. Optionally select a FreeSurfer subject (`freesurfer`) for brain-surface plots and morphing.
3. Set `method`, `snr`, `pick_ori` and `tmin`/`tmax` as needed; the defaults are listed under Configuration Parameters. Set `morph_to_fsaverage` to also save the STCs on the common fsaverage grid. `subject` and `subjects_dir` are read from `config.json` but are not offered by the registered App form.
4. Press **Execute**. The source estimates (`out_dir`, `neuro/meeg/stc`) and the HTML report (`out_report`, `report/html`) are saved to the project.

### Locally

Requires Singularity/Apptainer, which pulls the image `brainlifemeeg/mne-freesurfer:1.12.1-7.4.1` named in `main`, and a FreeSurfer license.

1. Clone the App with its submodules:
   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/source-estimate.git
   cd source-estimate
   ```
2. Create a `config.json` with the inputs and the parameters (blank values mean "not set"):
   ```json
   {
       "inverse": "/path/to/inverse-inv.fif",
       "evoked": "/path/to/sub-01_task-example_ave.fif",
       "epo": "",
       "freesurfer": "/path/to/freesurfer/sub-01",
       "method": "dSPM",
       "snr": 3.0,
       "pick_ori": "",
       "tmin": "",
       "tmax": "",
       "morph_to_fsaverage": false,
       "subject": "",
       "subjects_dir": ""
   }
   ```
3. Point `FS_LICENSE` at your FreeSurfer license file (or put its text in `FREESURFER_LICENSE`) and run it:
   ```bash
   export FS_LICENSE=/path/to/freesurfer_license.txt
   ./main
   ```
   which executes `singularity --silent exec docker://brainlifemeeg/mne-freesurfer:1.12.1-7.4.1 python3 main.py`. Outputs are written to `out_dir/`, `out_figs/` and `out_report/`, plus `product.json`. `main` stops with an error if neither license variable is set. It stages the license as `freesurfer_license.txt` in the working directory (private, git-ignored, removed when the job ends); this repository's own `license.txt` is not touched.

## Configuration Parameters

| key | type | default | description |
|---|---|---|---|
| `method` | enum (`dSPM`, `sLORETA`, `MNE`, `eLORETA`) | `dSPM` | Inverse method passed to `mne.minimum_norm.apply_inverse`. Blank = `dSPM`; any other value is a fatal error. |
| `snr` | number | `3.0` | Assumed signal-to-noise ratio; sets the regularization parameter `lambda2 = 1/snr^2`. Use about 3 for averaged evoked data and 1-2 for single trials or noisy data. Blank (or 0) = 3.0; a non-numeric value is a fatal error. |
| `pick_ori` | string | `None` | Source orientation passed to `apply_inverse`. Blank or `None` = the default of `apply_inverse` (orientations combined, one value per vertex); `normal` = surface-normal component only. Any other value is passed to MNE unchanged, and a value MNE rejects is a fatal error. |
| `tmin` | number | `None` | If set, each evoked is cropped to `[tmin, tmax]` seconds before applying the inverse. Blank = no crop at the start. A non-numeric value is a fatal error. |
| `tmax` | number | `None` | If set, each evoked is cropped to `[tmin, tmax]` seconds before applying the inverse. Blank = no crop at the end. A non-numeric value is a fatal error. |
| `morph_to_fsaverage` | boolean | `false` | If true, morphs each STC to the fsaverage ico-5 grid (`spacing=5`, 10242 vertices per hemisphere) and saves it as `inv_fsaverage[_<label>]`. STCs already on fsaverage are morphed too, so every subject ends on the same vertices. A STC of another subject needs its FreeSurfer subject (`freesurfer`, with `surf/?h.sphere.reg`). A failed morph fails the task. |
| `subject` | string | `None` | FreeSurfer subject name. Blank = the name of the `freesurfer` directory (or of its first sub-directory containing `mri`), or `fsaverage` when there is no FreeSurfer input. |
| `subjects_dir` | string | `None` | FreeSurfer `SUBJECTS_DIR`. Blank = the parent of the `freesurfer` directory (or the `freesurfer` directory itself when the subject is a sub-directory), or the location of the fsaverage template when there is no FreeSurfer input. |

The input keys (`inverse`, `epo`, `evoked`, `freesurfer`) are described under Inputs; `main.py` also reads the fallback keys `epochs` (for `epo`) and `output` (for `freesurfer`).

## Technical Details

The app:

1. Loads the inverse operator (`inverse`). A missing or unreadable file is a fatal error, written to `product.json` and stderr.
2. Loads the sensor data: `epo` if its file exists (averaged with `Epochs.average()` into one evoked, labelled `grand_average`), otherwise `evoked` (all conditions in the file). If the configured `evoked` path does not exist, it also tries `evokeds_ave.fif`, `ave.fif` and `evoked-ave.fif` in the same directory.
3. Adds an EEG average-reference projection (if EEG channels are present), applies baseline correction (always `(None, 0)`) and crops to `tmin`/`tmax` if set.
4. For each condition, runs `apply_inverse(evoked, inverse_operator, lambda2, method, pick_ori)`, saves the STC to `out_dir` and reads it back to check that it loads. Condition labels are the evoked `comment` with characters other than letters, digits, `_` and `-` replaced by `_` (`cond<n>` if empty); the label is added to the file names only when there is more than one condition.
5. If `morph_to_fsaverage` is set, computes the morph once (from the first condition) and reuses it for the other conditions; the morph is skipped when the FreeSurfer subject is `fsaverage`. If `fsaverage` is not in `subjects_dir`, it is fetched with `mne.datasets.fetch_fsaverage`.
6. Generates QC figures: the evoked butterfly plot (grand average across conditions), one source time course figure per condition (left and right hemisphere side by side; plus a grand-average figure when there are several conditions), and, per hemisphere, a brain-surface filmstrip of the grand-average STC at up to 6 time points from 0 ms to the end of the data, with the peak vertex marked. The filmstrips are saved at two resolutions: full size for `out_figs` and the report, and a small `_thumb` version embedded in `product.json` to keep it under the 1 MB limit. A failed figure is a warning, not an error.
7. Saves an HTML report with the butterfly plot, the time courses, an interactive STC viewer per condition and the filmstrips, then writes `product.json`.

Notes:
- Baseline correction is always applied (`(None, 0)`): the data should cover at least 200 ms pre-stimulus.
- Without a `freesurfer` input, the plots use the fsaverage template, which `mne.datasets.fetch_fsaverage` downloads if it is not already available.
- STC files use MNE's naming convention (`-lh.stc` / `-rh.stc` for surface source spaces).

## Pipeline Position

This app is the last step of the source reconstruction pipeline:

```
Coregistration --> BEM --> Forward Model --> Inverse Operator --> [Source Estimate]
                                                  ^
                                          Noise Covariance
```

Based on: https://github.com/guiomar/app-source-estimate

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- Estimate Source Activity with an Inverse Operator. brainlife.io App. [doi:10.25663/brainlife.app.906](https://doi.org/10.25663/brainlife.app.906)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Guiomar Niso (https://github.com/guiomar)
- Antonio Caulín (https://github.com/AntonioCauAt)
- Maximilien Chaumon (https://github.com/dnacombo)
- Anandapadmanabhan Unnikrishnan (https://github.com/obVdo)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
