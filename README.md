# xnat-bidscoin

Reusable [BIDScoin](https://bidscoin.readthedocs.io/) bidsmaps and workflow documentation for converting XNAT DICOM data to BIDS format.

## Overview

This repository provides pre-configured bidsmaps for MRI protocols used at the Centre for Advanced Imaging (CAI), University of Queensland. These bidsmaps can be reused across subjects within the same scanning protocol, eliminating the need to manually configure BIDS mappings for each participant.

### Available Bidsmaps

| File | Protocol | Scanner | Modalities |
|------|----------|---------|------------|
| `bidsmap_emotyp.yaml` | EMOTYP (Q0707) | Siemens Prisma 3T | T1w, MP2RAGE, BOLD fMRI (3 tasks), GRE fieldmaps, FLAIR, DWI multi-shell |
| `bidsmap_mp2rage.yaml` | MP2RAGE test | Siemens Magnetom 7T | MP2RAGE (INV1, INV2, UNI-DEN) — ND and distortion-corrected |

## Prerequisites

- Python 3.10+
- [BIDScoin 4.6+](https://bidscoin.readthedocs.io/en/stable/installation.html)
- [dcm2niix](https://github.com/rordenlab/dcm2niix) (installed automatically with BIDScoin)

### Installation

```bash
# Create a virtual environment
python -m venv bidscoin_env
source bidscoin_env/bin/activate

# Install BIDScoin
pip install bidscoin[dcm2niix2bids]
```

## Workflow

### 1. Organize Source DICOMs

BIDScoin expects source data in the following structure:

```
sourcedata/
├── sub-001/
│   └── ses-01/
│       ├── 001-localizer/
│       │   ├── file001.dcm
│       │   └── ...
│       ├── 002-t1_mprage_sag/
│       │   └── ...
│       └── 003-bold_task/
│           └── ...
└── sub-002/
    └── ses-01/
        └── ...
```

Each scan series should be in its own numbered folder. If downloading from XNAT, use `xnat-get` which creates this structure automatically:

```bash
xnat-get <PROJECT_ID> <SESSION_LABEL> --target sourcedata/sub-<ID>/ses-01/
```

### 2. Run Bidsmapper (first subject only)

The bidsmapper discovers scan types and creates a provisional bidsmap. You only need to do this once per protocol — or you can skip this step entirely by using a pre-made bidsmap from this repository.

**Option A: Use a pre-made bidsmap**

```bash
# Copy the bidsmap to your BIDS output directory
mkdir -p bids/code/bidscoin
cp bidsmaps/bidsmap_emotyp.yaml bids/code/bidscoin/bidsmap.yaml
```

**Option B: Generate a new bidsmap**

```bash
bidsmapper sourcedata/ bids/
# This opens the bidseditor GUI — review mappings, then save
```

### 3. Edit the Bidsmap (if needed)

Open the bidsmap editor to review and adjust mappings:

```bash
bidseditor bids/
```

Key things to check:
- Task names are clean alphanumeric labels (e.g., `FTB1` not `APMB4BOLDFTB1`)
- Fieldmaps are in the `fmap` section (not `dwi` or `extra_data`)
- Motion-corrected series (MoCoSeries) are in the `exclude` section
- Derived maps (ADC, FA, ColFA, TENSOR) are excluded or in `extra_data`
- `part` values are single strings (`mag`) not lists

### 4. Run Bidscoiner

Convert all subjects using the bidsmap:

```bash
bidscoiner sourcedata/ bids/
```

This processes all subjects/sessions and produces BIDS-compliant NIfTI files with JSON sidecars.

### 5. Validate Output

```bash
# Install bids-validator (npm)
npm install -g bids-validator

# Validate
bids-validator bids/
```

## EMOTYP Protocol Details

The EMOTYP bidsmap handles the following scan types:

| Series | BIDS Output | Notes |
|--------|-------------|-------|
| t1_mprage_sag_p2_iso | `anat/sub-X_ses-X_part-mag_T1w` | Structural T1-weighted |
| csTFL_mp2rage_1mmiso INV1 | `anat/sub-X_ses-X_acq-1mmiso_inv-1_part-mag_MP2RAGE` | MP2RAGE inversion 1 |
| csTFL_mp2rage_1mmiso INV2 | `anat/sub-X_ses-X_acq-1mmiso_inv-2_part-mag_MP2RAGE` | MP2RAGE inversion 2 |
| csTFL_mp2rage_1mmiso UNI_Images | `anat/sub-X_ses-X_acq-1mmiso_run-1_UNIT1` | Uniform image |
| csTFL_mp2rage_1mmiso UNI-DEN | `anat/sub-X_ses-X_acq-1mmiso_run-2_UNIT1` | Denoised uniform image |
| OPTO LEARN | `func/sub-X_ses-X_task-OptoLearn_part-mag_bold` | Optogenetics learning task |
| AP_MB4_BOLD_FT_B1 | `func/sub-X_ses-X_task-FTB1_run-X_part-mag_bold` | Fear Training Block 1 |
| AP_MB4_BOLD_FT_B2 | `func/sub-X_ses-X_task-FTB2_part-mag_bold` | Fear Training Block 2 |
| gre_field_mapping (mag) | `fmap/sub-X_ses-X_magnitude1` + `magnitude2` | GRE fieldmap magnitudes |
| gre_field_mapping (phase) | `fmap/sub-X_ses-X_phasediff` | GRE fieldmap phase difference |
| t2_tse_dark-fluid | `anat/sub-X_ses-X_part-mag_FLAIR` | FLAIR |
| B0_PA | `fmap/sub-X_ses-X_acq-dwi_dir-PA_epi` | Reverse phase-encode for DWI |
| SMS3_DIFF | `dwi/sub-X_ses-X_acq-multishell_dir-AP_part-mag_dwi` | Multi-shell diffusion |
| MoCoSeries | *excluded* | Motion-corrected copies (not needed) |

## Reusing a Bidsmap Across Subjects

Once you have a working bidsmap for your protocol, it applies to all subjects scanned with the same protocol. BIDScoin matches on DICOM attributes (ProtocolName, SeriesDescription, ImageType, etc.), not on file paths.

To convert additional subjects:

```bash
# Add new subjects to sourcedata/
# Then run bidscoiner (it skips already-converted subjects)
bidscoiner sourcedata/ bids/
```

## Troubleshooting

- **"Skipping unknown run"**: A scan type wasn't matched by the bidsmap. Run `bidseditor` to add a mapping for it.
- **IntendedFor warnings**: Fieldmaps need `IntendedFor` metadata to link to functional scans. This can be added in the bidsmap `meta` section or post-hoc.
- **MoCoSeries appearing as extra BOLD runs**: Add explicit exclude entries with matching DICOM attributes (ProtocolName + ImageType containing `MOCO`).

## License

MIT
