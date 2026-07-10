## What is the purpose of opentile?

opentile is a Python library for reading tiles from WSI TIFF files. The project's goals are:

- Allow compressed tiles to be read losslessly from WSI TIFFs using 2D coordinates (tile position x, y).
- Provide a unified interface for relevant metadata.
- Support formats handled by tifffile with non-overlapping tile layouts, as well as formats with overlapping tiles (Trestle, Ventana), where de-overlapped tile placement is also exposed.

opentile does not provide methods for reading image regions (for example, `get_region()`). For that use case, see openslide-python, tiffslide, or wsidicomizer.

## Usage areas of opentile

opentile is intended to provide an abstraction layer over private vendor formats in the WSI field. This makes transmuxing (lossless conversion) from one private vendor format (for example, NDPI) to a public format (for example, DICOM WSI) easier.

## How complete is opentile?

The following description of implemented formats does not include all format-specific details already handled internally by tifffile. Additional tifffile-supported formats are likely to be added in future releases.

Formats with overlapping tiles (Trestle, Ventana) still expose raw overlapping source tiles by grid position. In addition, opentile exposes `TiffImage.overlap` (a `TileOverlap`) with the de-overlapped level size and each source tile position, so consumers can compose non-overlapping output tiles.

### Hamamatsu NDPI

The NDPI format uses non-rectangular tiles, typically 8 pixels high (stripes). To produce tiles, multiple stripes are first concatenated to create a frame covering the tile region. If stripes are longer than the tile width, the tile is then cropped from the frame. Both concatenation and cropping are performed losslessly.

An NDPI file can also contain non-tiled images. If these images are part of a pyramidal series, opentile tiles them.

The macro page in NDPI files images the whole slide, including the label. The label and overview are created by cropping the macro image.

[[Hamamatsu NDPI Format]]

### Philips TIFF

The Philips TIFF format allows sparse (missing) tiles. For missing tiles, opentile currently returns a blank (white) tile image using the same JPEG header as the rest of the image.

### Aperio SVS

Some Aperio SVS files contain corrupted tile data at the edges of non-base pyramidal levels. This appears as zero-byte tiles or tiles with invalid pixel data. opentile detects this corruption and returns downscaled image data from lower levels instead. Associated images (label, overview) are not yet handled correctly.

[[Aperio SVS Format]]

### 3DHistech TIFF

Only pyramidal levels are supported (not overviews or labels).

### OME TIFF

Metadata parsing is not yet implemented.

### Trestle TIFF

Trestle TIFF files (identified by a `Software` tag starting with `MedScan`) store tiles that overlap their neighbors by a fixed amount per level. The recorded overlap is used to place each tile on the de-overlapped level (see the note on overlapping formats above).

### Ventana BIF

Ventana BIF files store a single-file pyramidal tiled BigTIFF with overlapping tiles. Per-boundary overlaps and each scanned area's origin are parsed from EncodeInfo XMP (serpentine-indexed), and multi-area slides are supported. Already-stitched (non-overlapping) Ventana TIFF files are also read as a plain tiled pyramid.

## Which platforms are supported?

opentile requires Python 3.9.

## Installation

opentile is available on PyPI:

```
pip install opentile
```

Or on Debian based system, prefer `pipx`:

```
pipx install --force wsidicomizer[openslide]
```

To check your current installed version:

```
$ pipx runpip wsidicomizer list | grep wsidicomizer
wsidicomizer         0.28.0
```