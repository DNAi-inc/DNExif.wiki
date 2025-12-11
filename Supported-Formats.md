# Supported Formats

DNExif supports **120+ file formats** across multiple categories. This page provides a comprehensive list of all supported formats.

## Image Formats

### Standard Image Formats
- **JPEG**: `.jpg`, `.jpeg`, `.jph`, `.jfif`, `.jpe` - Full read/write support
- **TIFF**: `.tif`, `.tiff` - Full read/write support
- **PNG**: `.png` - Full read/write support
- **BMP**: `.bmp` - Full read/write support
- **GIF**: `.gif` - Full read/write support
- **WebP**: `.webp` - Full read/write support
- **ICO**: `.ico`, `.cur` - Full read/write support
- **PCX**: `.pcx` - Read support
- **TGA**: `.tga` - Full read/write support

### Modern Image Formats
- **HEIC/HEIF**: `.heic`, `.heif` - Full read/write support
- **AVIF**: `.avif` - Read support
- **JPEG XL**: `.jxl` - Read support

### Graphics Formats
- **SVG**: `.svg` - Read support
- **PSD**: `.psd` - Full read/write support
- **XCF**: `.xcf` - Read support
- **MNG**: `.mng` - Read support
- **WBMP**: `.wbmp` - Read support
- **XBM**: `.xbm` - Read support
- **XPM**: `.xpm` - Read support
- **XWD**: `.xwd` - Read support
- **SGI**: `.sgi` - Read support
- **RAS**: `.ras` - Read support
- **WPG**: `.wpg` - Read support

### HDR Image Formats
- **PFM**: `.pfm` - Read support
- **HDR**: `.hdr` - Read support
- **EXR**: `.exr` - Read support

### Stereo Image Formats
- **JPS**: `.jps` - Read support

## RAW Formats

### Canon
- **CR2**: `.cr2` - Read/write support
- **CR3**: `.cr3` - Read/write support
- **CRW**: `.crw` - Read support

### Nikon
- **NEF**: `.nef` - Full read/write support
- **NRW**: `.nrw` - Full read/write support

### Sony
- **ARW**: `.arw` - Full read/write support
- **SRF**: `.srf` - Read support
- **SR2**: `.sr2` - Read support

### Fujifilm
- **RAF**: `.raf` - Full read/write support

### Olympus
- **ORF**: `.orf` - Full read/write support

### Panasonic
- **RW2**: `.rw2` - Full read/write support

### Pentax
- **PEF**: `.pef` - Full read/write support

### Sigma
- **X3F**: `.x3f` - Read support

### Kodak
- **DCR**: `.dcr` - Read support

### Leica
- **DNG**: `.dng` - Full read/write support

### Other RAW Formats
- **MRW**: `.mrw` - Read support (Minolta)
- **MDC**: `.mdc` - Read support
- **3FR**: `.3fr` - Read support (Hasselblad)
- **ERF**: `.erf` - Read support (Epson)
- **MEF**: `.mef` - Read support (Mamiya)
- **MOS**: `.mos` - Read support (Leaf)
- **GPR**: `.gpr` - Read support
- **KDC**: `.kdc` - Read support
- **ARI**: `.ari` - Read support
- **BAY**: `.bay` - Read support
- **DCS**: `.dcs` - Read support
- **DRF**: `.drf` - Read support
- **EIP**: `.eip` - Read support
- **FFF**: `.fff` - Read support
- **IIQ**: `.iiq` - Read support
- **RWL**: `.rwl` - Read support
- **HIF**: `.hif` - Read support
- **RAW**: `.raw` - Read support

## Video Formats

### Common Video Formats
- **MP4**: `.mp4` - Full read/write support
- **QuickTime**: `.mov` - Full read/write support
- **AVI**: `.avi` - Read support
- **MKV**: `.mkv` - Read support
- **WebM**: `.webm` - Read support
- **M4V**: `.m4v` - Read support

### Mobile Video Formats
- **3GP**: `.3gp` - Read support
- **3G2**: `.3g2` - Read support

### Other Video Formats
- **WTV**: `.wtv` - Read support
- **DVR-MS**: `.dvr-ms`, `.dvr_ms` - Read support

## Audio Formats

