## Introduction

Some Aperio SVS files have corrupt tile data at edges of non-base pyramidal levels. This is observed as tiles with
0-byte length and tiles with incorrect pixel data. opentile detects such corruption and instead returns downscaled image
data from lower levels.

## Tiles Organization

* https://github.com/imi-bigpicture/opentile/blob/main/opentile/formats/svs/svs_tiler.py

| TIFFPageSeries      | opentile type    |
|---------------------|------------------|
| name == "Baseline"  | level series     |
| name == "Label"     | label series     |
| name == "Macro"     | overview series  |
| name == "Thumbnail" | thumbnail series |

Example:

```
$ tifffile --maxplots=0 openslide.cs.cmu.edu/download/openslide-testdata/Aperio/CMU-1.svs | head

Reading TIFF header: 0.126065 s
Generating report:   0.022012 s

TiffFile 'CMU-1.svs'  169.33 MiB  6 Pages  4 Series  svs

TiffPageSeries 0  'Baseline'  32914x46000x3  uint8  YXS  svs  3 Levels  1 Pages
TiffPageSeries 1  'Thumbnail'  732x1024x3  uint8  YXS  svs  1 Pages
TiffPageSeries 2  'Label'  463x387x3  uint8  YXS  svs  1 Pages
TiffPageSeries 3  'Macro'  431x1280x3  uint8  YXS  svs  1 Pages
...
```

## ICC Profile

Some SVS file do provide an ICC Profile (TIFF Tag 34675). `opentile` extract both the raw byte as well a high level
description. Typically, the ICC Profile name can be any of:

| ColorSpace   | ICC Profile description                                                                                                                                                        |
|--------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| AT2          | Microsoft color profile 4.0, type SICC, RGB/XYZ-scnr device by SICC, 1687824 bytes, 6-5-2013 19:20:12, transparent, relative colorimetric, 0xb5a5761d7db0bb21 MD5 'AT2'        |
| ScanScope v1 | Microsoft color profile 2.4, type APPL, RGB/Lab-scnr device by LOGO, 141992 bytes, 15-10-2007 14:30:02                                                                         |
| Segue_v1     | Microsoft color profile 4.0, type SICC, RGB/XYZ-scnr device by SICC, 13113264 bytes, 21-8-2016 14:56:32, transparent, relative colorimetric, 0x9bbdcaae706171a9 MD5 'Segue_v1' |
| Segue_v3     | Microsoft color profile 4.0, type SICC, RGB/XYZ-scnr device by SICC, 13113264 bytes, 9-8-2021 18:14:24, transparent, relative colorimetric, 0xd7720e141e23c961 MD5 'Segue_v3'  |

Example:

```
$ tiffdump openslide.cs.cmu.edu/download/openslide-testdata/Aperio/CMU-1.svs
openslide.cs.cmu.edu/download/openslide-testdata/Aperio/CMU-1.svs:
Magic: 0x4949 <little-endian> Version: 0x2a <ClassicTIFF>
Directory 0: offset 157121040 (0x95d7a10) next 157593686 (0x964b056)
[...]
ICC Profile (34675) UNDEFINED (7) 141992<00 0x2 0x2a 0xa8 0x41 0x50 0x50 0x4c 0x2 0x40 00 00 0x73 0x63 0x6e 0x72 0x52 0x47 0x42 0x20 0x4c 0x61 0x62 0x20 ...>
$ file scanscope.icc
scanscope.icc: Microsoft color profile 2.4, type APPL, RGB/Lab-scnr device by LOGO, 141992 bytes, 15-10-2007 14:30:02
$ iccdump scanscope.icc | tail
  type     'desc'
  offset   141888
  size     103
TextDescription:
  ASCII data, length 13 chars:
    0x0000: ScanScope v1
  No Unicode data
  ScriptCode Data, Code 0x0, length 13 chars:
    0x0000: ScanScope v1
```

## Metadata

* https://github.com/imi-bigpicture/opentile/blob/main/opentile/formats/svs/svs_metadata.py

Metadata are extracted from TIFF ImageDescription (Tag 270). This tag contains a string with key-value pairs separated
by the pipe character "|". The key-value pairs are in the format "key = value". The following table lists some of the
keys that can be found in the ImageDescription tag, along with their descriptions and example values.

| Aperio Key   | opentile metadata         | Example Value              |
|:-------------|:--------------------------|:---------------------------|
| AppMag       | Magnification             | Eg. 20                     |
| MPP          | MPP                       | Eg. 0.2498                 |
| Title        | Label Text                | Eg. univ missouri 07.15.09 |
| ScanScope ID | Scanner Serial Number     | Eg. CPAPERIOCS             |
| ScannerType  | Scanner Model             | Eg. GT450                  |
| Header       | Scanner Software Versions | Eg. v12.4.7                |
| Date         | Acquisition DateTime      | Eg. 07/16/09               |
| Time         | Acquisition DateTime      | Eg. 18:15:06               |
| Time Zone    | Acquisition DateTime      | Eg. GMT-08:00              |

Example:

```
$ tiffinfo openslide.cs.cmu.edu/download/openslide-testdata/Aperio/JP2K-33003-1.svs | grep -A 1 ImageDescription
  ImageDescription: Aperio Image Library v10.0.50
16000x17597 [0,100 15374x17497] (256x256) J2K/YUV16 Q=70|AppMag = 40|StripeWidth = 1000|ScanScope ID = SS1283|Filename = 6797|Title = univ missouri 07.15.09|Date = 07/16/09|Time = 18:15:06|User = 93d70f65-3b32-4072-ba6a-bd6785a781be|MPP = 0.2498|Left = 39.010742|Top = 14.299895|LineCameraSkew = -0.003035|LineAreaXOffset = 0.000000|LineAreaYOffset = 0.000000|Focus Offset = -0.001000|DSR ID = homer|ImageID = 6797|OriginalWidth = 16000|Originalheight = 17597|Filtered = 3|ICC Profile = ScanScope v1
```

## References

* https://openslide.org/formats/aperio/