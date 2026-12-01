# AstroLink

AstroLink is a MATLAB Digital Image Processing course project. It demonstrates image fundamentals and four course units, then runs a six-target FITS image reconstruction workflow using block-DCT coefficient quantization.

## What the integrated pipeline does

For each of six astronomical targets, AstroLink reads the selected FITS science image, applies an 8×8 2-D DCT and coefficient quantization with Δ=2, reconstructs the image, and measures reconstruction error. It creates separate grayscale and pseudocolour displays with an asinh stretch; display transformations do not alter the source arrays used for metrics.

The DCT stage is a lossy quantization demonstration. It does not encode or transmit a bitstream and does not implement an RF channel, so BER is unavailable. The reported SSIM is the project’s global-statistics implementation, not local-window SSIM.

## Final six-target report

The report compares each original pseudocolour image with its reconstruction and lists MSE, PSNR, global SSIM, residual SNR, and BER availability. Display limits are paired within each target and scaled separately between targets, so colors should be compared within a row, not as absolute brightness across different targets. Metrics use original source arrays, never pseudocolour images.

[Open the PDF report](results/final_report/AstroLink_Six_Target_Comparison.pdf)

![AstroLink six-target comparison report](results/final_report/AstroLink_Six_Target_Comparison.png)

## Project layout

```text
AstroLink/
├── AstroLink_Final_Integrated.m   # Six-target pipeline
├── generate_final_report.m        # Exports the final comparison as PNG and PDF
├── run_demo.m                     # Integrated pipeline, viewer, and report
├── run_unit_demos.m                # Sequential course-unit demonstrations
├── unit1/                          # FITS loading, fundamentals, display, intensity
├── unit2/                          # DCT quantization and metric experiments
├── unit3/                          # Enhancement and filtering
├── unit4/                          # Morphology and pseudocolour
├── data/                           # Six selected FITS inputs and Orion manifest
├── Documentation/                  # Audit, theory, results, validation, reference, viva
└── results/final_report/           # Reviewed final report; other outputs are generated
```

Intermediate figures, reconstructed arrays, and metric exports are generated under `results/` when scripts run. They are excluded from version control to keep the repository focused; the reviewed final report is retained.

## Dataset

The integrated dataset contains six independent FITS science images:

| Target | FITS input |
|---|---|
| Orion | `data/orion/MAST_2026-10-09T0632/HST/u2id010gt_drz.fits` (SCI image extension) |
| M51 | `data/m51/h_m51_b_s20_drz_sci.fits` |
| Bug Nebula | `data/Bug Nebula/656nmos.fits` |
| Eagle Nebula | `data/Eagle Nebula/502nmos.fits` |
| M35 cluster | `data/Mesier 35 Cluster/m35_40min_blue.fits` |
| Venus | `data/Ultraviolet Venus/218wmos.fits` |

The images have different stored types, intensity ranges, and sometimes unspecified physical units. Values are converted to double precision for processing without normalizing the scientific arrays to `[0,1]`. Orion’s other chips and FITS products are not part of the six-target set. HDU selections, dimensions, ranges, and available metadata are documented in [Project Audit](Documentation/Project_Audit.md). Exact archive citations for some files remain incomplete.

## Requirements

- MATLAB (the integrated six-target run was verified with MATLAB R2026b)
- FITS functions `fitsinfo` and `fitsread`
- Image Processing Toolbox for functions such as `dct2`, `idct2`, and image display utilities

No Python environment or `requirements.txt` is needed.

## Run the project

Open MATLAB, set the current folder to the cloned `AstroLink` directory, then run:

```matlab
run_demo
```

This runs the six-target pipeline, opens the combined results viewer, and writes the final report to `results/final_report/`. To regenerate the report from existing integrated outputs only, run:

```matlab
generate_final_report
```

To run the separate course demonstrations in sequence, use `run_unit_demos`. Some unit scripts may open multiple figures or request interactive input.

Clone the repository with:

```bash
git clone https://github.com/Eshwar-neitezen/AstroLink.git
cd AstroLink
```

## Evaluation and documentation

The integrated run writes per-target metrics to `results/integrated/metrics/metrics.csv` and saves source/reconstruction arrays and display products under `results/integrated/`. The report and [Results Analysis](Documentation/Results_Analysis.md) describe the measured outputs and their limits.

See [Theory and Implementation](Documentation/Theory_and_Implementation.md), [Function Reference](Documentation/Function_Reference.md), [Validation Checklist](Documentation/Validation_Checklist.md), and [Viva Preparation](Documentation/Viva_Preparation.md) for details.

## Contributors

- Eshwar Hebsur (PES1UG24EC076)
- Danesh Sullad (PES1UG24EC061)
- Prathamesh Shinde (PES1UG24EC153)

## References

- Gonzalez, R. C., and Woods, R. E., *Digital Image Processing*, 4th ed., Pearson, 2018.
- Mikulski Archive for Space Telescopes (MAST), https://archive.stsci.edu/ — Orion manifest and FITS provenance.
- NASA/IPAC Extragalactic Database, https://ned.ipac.caltech.edu/ — M51 object context.

## Limitations and future work

- Six heterogeneous targets are a small sample and do not establish general performance across astronomical imagery.
- Fixed Δ=2 may behave differently across the input intensity scales; an experimental scale-adaptive comparison is documented but does not replace the baseline.
- No bitstream or communication channel exists, so BER and channel SNR cannot be measured.
- Some FITS inputs lack `BUNIT` or full archive provenance; record source metadata when adding more independent targets.
