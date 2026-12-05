# Analysis of Interindividual Variability of Functional Connectivity in Developmental Prosopagnosia During Naturalistic Viewing

Final project for **Intro to Medical Imaging and Imaging Analysis** (BIOENG 2340)

**Author:** Yosias Samuel

## Overview

Developmental prosopagnosia (DP) is a lifelong difficulty recognizing faces that isn't caused by a brain injury. Noad et al. (2024) scanned people with DP and controls while they watched a movie clip, and they found that DP weakened the effect of familiarity on connectivity between visual regions and the rest of the brain. They also noticed that people with DP varied more from one another on the behavioral face-recognition test.

That made me wonder if brain connectivity in DP is also more variable from person to person. To test it, I ran an exploratory analysis on the public dataset from their study, using FSL, MATLAB, ITK-SNAP and ParaView.

## Aims

- **Aim 1.** Quantify and compare interindividual variability in functional connectivity profiles between developmental prosopagnosia and controls.
- **Aim 2.** Develop a three-dimensional visualization workflow for individual functional connectivity profiles and group-level variability.

## Data

- **Source:** OpenNeuro dataset [ds004848](https://openneuro.org/datasets/ds004848) (Noad et al., 2024). Participants watched a 13-minute excerpt from *Game of Thrones* in the scanner (3 T, TR = 2 s, multiband 2, 3 mm voxels, 389 volumes).
- **Who I analyzed:** the 37 participants in the unfamiliar viewing condition, based on `participants.tsv`: **15 DP** (sub-DP14 to sub-DP28) and **22 controls** (sub-control24 to sub-control45). The list is in `subjects.csv`.

## Pipeline

| Stage | What I did | Tool / script |
|---|---|---|
| Download | Got the T1w, movie-task functional run and fieldmaps for the 37 subjects | `01_download.sh` (AWS CLI, no account needed) |
| Preprocessing | Brain extraction (BET), fieldmap prep, and per-subject slice-timing files, then FSL FEAT: MCFLIRT motion correction, slice-timing correction, B0 unwarping, 6 mm FWHM smoothing, 100 s high-pass filter, BBR registration to the T1, and nonlinear registration to MNI152 (2 mm) | `02_feat_batch.sh`, FSL |
| QC | Checked brain extraction, registration and ROI coverage by eye | ITK-SNAP, FEAT reports |
| ROIs | 10 face-selective ROIs (8 mm spheres, centres from Supplementary Table 2 of Noad et al.) and 10 higher-order association ROIs (6 mm spheres, peaks from Supplementary Table 3) | `03_rois_timeseries.sh rois`, FSL |
| Time series | Moved the ROI masks into each subject's functional space and extracted the mean time series | `03_rois_timeseries.sh ts`, FSL |
| FC and dispersion | Regressed out the 6 motion parameters, then correlated every face ROI with every association ROI and Fisher z-transformed the results. That gives a 10 x 10 = 100-value profile per person. Dispersion is each person's Euclidean distance to their group's centroid. | MATLAB `dp_fc_analysis.m` |
| Statistics | One-sided permutation test (10,000 label shuffles, DP > control), a version adjusted for mean framewise displacement, and a motion vs. dispersion correlation | MATLAB `dp_fc_analysis.m` |
| 3D visualization (Aim 2) | ROI spheres, group-mean connections, the DP minus control variability map, and the most typical and most atypical individuals (VTK files exported from MATLAB) | ParaView |

My motion cutoff was a mean framewise displacement over 0.5 mm, or more than 20% of volumes above 0.5 mm. Nobody hit it, so all 37 stayed in.

## Key results

| Measure | Value |
|---|---|
| Participants analyzed | 15 DP, 22 controls |
| Mean distance to group centroid | DP 1.884, controls 1.787 (Fisher z units) |
| Difference (DP minus control) | 0.097 |
| Permutation p (one-sided) | 0.285 |
| Adjusted for mean framewise displacement | difference 0.108, p = 0.239 |
| Distance vs. motion (Spearman) | rho = 0.27, p = 0.108 |

DP was a little higher than controls, which matches my hypothesis, but the difference isn't statistically significant. Because this is exploratory and the groups are small, I can't say variability is the same or different between them.

## Limitations

- Age is mixed up with group in the source study (reported median age is 47 for DP and 19 for controls), so differences in dispersion could come from age and not from DP.
- Each person only has one 13-minute scan, so their connectivity estimates are noisy, and some of the dispersion is probably just measurement noise.
- The ROIs came from control-derived contrasts in the original study, which could favor controls.
- The medial prefrontal, temporal pole and hippocampus ROIs may suffer from signal dropout.
- sub-DP15 has no fieldmap in the dataset, so that subject was preprocessed without B0 unwarping.
- The dataset labels 22 controls as unfamiliar, but the published paper says 23.
- This is an exploratory secondary analysis with one primary test.

## Files not included in this repository

Some folders were too big to upload. GitHub blocks files over 100 MB when pushing with git (and 25 MB in the browser uploader), and the repository ran out of room, so these are missing:

| Folder | What's in it |
|---|---|
| `01.3_Required Dataset in Introduction` | The dataset and data collected for the introduction (raw OpenNeuro data) |
| `02.1.1_IntialPreprocessingfunc2std_niftis` | Functional images registered to MNI space (`*_func2std.nii.gz`), used for QC |
| `02.2.2_FSL Feat Application in Preprocessing` | FSL FEAT preprocessing outputs (`sub-*.feat`) |

All of it can be regenerated with the code here:

1. **Raw data:** run `./01_download.sh meta`, then `TASK=GoT ./01_download.sh all`.
2. **FEAT outputs:** run `./02_feat_batch.sh slice`, `fmap` and `bet`, then `pilot` and `all` with the FEAT templates in this repo.
3. **func2std images:** run `./03_rois_timeseries.sh ts` once FEAT is done.

## How to reproduce

1. Install FSL, the AWS CLI, MATLAB, ITK-SNAP and ParaView. On Windows, use WSL2 with Ubuntu for FSL.
2. Run `./01_download.sh meta`, then `TASK=GoT ./01_download.sh all`.
3. Run `./02_feat_batch.sh slice`, `./02_feat_batch.sh fmap` and `./02_feat_batch.sh bet`.
4. Use the FEAT templates (`template_design.fsf`, plus `template_design_nofmap.fsf` for the one subject without a fieldmap), then run `./02_feat_batch.sh pilot` and `NJOBS=4 ./02_feat_batch.sh all`. The pilot subject took about 35 minutes.
5. Run `./03_rois_timeseries.sh rois`, then `./03_rois_timeseries.sh ts`.
6. Run `dp_fc_analysis.m` in MATLAB from the folder with `subjects.csv`, `rois/` and `ts/`. It saves figures, statistics and VTK files to `results/`.
7. Open the `.vtk` files in ParaView along with the MNI152 2 mm brain template.

## Software

FSL 6.0.3.27, MATLAB R2025a, ITK-SNAP, ParaView, AWS CLI, Ubuntu on WSL2.

## Credit

The data are from OpenNeuro ds004848. Noad, K. N., Watson, D. M., and Andrews, T. J., 2024, "Familiarity Enhances Functional Connectivity Between Visual and Nonvisual Regions of the Brain During Natural Viewing," *Cerebral Cortex*, 34(7), bhae285. DOI: [10.1093/cercor/bhae285](https://doi.org/10.1093/cercor/bhae285)
