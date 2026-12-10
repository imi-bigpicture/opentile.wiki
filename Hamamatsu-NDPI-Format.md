## Introduction

The NDPI-format uses non-rectangular tile size typically 8 pixels high, i.e. stripes. To form tiles, the first multiple
stripes are concatenated to form a frame covering the tile region. Second, if the stripes are longer than the tile
width, the tile is cropped out of the frame. The concatenation and crop transformations are performed losslessly.

A NDPI file can also contain non-tiled images. If these are part of a pyramidal series, opentile tiles the image.

The macro page in NDPI files images the whole slide including label. Label and overview are created by cropping the
macro image.

## Tiles Organization

* https://github.com/imi-bigpicture/opentile/blob/main/opentile/formats/ndpi/ndpi_tiler.py

| TIFFPageSeries  | TIFF Tag                                | opentile type                                 |
|-----------------|-----------------------------------------|-----------------------------------------------|
| index == 0      | 65421 (FLOAT) > 0 (eg. 40.0... 0.15625) | level series                                  |
| name == "Macro" | 65421 (FLOAT) = -1.0                    | overview image (single TIFF Dir)              |
| name == "Map"   | 65421 (FLOAT) = -2.0                    | Map image (single TIFF Dir, unused currently) |
| none            | none                                    | label series (derived from overview series)   |
| none            | none                                    | no thumbnail                                  |

Example:

```
$ tifffile --maxplots=0 downloads.openmicroscopy.org/images/Hamamatsu-NDPI/imagesc-84874/Dguok_A_6275_Con_OV_01.ndpi

Reading TIFF header: 0.347794 s
Generating report:   0.092031 s

TiffFile 'Dguok_A_6275_Con_OV_01.ndpi'  4.20 GiB  5 Pages  3 Series  ndpi

TiffPageSeries 0  'Dguok_A_6…on_OV_01'  81664x234240x3  uint8  YXS  ndpi  3 Levels  1 Pages
TiffPageSeries 1  'Macro'  400x1176x3  uint8  YXS  ndpi  1 Pages
TiffPageSeries 2  'Map'  200x588  uint8  YX  ndpi  1 Pages  @4507912891
...
```

## ICC Profile

It has been acknowledge by Hamamatsu legal team that multiple ICC profiles are being used:

| Product        | ICC profile origin                                |
|----------------|--------------------------------------------------|
| NanoZoomer SQ  | HPK-created profiles using FFEI software         |
| S210           | HPK-created profiles using FFEI software         |
| S60            | HPK-created profiles using FFEI software         |
| S360           | HPK-created profiles using FFEI software         |
| NZDicomMD      | HPUK-created profiles, linear or sRGB-equivalent |

Ref:
* https://github.com/imi-bigpicture/opentile/issues/107

## Metadata

* https://github.com/imi-bigpicture/opentile/blob/main/opentile/formats/ndpi/ndpi_metadata.py

opentile only consider the TIFF tags from the first directory (first page). Typically:

| Tag                 | Number | Description                                  | Example Value                      |
|:--------------------|:-------|:---------------------------------------------|:-----------------------------------|
| ImageWidth          | 256    | Width of the image                           | Eg. 51200                          |
| ImageLength         | 257    | Height of the image                          | Eg. 38144                          |
| BitsPerSample       | 258    | Bits Per Sample                              | Always: 8 8 8                      |
| SamplesPerPixel     | 277    | Samples Per Pixel                            | Always: 3                          |
| RowsPerStrip        | 278    | Rows Per Strip                               | Eg. 38144                          |
| Compression         | 259    | Compresions of the image                     | Always: 7 (=JPEG)                  |
| Photometric         | 262    | Photometric Interpretation                   | Always: 6 (=YCBCR)                 |
| Make                | 271    | Make                                         | Always: Hamamatsu                  |
| Model               | 272    | Model                                        | Eg. NanoZoomer                     |
| XResolution         | 282    | X Resolution                                 | Eg. 21910                          |
| YResolution         | 283    | Y Resolution                                 | Eg. 21975                          |
| ResolutionUnit      | 296    | Resolution Unit                              | Always: 3 (=CENTIMETER)            |
| Software            | 305    | Software                                     | Eg. NDP.scan or NZAcquire          |
| DateTime            | 306    | Date Time of Acquisition                     | Eg. 2009:12:31 09:11:46            |
| Magnification       | 65421  | Magnification of the image (aka SourceLens ) | Eg. 20.0                           |
| SliceLabel          | 65427  | Slice Label (aka Reference)                  | Eg. Dguok_A_6275_Con_OV_01         |
| ScannerSerialNumber | 65442  | Scanner Serial Number                        | Eg. 000231                         |
| Comments            | 65449  | PropertyMap (aka CalibrationInfo)            | Eg. Created=2019/01/11\r\nUpda ... |

## References

* https://openslide.org/formats/hamamatsu/
* https://nanozoomer.hamamatsu.com/eu/en/SDK-API/Our-file-format.html