## What is the purpose of opentile

opentile is a Python library for reading tiles from WSI TIFF files. The aims of the project are:

* Allow compressed tiles to be losslessly read from WSI TIFFS using 2D coordinates (tile position x, y),
* Provide a unified interface for relevant metadata,
* Support file formats supported by tifffile that have a non-overlapping tile structure, as well as formats whose tiles overlap their neighbours (Trestle, Ventana), for which the de-overlapped tile placement is also exposed.
* opentile does not provide methods for reading regions from images (e.g. `get_region`()). See [openslide-python](https://github.com/openslide/openslide-python), [tiffslide](https://github.com/bayer-science-for-a-better-life/tiffslide), or [wsidicomizer](https://github.com/imi-bigpicture/wsidicomizer) for such use.

## Usage areas of opentile

Intend is provide a layer of abstraction over different private vendor format in the WSI field. This allow one easier transmuxing (lossless conversion) from one private vendor format (eg. NDPI) into a publicly defined one (eg. DICOM WSI).

## How complete is opentile?

The following description of the workings of the implemented file formats does not include the additional specifics for each format that is handled by tifffile. Additional formats supported by tifffile are likely to be added in future releases.

Formats whose tiles overlap their neighbors (Trestle, Ventana) still serve the raw overlapping source tiles by grid position, and additionally expose TiffImage.overlap (a TileOverlap) giving the de-overlapped level size and the position of each source tile, so a consumer can compose non-overlapping output tiles.

Hamamatsu Ndpi The Ndpi-format uses non-rectangular tile size typically 8 pixels high, i.e. stripes. To form tiles, first multiple stripes are concatenated to form a frame covering the tile region. Second, if the stripes are longer than the tile width, the tile is cropped out of the frame. The concatenation and crop transformations are performed losslessly.

A ndpi-file can also contain non-tiled images. If these are part of a pyramidal series, opentile tiles the image.

The macro page in ndpi-files images the whole slide including label. A label and overview is created by cropping the macro image.

Philips tiff The Philips tiff-format allows tiles to be sparse, i.e. missing. For such tiles, opentile instead provides a blank (currently white) tile image using the same jpeg header as the rest of the image.

Aperio svs Some Asperio svs-files have corrupt tile data at edges of non-base pyramidal levels. This is observed as tiles with 0-byte length and tiles with incorrect pixel data. opentile detects such corruption and instead returns downscaled image data from lower levels. Associated images (label, overview) are currently not handled correctly.

3DHistech tiff Only the pyramidal levels are supported (not overviews or labels).

OME tiff Metadata parsing is not yet implemented.

Trestle tiff Trestle tiff-files (identified by a Software tag starting with MedScan) store tiles that overlap their neighbors by a fixed per-level amount. The recorded overlap is used to place each tile on the de-overlapped level (see the note on overlapping formats above).

Ventana bif Ventana bif-files store a single-file pyramidal tiled BigTIFF whose tiles overlap. The per-boundary overlaps and each scanned area's origin are parsed from the EncodeInfo XMP (serpentine-indexed), and multi-area slides are supported. Already-stitched (non-overlapping) Ventana tiff files are also read, as a plain tiled pyramid.

## Which platforms are supported

opentile requires python 3.9