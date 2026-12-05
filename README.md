# WISPR: ImageJ/Fiji Macro Toolkit

A collection of ImageJ/Fiji macros for batch image stitching, processing, spatial registration, and file conversion. Developed to simplify and automate repetitive workflows in scientific imaging, with particular applications in spectral imaging and chemical mapping.

The macros are written in ImageJ Macro Language (IJM) and are designed to run in [Fiji](https://fiji.sc/), an open-source distribution of ImageJ.

**Introduction and tutorials:**  
https://rpackagelab.blogspot.com/2026/12/introducing-wispr-toolbox-for-batch.html

## Macros

### Batch Grid Stitching

This tool is designed to reconstruct large-area images from multiple adjacent or partially overlapping acquisition regions.

The stitching is based on a previously registered tile configuration generated using the **Grid/Collection Stitching** plugin. The tool reuses the established spatial coordinates to batch-stitch corresponding images across multiple tile folders, avoiding the need to register each image independently.

An optional **Global Intensity Correction** can be applied to reduce intensity differences between overlapping regions using a globally optimized set of correction factors.

#### Requirements

- [Grid/Collection Stitching](https://imagej.net/plugins/image-stitching) plugin

#### Usage

1. **Prepare the dataset**
   - Organize the acquired regions into individual tile folders within a parent directory.
   - Ensure that corresponding images have identical filenames across all tile folders.

2. **Generate the tile configuration**
   - Select a representative image from each tile and copy the images into a temporary folder.
   - Rename the images according to their corresponding tile folder names (e.g., `Tile_01.tif`, `Tile_02.tif`).
   - Run **Grid/Collection Stitching** in Fiji to register the tiles and generate a `TileConfiguration.registered.txt` file.

3. **Run Batch Grid Stitching**
   - Launch WISPR and select **Batch Grid Stitching**.
   - Specify the parent dataset directory and the registered tile configuration file.
   - Optionally enable global intensity correction.

4. **Output**
   - Reconstructed images are saved as TIFF files in a `Stitched_Results` subfolder within the parent dataset directory.
   - A processing log and, when intensity correction is enabled, a CSV file containing the calculated correction factors are also generated.

**Note:** Global intensity correction modifies pixel intensities and is intended to improve visual consistency rather than preserve quantitative intensity values.

---

### Batch Image Processing

This tool allows multiple processing operations to be applied consistently across a collection of images, including resizing, cropping, rotation, flipping, grayscale LUT conversion, contrast normalization, and 8-bit conversion.

Processed images can be exported individually or combined into a multipage TIFF stack. An optional brightness-ranking function sorts images according to their total brightness and adds a four-digit numerical prefix to their filenames.

#### Features

- Batch processing of TIFF, JPEG, and PNG images
- Optional image resizing with selectable interpolation (nearest-neighbor, bilinear, or bicubic)
- Cropping to predefined dimensions with selectable positioning (center or corners)
- Rotation by 90° clockwise, 90° counterclockwise, or 180°
- Horizontal and vertical flipping
- Conversion to grayscale LUT
- Contrast normalization
- Conversion to 8-bit
- Saving in the original format or as TIFF, JPEG, or PNG
- Export as individual images or a multipage TIFF stack
- Optional brightness-based ranking of processed images using total pixel intensity

#### Usage

1. **Select folders**
   - Choose the input folder containing the images to process.
   - Choose the output folder for the processed images.
   - The output folder can be the same as the input folder, allowing original files to be overwritten.

2. **Select processing options**
   - Enable or disable resizing, cropping, rotation, flipping, grayscale LUT conversion, contrast normalization, and 8-bit conversion as needed.
   - Select the appropriate interpolation method when resizing.
   - Specify the target dimensions and cropping position when applicable.

3. **Select output format**
   - Keep the original format or convert the images to TIFF, JPEG, or PNG.
   - Choose between saving individual images or combining them into a multipage TIFF stack.

4. **Optional brightness ranking**
   - Enable brightness ranking to sort the processed images from highest to lowest total brightness.
   - A four-digit numerical prefix is added to the beginning of each filename, e.g. `0001_image.tif`.
   - Brightness is calculated as the mean pixel intensity multiplied by the number of pixels.
   - This option is available only when saving individual images.

5. **Output**
   - Processed images are saved in the selected output folder.
   - A timestamped processing log is also generated.

**Note:** Brightness ranking reflects total image signal and should not be directly interpreted as a measure of concentration or abundance. Results may depend on image dimensions, bit depth, intensity scaling, and previous processing operations.

**Warning:** If the input and output folders are the same, original files may be overwritten. It is generally recommended to use separate folders to preserve the original images. Converting high-bit-depth images to 8-bit or applying contrast normalization may also modify or reduce the quantitative information available in the original data.

---

### Batch Image Registration

This tool is designed to register a collection of spatially aligned images to a common reference image, such as a visible-light (RGB) photograph.

The registration is based on manually selecting corresponding landmarks in the reference image and the target image dataset using the **ImageJ/Fiji multi-point selection tool**. The **Landmark Correspondences** plugin is then used to estimate an **Affine transformation** by least-squares fitting. The same transformation parameters are applied to all target images, which are resampled onto the pixel grid of the reference image.

Nearest-neighbor (default) and bilinear interpolation are available.

#### Requirements

- [Landmark Correspondences](https://imagej.net/plugins/landmark-correspondences) plugin

#### Usage

1. **Select reference image**
   - Run the macro and choose the reference image defining the desired spatial coordinate system (e.g., an RGB photograph).

2. **Select target images**
   - Choose the folder containing the images to register.
   - All target images must already be spatially aligned with one another and should preferably have identical dimensions.

3. **Select corresponding landmarks**
   - Select approximately 10 recognizable points on the reference image using the multi-point selection tool.
   - Select the corresponding points in the target image sequence, following exactly the same order.
   - Landmarks should preferably be distributed across the entire image to improve registration accuracy.

4. **Select interpolation method**
   - Choose between nearest-neighbor and bilinear interpolation.
   - Nearest-neighbor interpolation is recommended when preserving original pixel intensity values is important.

5. **Register images**
   - The macro uses Landmark Correspondences to estimate an Affine transformation and applies it to all target images.
   - Registered images inherit the spatial dimensions of the reference image.

6. **Output**
   - Registered images are saved as TIFF files in a `Registered` subfolder within the target image directory.
   - A timestamped processing log and a CSV file containing the selected landmark coordinates are also generated.

**Note:** Registration accuracy depends on the quality and spatial distribution of the selected landmarks. The resulting images should be visually inspected using overlays or other suitable comparison methods.


## Requirements

The macros are written in the ImageJ macro language (IJM) and are intended to run in **ImageJ or Fiji**.

The following additional Fiji plugins are required for specific tools:

- **Batch Grid Stitching:** [Grid/Collection Stitching](https://imagej.net/plugins/image-stitching)
- **Batch Image Registration:** [Landmark Correspondences](https://imagej.net/plugins/landmark-correspondences)

The Batch Image Processing tool does not require any additional plugins.

## Installation and General Usage

1. Clone or download this repository.
2. Download and install [Fiji](https://fiji.sc/), an open-source distribution of ImageJ recommended for scientific image processing.
3. Open Fiji and choose one of the following options to run a macro:
   - **Temporary installation:** Navigate to **Plugins → Macros → Install...**, select the desired `.ijm` file, and launch it from **Plugins → Macros**.
   - **Direct execution:** Open the `.ijm` file in the Fiji Script Editor and click **Run**.
   - **Permanent installation:** Place the macro in the appropriate Fiji `scripts/Plugins/` directory. For automatic menu integration, rename the file using a trailing underscore before the `.ijm` extension (e.g., `WISPR_.ijm`). Restart Fiji to make the macro available from the **Plugins** menu.
4. Follow the on-screen instructions for the selected macro.

**Note:** Some macros require additional Fiji plugins, as described in the [Requirements](#requirements) section. Original datasets should always be retained, and existing output files should be checked before repeating operations to avoid unintended overwriting.
