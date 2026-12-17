# HSI Patch Studio

**[Open the tool](https://mahdiskhorram.github.io/HSI-patch-studio/)** (works in Chrome or Edge)

Cut the same patches from one hyperspectral cube or a whole time series, clean them, and save spectra, cubes and panel SNR.

- **One HTML file.** Nothing to install.
- **Private.** Your files are read on your computer and are never uploaded.
- **One or two cameras**, for example VNIR and SWIR. Draw in one, and the other follows.

![Draw patches in VNIR; the same places appear in SWIR](screenshot_draw.png)

*Example: 20 soil samples and a grey panel, scanned with a VNIR and a SWIR camera. The boxes are drawn in VNIR (left) and placed in SWIR (right) by the page.*

## Start

1. Open the link above, or download `index.html` and open it in Chrome or Edge.
2. Press **Try the demo** to practise, or **Choose folder** to open your own data.

Firefox and Safari also work, but they can save only as a ZIP download.

## How to use it

The small cube at the top left always tells you the next step.

### 1. Open data
- Choose the folder with your cubes. Each `.hdr` must be in the same folder as its data file.
- Every file becomes a time point. Click a name to change it, for example `time1`. Untick a time to leave it out.

### 2. Draw patches
- Type a name, then click the middle of a sample. The next names count up: `soil_1`, `soil_2`, `soil_3`.
- All patches start with the same size. Select one to give it another size, or choose **Rectangle**.
- To get several spectra from one sample, select its patch and press the **Split into** button. For example, 2 x 2 turns `soil_1` into four smaller patches: `soil_1_1`, `soil_1_2`, `soil_1_3` and `soil_1_4`. This is optional.
- With two cameras, draw only in the first picture. The second box is placed for you. Check that it sits on the same spot.
- The list shows the size in each camera, for example `VNIR 160 x 160, SWIR 80 x 80`. Both cover the same area; the numbers differ because the pixels have different sizes.
- One camera alone, for example only VNIR, works too. The second-camera options are then hidden.

**Many time points.** A patch keeps its name and place in every time. Press **All times** to see all pictures with their patches.

![All times, side by side](screenshot.png)

*To show the layout, the same soil scan is used here as time1, time2 and time3. It is not a real time series.*

If samples moved, choose **Own place in each time** and click where the patch is in each picture, or press **Find them for me**. It finds samples that shifted, not samples that were turned. Places it is not sure about are marked "please check".

### 3. Clean
Saturated pixels are removed by default. Everything else is optional: glare and shadow, skipped wavelengths, spectrum smoothing (Savitzky-Golay, Gaussian, median), 3 x 3 image median, and PCA. Red dots on the patch show what is removed.

### 4. SNR of a panel (optional)
This works alone, without samples. Press **Mark a panel**, click an even, clean part of the panel, then press **Calculate SNR**.

![SNR of a panel for every band](screenshot_snr.png)

### 5. Save
Tick what you need and press **Save results**. Each patch is saved with its time and its name, for example `time1_soil_1`, `time2_soil_1`, `time3_soil_1`.

**Save patches** at the top keeps your patches, names and settings, so you can load them again later.

## What you get

| File | What is inside |
|---|---|
| `spectra_mean.csv`, `spectra_median.csv`, `spectra_std.csv` | One row per patch and time. With two cameras, both are in the same row. |
| `cubes_merged/` | One cleaned cube per patch and time, both cameras together (when merging is on) |
| `cubes_cleaned/` | Cleaned patch cubes, each camera separate |
| `cubes_original/` | Patch cubes exactly as recorded |
| `panel_snr.csv` | SNR for every band of every panel |
| `camera_match.csv` | How well the two cameras match, for every patch (when merging is on) |
| `patch_positions.csv` | The place of every patch in every time |
| `patches.json` | Your patches and settings, to load again |

Cubes are ENVI (`.img` + `.hdr`) or NumPy (`.npy`). You get only the files you ticked; the last two are always saved.

## If something goes wrong

| Problem | What to do |
|---|---|
| No cube found | Choose the `.hdr` together with its data file, or the whole folder |
| The two cameras cannot be matched | Press **Show me 3 spots by hand** and click 3 equal spots in both pictures, or choose **By hand** and place both boxes |
| A patch is "not in SWIR" | It is outside the dashed line, where the second camera sees nothing. Move it inside |
| No pixels are left in a patch | Raise the limit in step 3, or move the patch |
| SNR looks too high for raw counts | Set the dark signal in step 4 |

## Formats

| Cube | Details |
|---|---|
| ENVI `.hdr` + data file | BIL, BIP, BSQ; 8 to 64 bit; little or big endian |
| ESRI `.bil` `.bip` `.bsq` + `.hdr` | no padding bytes |
| TIFF, GeoTIFF, BigTIFF | strips or tiles; uncompressed, LZW, Deflate, PackBits |
| MATLAB `.mat` | version 5 to 7, not 7.3 |
| NumPy `.npy` | 3-D array |

HDF5, NetCDF and closed camera formats must be exported to ENVI or TIFF first.

Panel reflectance: CSV or TXT with wavelength and reflectance columns, or an ENVI spectral library (`.sli` + `.hdr`).

## Matching and merging two cameras

The pixel sizes do not have to be known. The page measures the scale from the pictures, so it works with different sensors, whichever camera has the finer pixels.

1. One image near the shared wavelengths is taken from each camera.
2. A rough search over shift, scale and mirroring, then normalised cross-correlation of many small squares and a robust affine fit.
3. A small extra shift for every patch, used only when the match is clear.
4. Merging: on the coarse grid, the fine pixels inside each coarse pixel are averaged (recommended); on the fine grid, coarse pixels are repeated. A pixel that is bad in one camera is removed from both.

It is done again for every time point, and `camera_match.csv` lists the shift and score for every patch. Very smooth scenes cannot be matched this way; click 3 or more equal spots instead. Pixels on sharp edges can still mix materials.

## SNR

`SNR = mean signal / noise standard deviation`, per band. Four ways to get the noise:

| Method | Noise is |
|---|---|
| Line-to-line difference | standard deviation of the difference between neighbouring lines, divided by sqrt(2) |
| Along the scan | standard deviation down each detector column, pooled |
| Whole panel | standard deviation of all panel pixels |
| SSDC | residual after regression on two neighbouring bands and one neighbouring pixel (Roger and Arnold, 1996) |

Use radiance or dark-corrected counts if you can. Reflectance also works, but it includes the noise of the white reference. The known panel reflectance is not needed for SNR; it adds the noise in reflectance units and the error against the certificate.

## Author

Mahdis Khorram

If this tool helps your research, please cite it:

> Khorram, M. (2026). HSI Patch Studio. https://github.com/MahdisKhorram/HSI-patch-studio

## License

MIT. See [LICENSE](LICENSE).
