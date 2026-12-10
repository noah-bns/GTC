# PypeIt Command-Line Tutorial

This tutorial summarizes a PypeIt reduction workflow, from installation of Pypeit, download of tutorial datasets, to the full
setup (through verification, flux calibration, and step-by-step debugging) of tutorials and GTC datasets.

Commands assume PowerShell on Windows unless another shell is stated.

Note: It is the user’s responsibility to remove any bad (or undesired) calibration or science frames from the setup list. Either delete them altogether or comment out with a #.

## Contents

1. [Get command help](#1-get-command-help)
2. [Set up example data](#2-set-up-example-data)
3. [Run a Shane-Kast reduction](#3-run-a-shane-kast-reduction)
4. [Run a Keck-DEIMOS reduction](#4-run-a-keck-deimos-reduction)
5. [Flux-calibrate a DEIMOS spectrum](#5-flux-calibrate-a-deimos-spectrum)
6. [Reduce GTC/OSIRIS+ data](#6-reduce-gtcosiris-data)
7. [Check and diagnose a reduction](#7-check-and-diagnose-a-reduction)
8. [Run individual reduction steps](#8-run-individual-reduction-steps)

---

## 1. Get command help

Add `-h` to any PypeIt command to display its options:

```powershell
pypeit_setup -h
```

To work interactively with FITS images, start Ginga before reducing or
inspecting a dataset:

```powershell
ginga --modules=RC,SlitWavelength &
```

---

## 2. Set up example data

The git branch "PypeIt's development suite" contains the example raw data and calibration
datasets used in the tutorials.

```powershell
git clone https://github.com/pypeit/PypeIt-development-suite.git

$PYPEIT_DEV = "C:\path\to\PypeIt-development-suite"
Set-Location $PYPEIT_DEV

# On mac I did:
#export PYPEIT_DEV=/Users/noah/GTC/PypeIt-development-suite

```

Add symbolic links to any separately stored raw data or calibration files:

```powershell
New-Item -ItemType SymbolicLink -Path RAW_DATA -Target "C:\path\to\RAW_DATA"
New-Item -ItemType SymbolicLink -Path CALIBS -Target "C:\path\to\CALIBS"

# On mac I struggle-fully did:
#ln -s ~/Library/CloudStorage/GoogleDrive-noah.bensoussann@gmail.com/My\ Drive/PypeIt-development-suite/RAW_DATA  RAW_DATA
#ln -s ~/Library/CloudStorage/GoogleDrive-noah.bensoussann@gmail.com/My\ Drive/PypeIt-development-suite/CALIBS  CALIBS
```

Run the development test suite when the suite and its test data are available:

```powershell
$PYPEIT_DEV/pypeit_test all
```

---

## 3. Run a Shane-Kast reduction

The Shane-Kast blue dataset has one instrument configuration, so `-c A` and
`-c all` are equivalent here.

### Create the reduction directory

Always run PypeIt from a reduction directory separate from the raw-data
directory.

```powershell
$RAW_PATH = "C:\path\to\PypeIt-development-suite\RAW_DATA\shane_kast_blue\600_4310_d55"

New-Item -ItemType Directory -Path "SHANE_KAST_RD"
Set-Location "SHANE_KAST_RD"
```

or on mac with the actual paths used:

```bash
mkdir SHANE_KAST_RD
export RAW_PATH=/Users/noah/GTC/PypeIt-development-suite/RAW_DATA/shane_kast_blue/600_4310_d55

cd SHANE_KAST_RD   # this is usually *not* the raw data folder
```

followed by 
```powershell
pypeit_setup -r "$RAW_PATH\b" -s shane_kast_blue -c A
```

### Inspect and edit the PypeIt file

```powershell
Set-Location shane_kast_blue_A
notepad shane_kast_blue_A.pypeit

# that's the fancy way, I used just "cd shane_kast_blue_A"
```

Remove bad or unwanted calibration and science frames from the PypeIt file.
You may delete them or comment a frame out with `#`.

### Run the reduction

```powershell
run_pypeit shane_kast_blue_A.pypeit
```

To overwrite existing reduction products:

```powershell
run_pypeit shane_kast_blue_A.pypeit -o
```

> The `-o` option overwrites existing output files. It does not rebuild
> processed calibration frames. To rebuild them, remove the relevant files
> from `Calibrations/`.

### Check the outputs

#### Inspect calibration files

```powershell
ginga Calibrations\Bias_A_0_DET01.fits
pypeit_chk_edges Calibrations\Edges_A_0_DET01.fits.gz
pypeit_chk_tilts Calibrations\Tilts_A_0_DET01.fits.gz
pypeit_chk_flats Calibrations\Flat_A_0_DET01.fits
```

`pypeit_chk_tilts` compares arc-line traces against the fitted tilts in the image.

#### Inspect reduced spectra

```powershell
pypeit_show_2dspec Science\spec2d_b27-J1217p3905_KASTb_20150520T045733.560.fits
pypeit_show_1dspec Science\spec1d_b27-J1217p3905_KASTb_20150520T045733.560.fits
```

Yellow lines in the 2D viewer mark source traces found by PypeIt.

#### Create a sensitivity function

Use the reduced spectrum of a spectrophotometric standard:

```powershell
pypeit_sensfunc Science\spec1d_b24-Feige66_KASTb_20150520T041246.960.fits `
    -o Kastb_feige66_sens.fits
```

---

## 4. Run a Keck-DEIMOS reduction

DEIMOS observations may contain multiple masks or gratings. PypeIt requires
the calibrations associated with every setup.

If your files included more than one setup (including multiple masks), then the setup names need to be distinguished, replace `A` with `B`, or another
setup identifier. Inspect `setup_files\*.sorted` to find the available setup
options.
PypeIt can construct image mosaics for detectors separated along the dispersion axis.

### Set up the dataset

```powershell
$RAW_PATH = "C:\path\to\PypeIt-development-suite\RAW_DATA\keck_deimos\1200G_M_7750"
#export RAW_PATH=/Users/noah/GTC/PypeIt-development-suite/RAW_DATA/keck_deimos/1200G_M_7750

New-Item -ItemType Directory -Path "KECK_DEIMOS_RD"
Set-Location "KECK_DEIMOS_RD"
#mkdir KECK_DEIMOS_RD
#cd KECK_DEIMOS_RD
pypeit_setup -r $RAW_PATH/DE. -s keck_deimos -c #check the setups possible

pypeit_setup -r "$RAW_PATH\DE." -s keck_deimos -c A
Set-Location keck_deimos_A
```

### Reduce one detector

For a quick test, edit `keck_deimos_A.pypeit` and set the detector to only
one value:

```text
[rdx]
spectrograph = keck_deimos
detnum = 7
```

Use a comma-separated list for multiple detectors, for example:

```text
detnum = 3,7
```

Run the reduction:

```powershell
run_pypeit keck_deimos_A.pypeit -o
```

### Summarize reduced slits

```powershell
pypeit_parse_slits Science\spec2d_DE.20170425.50487-dra11_DEIMOS_2017Apr25T140121.014.fits
```

The output is one row per detector slit with the SpatID (internal PypeIt name), MaskID (user ID), and Flags. A successful slit reduction is
indicated by a slit number rather than `None`.

### Inspect detector 7 2D spectra

```powershell
pypeit_show_2dspec `
    Science\spec2d_DE.20170425.50487-dra11_DEIMOS_20170425T140121.014.fits `
    --det 7
```

Use `--channels` to limit the channels shown to a specific subset. Yellow lines indicate sources that were auto-magically extracted based on the mask design (i.e. insufficient SNR). Night-sky and emission-line
subtraction should be visible in the 2D display.

List the available 1D spectra:

```powershell
pypeit_show_1dspec `
    Science\spec1d_DE.20170425.50487-dra11_DEIMOS_20170425T140121.014.fits `
    --list
```

The 1D summary is also stored in the `spec1d*.txt` file produced beside the
FITS outputs.

View a particular spectrum (the 23rd):

```powershell
pypeit_show_1dspec `
    Science\spec1d_DE.20170425.50487-dra11_DEIMOS_20170425T140121.014.fits `
    --exten 23
```

The estimated error is shown in red.

---

## 5. Flux-calibrate a DEIMOS spectrum

An archived PypeIt sensitivity function can be selected in a flux-calibration
file. For example, create `keck_deimos_1200g_m_7750.flux`:

```text
[fluxcalib]
use_archived_sens = True

# User-defined fluxing parameters:
flux read
  filename
  Science/spec1d_DE.20170425.50487-dra11_DEIMOS_20170425T140121.014.fits
flux end
```

Apply the flux calibration and view the result with `--flux`:

```powershell
pypeit_flux_calib keck_deimos_1200g_m_7750.flux

pypeit_show_1dspec Science/spec1d_DE.20170425.50487-dra11_DEIMOS_20170425T140121.014.fits --exten 23 --flux
```

PypeIt applies a slit-by-slit sky-line flexure correction by default (based on analysis of the sky lines to impose a fixed pixel shift for each detector in the spectral dimension). A more
accurate solution across multiple detectors may require additional
configuration.

---

## 6. Reduce GTC/OSIRIS+ data

### Create the reduction directory

```powershell
New-Item -ItemType Directory -Path "GTC_R2500I_RD"
Set-Location "GTC_R2500I_RD"

$RAW_PATH = "C:\Users\noah.bensoussan\Documents\GTC_RAW\GTC41-25A_0007\R2500I"
```
In mac I used:

```bash
mkdir GTC_R2500I_RD
cd GTC_R2500I_RD

export RAW_PATH=/Users/noah/GTC/RAW_GTC/R2500I 
```
### Create an observation log

List available observation-log key names:

```powershell
pypeit_obslog gtc_osiris_plus -r "$RAW_PATH" -k > obslog_keys.txt
```

Write the selected or full column listing to a text file:

```powershell
pypeit_obslog gtc_osiris_plus -r "$RAW_PATH" -c all |
    Out-File -Encoding utf8 obslog_columns.txt
```

If PypeIt reports that it cannot find raw files, check that:

- `$RAW_PATH` is a valid existing Windows path;
- the directory contains the `.fits` or `.fits.gz` files;
- `gtc_osiris_plus` is the correct PypeIt spectrograph name.

### Generate the PypeIt setup

```powershell
pypeit_setup -r "$RAW_PATH" -s gtc_osiris_plus -c all
Set-Location gtc_osiris_plus_A
```

Review the setup file and change standard-star entries to `science` only when
the labelled standard-star frames are not intended to be used as standards.

Run the reduction:

```powershell
run_pypeit gtc_osiris_plus_A.pypeit -o
```

---

## 7. Check and diagnose a reduction

### Check slit detection and extraction

```powershell
pypeit_parse_slits `
    Science\spec2d_0005546748-20250814-OSIRIS-OsirisMOS-red_box_OSIRIS_20250815T025930.142.fits
```

In the `.log`file and the 2D image look for:

- failed slit-edge or slit-trace detection;
- missing "find object" detections;
- extraction warnings or missing 1D extensions;
- unusual trace positions or discontinuous object traces.

---

## 8. Run individual reduction steps

Running steps individually is useful for diagnosing failures or viewing
intermediate products without rerunning the complete reduction.

Use Ginga and PypeIt's object-checking tools to inspect any affected science
frame. You must enable remote Ginga and use the `--show` or `-s` option.

### Step 0: Run only up to a calibration step

`pypeit_run_to_calibstep` requires:

1. the PypeIt reduction file;
2. the last calibration step to run;
3. either a science frame or a calibration-group ID (and --det optionally).

Supported calibration steps are:

- `align`
- `arc`
- `bias`
- `bpm`
- `dark`
- `flats`
- `scattlight`
- `slits`
- `tiltimg`
- `tilts`
- `wv_calib`

For example:

```powershell
pypeit_run_to_calibstep shane_kast_blue_A.pypeit wv_calib `
    --science_frame b28.fits.gz -s
```

The `-s` option enables diagnostic plots. Ginga must have been started with
the remote-control modules described above.

Once the calibrations are made, the data reduction runs in three steps: 

- Basic Image Processing
- Finding Object
- Object Extraction

### Step 1: Process a raw image

```powershell
pypeit_reduce_by_step my_reduction.pypeit science_frame.fits process `
    --det 1 --show
```

Outputs include:

- `Intermediate\sciImg_<basename>_<det>.fits`, the processed science image;
- `Intermediate\bkgImg_<basename>_<det>.fits`, the background image, when
  applicable.

### Step 2: Find objects

```powershell
pypeit_reduce_by_step my_reduction.pypeit science_frame.fits findobj `
    --det 1 --show
```

Outputs include:

- `Science\initsky_<basename>_<det>.fits`, the initial sky model;
- `Science\spec1d_<basename>_<det>.fits`, the object catalog and traces,
  before the final extraction.

### Step 3: Extract spectra

```powershell
pypeit_reduce_by_step my_reduction.pypeit science_frame.fits extract `
    --det 1 --show
```

Final products include:

- `Science\spec2d_<basename>.fits`, the 2D spectrum;
- `Science\spec1d_<basename>.fits`, the extracted 1D spectra.

### Step 4: Return to a complete reduction

To remove generated Science and Calibration directories before a fresh run with the optimized parameters:

```powershell
Remove-Item -Recurse -Force Science, Calibrations
#rm -rf Science/ Calibrations/ # Remove intermediate files to start fresh

run_pypeit my_reduction.pypeit
```

Use this only after confirming that the old outputs are no longer needed.
