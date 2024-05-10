## Introduction

This was prompted by discussion with David Waterman (https://github.com/dagewa) about comments in his recent [paper](https://doi.org/10.1016/j.str.2023.07.004). 

The RELION [source code](https://github.com/3dem/relion) contains an explanation of the problem with MRC files in [lines 227-240](https://github.com/3dem/relion/blob/e5c4835894ea7db4ad4f5b0f4861b33269dbcc77/src/rwTIFF.h#L227-L240) of `src/rwTIFF.h` 

`3dmod` (from [IMOD](https://bio3d.colorado.edu/imod/)) and `e2display.py` (from [EMAN2](https://blake.bcm.edu/emanwiki/EMAN2)) display MRC files with the 1st pixel in the image data as the lower left corner of the image. i.e. data in the file are flipped in Y before display. 

`relion_display` does not do this and like `dials.image_viewer` interprets MRC files following the FEI/ThermoFisher convention - Appendix C [here](https://www.ccpem.ac.uk/downloads/EPU_user_manual_AppendixCfordistribution.pdf) - where the 1st pixel value in the file is shown at the top left corner of the image. 

Because of this confusion RELION flips the Y-axis when it reads/writes TIFF files. This means that a MRC file written from IMOD/EMAN2 will display in `relion_display` with the same orientation as a TIFF file but *both* will appear to be flipped in Y. 

## Examples

A picture tells a thousand words... I started with a (16 bit) TIFF made in GIMP. In the following examples the order is always the same. From L->R: reading the file and displaying using `tifffile` or `mrcfile` and `matplotlib`, `e2display.py` from EMAN2, `3dmod` from IMOD and `relion_display`

### TIFF display

<img width="1737" alt="Screenshot 2024-05-09 at 20 25 57" src="https://github.com/huwjenkins/em_image_conversions/assets/12660582/193013c8-1407-409b-ba1f-a68073acd43e">


As can be seen it appears only RELION flips the Y-axis. This is correct as 0,0 is bottom left in `e2display.py` and `3dmod` but top left in `relion_display`. As 0,0 was top left in the original TIFF file (see left hand image) in fact all 3 programs have flipped the Y-axis compared to the TIFF definition. 

### MRC display

I converted the TIFF to MRC using the following Python code

```Python
import tifffile
import mrcfile
data = tifffile.imread('arrow.tiff', key=0)

with mrcfile.new('arrow.mrc') as mrc:
  mrc.set_data(data)
  mrc.update_header_from_data()
  mrc.update_header_stats()
```
<img width="1737" alt="Screenshot 2024-05-09 at 20 42 04" src="https://github.com/huwjenkins/em_image_conversions/assets/12660582/e89b75e2-59e7-47b0-8052-b3bb60897273">

As expected `e2display.py` and `3dmod` orient the image differently to the order in which the data are written.

### Conversion with `e2proc2d.py` (EMAN2)

I converted the TIFF to MRC using EMAN2:

```
e2proc2d.py arrow.tiff arrow_eman2.mrc
```

<img width="1737" alt="Screenshot 2024-05-09 at 21 00 29" src="https://github.com/huwjenkins/em_image_conversions/assets/12660582/3e033d05-b03c-4bd2-95af-d1e58d3f28a0">

Now `e2display.py` and `3dmod` and `relion_display` all show the image in the same orientation as they display the original TIFF file.

 
### Conversion with `tif2mrc` (IMOD)

I converted the TIFF to MRC using IMOD:

```
tif2mrc arrow.tiff arrow_imod.mrc
```

<img width="1737" alt="Screenshot 2024-05-09 at 21 03 25" src="https://github.com/huwjenkins/em_image_conversions/assets/12660582/f4cb5873-c627-4c89-b432-88976ad83f60">

Again `e2display.py` and `3dmod` and `relion_display` all show the image in the same orientation as they display the original TIFF file.

## Conclusion

If you convert files in another image format to MRC with EMAN2 or IMOD then the MRC file will be written so the orientation of the image is preserved when the data are displayed in the order EMAN2 or IMOD interpret MRC files. This leads to a Y-axis flip compared to the original image in any software that interprets MRC files following the FEI convention. 

This is by design and the authors of both EMAN2 and IMOD strongly believe that their interpretation of the MRC format is correct:

EMAN2 https://groups.google.com/g/eman2/c/Pk10hlyUiaY/m/F14iEENGAAAJ

IMOD https://forum.image.sc/t/mrc-files-are-read-in-flipped-in-y/2454

I suggest for 3D ED data no-one should use EMAN2 or IMOD to convert images to MRC format unless they know the resulting files will only be used within these programs. 
