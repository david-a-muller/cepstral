# Cepstral Strain Mapper

A browser app for mapping strain from 4D-STEM data with the exit-wave power cepstrum (EWPC). It is mainly intended for my Nanocharacterization class: students can measure strain, lattice rotation and lattice-vector maps in a web browser without installing any code. Everything runs in a single `index.html` file, and data is processed locally in the browser. Nothing is uploaded.

It is a stripped-down offshoot of the [4D-STEM Browser](https://github.com/david-a-muller/4D-STEM-browser), and it replaces our Jupyter-notebook workflow for cepstral strain mapping.

**Live version: [https://david-a-muller.github.io/cepstral-strain-mapper/](https://david-a-muller.github.io/cepstral-strain-mapper/)**. Or download `index.html` and open it in any modern browser.

## How it works

A nanobeam diffraction pattern I(k) of a crystal is a lattice of spots whose intensities change with thickness and tilt. The EWPC,

  EWPC(r) = | FFT( w(k) · log( I(k) − min I + c ) ) |,

where w is a Hann window and c is a small offset, turns it into a real-space-like pattern with sharp peaks at the interatomic vectors. Taking the log separates the lattice periodicity from the slowly varying spot intensities, so the peak positions are insensitive to dynamical diffraction and mistilt (Padgett et al., 2020). Tracking these peaks across the scan gives the local lattice vectors, and comparing them with a reference region gives the strain.

### Transform: log or √

The **transform** menu chooses what is applied to the pattern before the FFT:

- **EWPC, |FFT(log I)|** (default): the exit-wave power cepstrum. The log turns the spot-intensity envelope into an additive term that stays near zero quefrency, so the lattice peaks are robust to tilt, thickness and dynamical intensity changes.
- **√ variant, |FFT(√I)|**: for noisy, low-count data. The log strongly amplifies the near-empty background pixels between the diffraction spots, where shot noise dominates. √ compresses the dynamic range less, so the background noise carries less weight. It is less robust when the spot intensities vary strongly from one position to the next.

The **offset** is added to I − min(I) before the transform: 0.1 by default for the log, and 0 for √. Changing the transform or the offset recomputes the cepstra, and the peaks must then be mapped again. On the simulated demos, √ roughly halves the strain noise (0.05% against 0.08% RMS in demos 1 and 2; 0.11% against 0.18% in demo 3) with no added bias. Those demos have constant spot intensities, so they do not test the log's advantage, and on real data it is worth trying both. At very low dose, both are limited by counting noise and perform the same.

## Workflow

The page walks through four steps, shown as numbered chips at the top.

1. **Load data.** The EWPC of every pattern is computed straight away, in parallel Web Workers (one per CPU core).
2. **Pick at least two EWPC spots.** Two spots are suggested automatically: the strongest non-collinear peaks, keeping one of each ± pair. Click a peak to put a window on it (it snaps to the local maximum), or drag to draw a window by hand. Drag a window to move it, drag its edge to resize it, and press **Del** to remove the selected window. The real-space panel shows the **cepstral dark field** of the windows (the EWPC summed inside them) and updates as you move them. If the sample has grains at different orientations, switch Real-space to **Rectangle (avg)**, draw a box inside one grain, and press **Suggest spots**: the spots are then picked from the EWPC averaged over that box, and the dark field lights up only the grains with that orientation.
3. **Map peak positions.** Each window's peak is found to sub-pixel precision at every scan position (whole scan, inside a threshold mask, or inside the averaging box).
4. **Set the reference region.** Drag a box on any strain map. Until you do, the reference is every valid position. Strain, rotation and all display settings update instantly; nothing needs to be re-run.

Click any strain map to see that position's EWPC with the fitted peaks marked (white crosses; a red ring flags a peak on its window edge).

### Peak fitting

- **Continuous-FT maximum** (default): the peak is the maximum of |Σ f(k) e^(−2πi q·k)|² at non-integer q, where f is the windowed, transformed pattern (log or √), as in Padgett et al. (2020). It starts from the integer maximum and takes Newton steps using exact first and second derivatives, so it converges in a few iterations. This works for any pattern size, including non-power-of-two sizes such as 124 × 124 or 130 × 128.
- **Parabolic fit** (faster): a three-point parabola through the FFT magnitude in x and y. It is noisier and biased toward pixel centres. It is there to compare with.

### Strain

- The EWPC peaks are real-space lattice vectors. With reference vectors **r**ᵢ (the median or mean over the reference region) and local vectors **d**ᵢ, the deformation **F** is the least-squares solution of **d**ᵢ = **F r**ᵢ. Two spots give it exactly, and more spots give a least-squares fit. Tick or untick **use** to choose which spots enter the fit.
- **F** is split by polar decomposition into a rotation and a symmetric stretch: **F = RU** with strain **U − I** in the reference frame (default), or **F = VR** with strain **V − I** in the local frame.
- **Basis:** the strain tensor can be expressed in any rotated frame. **x′ ∥ spot 1** aligns x′ with the first spot's reference vector, which helps when the lattice is rotated relative to the detector.
- **Views:** strain tensor and rotation; principal strains, principal-axis angle and dilatation; spot-vector length and angle; and fit quality (peak height divided by the window median).
- A warning appears when the chosen spots are nearly collinear (for example a spot and its Friedel partner), since they cannot fix a 2D strain.

### Masking

- **min peak/bg** hides positions where any used spot's peak is weaker than this multiple of its window median. After mapping it is set automatically from the data: an Otsu split of log(peak/bg) separates vacuum or other grains from the crystal being mapped, and the threshold is put midway between the two groups. Press **auto** to recompute it.
- **hide edge hits** hides positions where a peak landed on its window edge, which usually means the window is too small there.
- **Threshold mask:** threshold any real-space image (for example the cepstral dark field), then either map only inside the mask or apply it to the results.

### Display and export

- A narrow histogram beside each view, with draggable contrast limits; linear, square-root and log scaling; several colour maps; and sharp-pixel or smooth display. For the EWPC, **hide centre r** blanks the zero-quefrency peak so the lattice peaks set the contrast.
- Diverging colour maps with symmetric ranges for strain (%) and rotation (°), and an **auto** range that covers 98% of the valid values.
- Optional calibration (beam energy and mrad/px) gives EWPC vector lengths in Å: d = q·λ / (N·Δθ). Strain does not need it.
- **Save results…**
  - A figure of the maps shown, as PNG, or as PDF with a caption recording the spots, fit method, reference region, basis and masking.
  - All maps plus the fitted peak positions as a NumPy `.npz`: `eps_xx`, `eps_yy`, `eps_xy`, `rotation_deg`, `eps_1`, `eps_2`, `principal_angle_deg`, `dilatation`, `valid`, `reference_vectors_px`, and for each spot `spotN_x`, `spotN_y`, `spotN_peak`, `spotN_background`, `spotN_edge` and its window. Strain is stored as a fraction and is NaN where masked. Load it with `d = np.load("name_strain.npz")`; the settings are in `json.loads(bytes(d["settings_json"]))`.
  - One map as CSV, or the settings and spot windows as JSON.
- **Save panels…** exports the pattern and real-space panels as PNG, PDF or CSV.

Keyboard: **W A S D** nudge the selected spot window (or the virtual detector), **Del** removes the selected window, and **I J K L** (or the arrow keys) move the probe or the averaging box. Hold **Shift** to move 5 pixels per press.

## Supported file formats

The loaders are the same as in the 4D-STEM Browser:

| Format | Notes |
|---|---|
| HDF5 / EMD / py4DSTEM (`.h5`, `.hdf5`, `.emd`) | Lists the 3D and 4D datasets so you can choose one, and reads scan- and pattern-shape metadata where present. Calibration saved by the 4D-STEM Browser (beam energy, mrad/px) is picked up. Needs an internet connection the first time, because the HDF5 reader (h5wasm) loads from a CDN. |
| MATLAB `.mat` | v5/v7 files are read directly; v7.3 files use the HDF5 reader. Choose detector-first or scan-first dimension order. |
| TIFF stacks (`.tif`, `.tiff`) | One diffraction pattern per page. You enter the scan shape. |
| EMPAD `.raw` | 128×130 float32 frames, with the two metadata rows dropped. The scan size is read from file names like `scan_x256_y256.raw`. |
| NumPy `.npy` | 3D or 4D, C-ordered arrays. |

### File size

The whole dataset is held in the browser's memory, and so is the EWPC of every pattern (4 bytes per element), so the limit depends on the format, the browser and the free memory:

| Format | Memory needed while loading | Hard limit |
|---|---|---|
| NumPy `.npy`, EMPAD / raw binary | about 1× the file size, plus the EWPC | none beyond the browser's single-block limit |
| TIFF stacks | about 2×, plus the EWPC | as above |
| MATLAB `.mat` (v5/v7) | about 3×, plus the EWPC | as above |
| HDF5 / EMD / py4DSTEM, MATLAB v7.3 | about 3×, plus the EWPC | the dataset must be under about 3.5 GB: the HDF5 reader is a 32-bit WebAssembly build, which can address at most 4 GB |

- **EWPC:** for float32 data it equals the data size, so a 1 GB float32 file needs about 2 GB once loaded, and more at the peak of loading.
- **Browser limits:** Chrome and Edge allow single blocks of tens of GB, so there the free RAM is what limits you. Firefox caps a single block at 8 GB. Safari is more restrictive.
- **On loading:**
  - Before reading, the app checks that it can allocate the data and the EWPC, and refuses files over the HDF5 limit.
  - It asks before loading anything that needs more than 2 GB.
  - If the browser runs out of memory part-way, it says so instead of failing silently.
- **What fits:** for comfortable work keep files to about a GB. To reduce a larger file, bin the scan first, e.g. `dc.bin_R(2)` in py4DSTEM (binning the detector, `bin_Q`, moves the EWPC peaks closer to the centre), or crop it. Files much bigger than memory need a tool that reads from disk, such as the py4DGUI cepstral strain plugin.

## Demo data sets

Simulated data sets with known strain fields can be loaded from the **Load demo data** menu:

1. **Tetragonal film on a cubic substrate:** a/c stripe domains (a = 3.93 Å, c = 4.10–4.13 Å) with ±0.8° domain tilts, on a 3.95 Å substrate, with vacuum above. The reference region is preset to the substrate, and the vacuum is masked automatically. Scan 64 × 64, patterns 128 × 128.
2. **Edge dislocation** (b = 3.95 Å, ν = 0.3) in a cubic lattice rotated 4° relative to the detector. Try **x′ ∥ spot 1** to recover the rotation. Scan 64 × 64, patterns 128 × 128.
3. **WS₂–WSe₂ coherent lateral superlattice triangles on amorphous SiNₓ,** modelled on Xie et al. (2018). There are three triangles with lattices rotated 0°, 20° and 40°. In each sector of a triangle the stripes run parallel to that sector's edge. The lattice parameter along the stripes (a∥) is common to both materials, while a⊥ alternates between −1.4% (WS₂) and +1.2% (WSe₂). There are small sector-dependent rotations and one misfit-dislocation rotation dipole. The demo opens with an averaging box inside the large triangle and spots picked from it. Move the box to another triangle and press **Suggest spots** to map that one. Scan 104 × 104 (about 20 nm step), patterns 64 × 64.

The patterns are small antialiased disks placed on the local reciprocal lattice (**F**⁻ᵀ applied to the reference reciprocal lattice), with Poisson-like noise and, in demo 3, an amorphous ring from the support. They are teaching examples, not dynamical simulations. With the default settings the retrieved strain matches the known field to about 0.1% RMS in demos 1 and 2, and to about 0.2% in demo 3. Demo 3 has fewer detector pixels and a noise level set to match the 0.18% precision reported by Han et al. (2018).

## Conventions

- Detector, EWPC and image coordinates are x = column and y = row (pointing down). EWPC positions are in fftshifted pixels, with zero quefrency at (⌊kx/2⌋, ⌊ky/2⌋).
- For non-square patterns the EWPC vectors are rescaled per axis (to √(kx·ky) pixels) before the strain fit, so that x and y have the same physical scale. This assumes square detector pixels.
- Angles, including the rotation θ and the basis angle, are counter-clockwise as displayed.
- ε<sub>xy</sub> is the tensor shear strain (half the engineering shear strain).
- The scan and the detector are assumed to share axes. If your detector is rotated relative to the scan, set the basis angle accordingly.

## References

The EWPC transform and the continuous-Fourier-transform peak fitting:

> E. Padgett, M. E. Holtz, P. Cueva, Y.-T. Shao, E. Langenberg, D. G. Schlom, D. A. Muller (2020). *The exit-wave power-cepstrum transform for scanning nanobeam electron diffraction: robust strain mapping at subnanometer resolution and subpicometer precision.* Ultramicroscopy **214**, 112994. https://doi.org/10.1016/j.ultramic.2020.112994

Strain mapping of WS₂–WSe₂ lateral heterostructures, and the coherent superlattices that demo 3 is modelled on:

> Y. Han, K. X. Nguyen, M. Cao, P. D. Cueva, S. Xie, M. W. Tate, P. Purohit, S. M. Gruner, J. Park, D. A. Muller (2018). *Strain Mapping of Two-Dimensional Heterostructures with Sub-Picometer Precision.* Nano Letters **18**, 3746–3751. https://doi.org/10.1021/acs.nanolett.8b00952

> S. Xie, L. Tu, Y. Han, L. Huang, K. Kang, K. U. Lao, P. Poddar, C. Park, D. A. Muller, R. A. DiStasio Jr., J. Park (2018). *Coherent, atomically thin transition-metal dichalcogenide superlattices with engineered strain.* Science **359**, 1131–1136. https://doi.org/10.1126/science.aao5360

## Authors

Written by David A. Muller together with Claude (Anthropic).

## License

MIT License: see [LICENSE](LICENSE). If you use this app in published work, please cite the Ultramicroscopy paper above.