### Common Audio Formats
- **MP3**: `.mp3` - Read support
- **WAV**: `.wav` - Read support
- **FLAC**: `.flac` - Read support
- **AAC**: `.aac` - Read support
- **OGG**: `.ogg` - Read support
- **M4A**: `.m4a` - Read support
- **WMA**: `.wma` - Read support
- **Opus**: `.opus` - Read support
- **DSF**: `.dsf` - Read support

## Document Formats

- **PDF**: `.pdf` - Read support

## Medical Imaging Formats

- **DICOM**: `.dcm`, `.dicom`, `.DCM`, `.DICOM` - **Read and Write support**
  - **Extensive DICOM Support**: 5,200+ DICOM data elements from DICOM Standard PS3.6
  - Complete DICOM tag registry covering all standard groups
  - Private tag registry for manufacturer-specific tags (GE Medical Systems, Siemens, Philips, etc.)
  - Sequence (SQ) parsing for nested data structures
  - Big-endian and little-endian byte order support
  - All Value Representations (VR) supported
  - UID name registry and formatting
  - Binary block formatting and extraction
  - See [DICOM Support](DICOM-Support) for comprehensive documentation

## GPS and Location Formats

- **GPX**: `.gpx` - Read support
- **KML**: `.kml` - Read support

## Thermal Imaging Formats

- **FLIR SEQ**: `.seq` - Read support
- **InfiRay**: `.ijpeg` - Read support

## Astronomical Image Formats

- **XISF**: `.xisf` - Read support
- **FITS**: `.fts` - Read support

## Archive Formats

- **ZIP**: `.zip` - Read support
- **RAR**: `.rar` - Read support
- **7Z**: `.7z` - Read support

## Network Capture Formats

- **PCAP**: `.pcap`, `.cap` - Read support
- **PCAPNG**: `.pcapng` - Read support

## Windows Formats

- **EXE**: `.exe` - Read support
- **DLL**: `.dll` - Read support
- **LNK**: `.lnk` - Read support
- **URL**: `.url` - Read support
- **SYS**: `.sys` - Read support
- **OCX**: `.ocx` - Read support
- **DRV**: `.drv` - Read support
- **SCR**: `.scr` - Read support
- **CPL**: `.cpl` - Read support
- **TNEF**: `.tnef` - Read support
- **DAT**: `.dat` - Read support

## macOS Formats

- **DS_Store**: `.ds_store` - Read support
- **AppleDouble**: `.appledouble` - Read support

## Leica Formats

- **LIF**: `.lif` - Read support
- **LIFEXT**: `.lifext` - Read support

## Zeiss Formats

- **CZI**: `.czi` - Read support

## Font Formats

- **WOFF**: `.woff` - Read support
- **WOFF2**: `.woff2` - Read support

## Nikon Adjustment Formats

- **NKA**: `.nka` - Read support
- **NXD**: `.nxd` - Read support

## Medical/Scientific Formats

> **Note**: For comprehensive DICOM documentation, see the [DICOM Support](DICOM-Support) page.

- **MRC**: `.mrc` - Read support

## Preset Formats

- **ONP**: `.onp` - Read support

## Apple Formats

- **AAE**: `.aae` - Read support

## Metadata Sidecar Formats

- **XMP**: `.xmp` - Read/write support
- **EXIF**: `.exif` - Read support
- **IPTC**: `.iptc` - Read support

## Format Support Summary

### Read Support
- **Total Formats**: 120+ formats
- **Coverage**: Comprehensive metadata extraction from all supported formats

### Write Support
- **Full Write Support**: JPEG, TIFF, PNG, WebP, GIF, HEIC, BMP, SVG, PSD, ICO, TGA
- **RAW Write Support**: CR2, CR3, NEF, NRW, ARW, RAF, ORF, RW2, PEF, DNG, and more
- **Video Write Support**: MP4, QuickTime
- **Audio Write Support**: Limited
- **Other Formats**: Varies by format

## Format Detection

DNExif automatically detects file formats using:
- **Magic Numbers**: File signature detection
- **File Extensions**: Extension-based detection
- **MIME Type Detection**: Content-type identification

## See Also

- [Features](Features) - Feature overview
- [CLI Commands](CLI-Commands) - Command-line usage
- [API Reference](API-Reference) - Python API documentation
