# Specialized Format Support

DNExif includes support for many specialized metadata formats and standards beyond the core EXIF, IPTC, XMP, and DICOM standards.

## C2PA (Coalition for Content Provenance and Authenticity)

C2PA uses JUMBF (JPEG Universal Metadata Box Format) to embed provenance metadata in various file formats including PNG, JPEG, TIFF, MP4, etc.

### Features

- **JUMBF Box Parsing**: Parse JUMBF (JPEG Universal Metadata Box Format) containers
- **C2PA Manifests**: Extract C2PA claim manifests
- **CAI Metadata**: Parse Content Authenticity Initiative metadata
- **CBOR Format**: Handle CBOR (Concise Binary Object Representation) data
- **Salt Values**: Extract cryptographic salt values for verification
- **Multiple Formats**: Support for PNG, JPEG, TIFF, MP4, and other formats

### Usage

```python
from dnexif.c2pa_parser import C2PAParser

# Parse C2PA metadata
parser = C2PAParser(file_path='image.jpg')
c2pa_metadata = parser.parse()

# Check for C2PA metadata
if c2pa_metadata.get('C2PA:HasC2PAMetadata'):
    print("C2PA metadata found")
    print(f"Manifests: {c2pa_metadata.get('C2PA:Manifests', [])}")

# Parse from file data
with open('image.jpg', 'rb') as f:
    file_data = f.read()
parser = C2PAParser(file_data=file_data)
metadata = parser.parse()
```

### C2PA Writer

```python
from dnexif.c2pa_writer import C2PAWriter

# Write C2PA metadata
writer = C2PAWriter(file_path='image.jpg')
writer.write_manifest(manifest_data)
```

## AFCP (Audio/Video File Content Profile)

AFCP metadata is typically embedded in JPEG APP2 segments for audio/video content profiles.

### Features

- **APP2 Segment Parsing**: Parse AFCP data from JPEG APP2 segments
- **Content Profiles**: Extract audio/video content profile information
- **Metadata Extraction**: Extract AFCP-specific metadata fields

### Usage

```python
from dnexif.afcp_parser import AFCPParser

# Parse AFCP metadata
parser = AFCPParser(file_path='image.jpg')
afcp_metadata = parser.parse()

# Check for AFCP data
if afcp_metadata:
    print("AFCP metadata found")
```

## AppleDouble Format

AppleDouble format is used on macOS to store resource forks and extended attributes.

### Features

- **Resource Fork Parsing**: Extract resource fork data
- **Extended Attributes**: Parse macOS extended attributes
- **Finder Info**: Extract Finder information
- **macOS Compatibility**: Full support for macOS file system metadata

### Usage

```python
from dnexif.appledouble_parser import AppleDoubleParser

# Parse AppleDouble file
parser = AppleDoubleParser(file_path='._image.jpg')
metadata = parser.parse()

# Extract resource fork
resource_fork = parser.extract_resource_fork()
```

## APP6 (JPEG APP6 Segment)

APP6 segments contain various metadata formats including EXIF, GPS, and other data.

### Features

- **APP6 Segment Parsing**: Parse JPEG APP6 segments
- **Multiple Formats**: Support for various APP6 metadata formats
- **GPS Data**: Extract GPS data from APP6 segments

### Usage

```python
from dnexif.app6_parser import APP6Parser

# Parse APP6 metadata
parser = APP6Parser(file_path='image.jpg')
app6_metadata = parser.parse()
```

## FlashPix Format

FlashPix is a file format developed by Kodak and Microsoft for storing digital images with embedded metadata.

### Features

- **FlashPix Parsing**: Parse FlashPix file format
- **Embedded Metadata**: Extract embedded FlashPix metadata
- **Image Properties**: Extract image properties and settings
- **Legacy Support**: Support for legacy FlashPix files

### Usage

```python
from dnexif.flashpix_parser import FlashPixParser

# Parse FlashPix file
parser = FlashPixParser(file_path='image.fpx')
metadata = parser.parse()

# Or parse from file data
with open('image.fpx', 'rb') as f:
    file_data = f.read()
parser = FlashPixParser(file_data=file_data)
metadata = parser.parse()
```

## MPF (Multi-Picture Format)

MPF (Multi-Picture Format) is used to store multiple images in a single file, commonly used in cameras with burst mode or HDR capabilities.

### Features

- **Multi-Image Support**: Parse multiple images from single file
- **Image Index**: Extract individual image indices
- **Burst Mode**: Support for burst mode images
- **HDR Support**: Handle HDR multi-image files

### Usage

```python
from dnexif.mpf_parser import MPFParser

# Parse MPF metadata
parser = MPFParser(file_path='image.jpg')
mpf_metadata = parser.parse()

# Get number of images
num_images = mpf_metadata.get('MPF:NumberOfImages', 1)
print(f"File contains {num_images} images")
```

## DJI RJPEG Format

DJI RJPEG is a specialized format used by DJI drones for storing RAW image data with embedded metadata.

### Features

- **DJI Metadata**: Extract DJI-specific metadata
- **Flight Data**: Extract flight information and telemetry
- **Camera Settings**: Extract camera settings and parameters
- **GPS Data**: Extract GPS coordinates from flight data

### Usage

```python
from dnexif.dji_rjpeg_parser import DJIRJPEGParser

# Parse DJI RJPEG file
parser = DJIRJPEGParser(file_path='image.jpg')
metadata = parser.parse()

# Extract flight data
flight_data = metadata.get('DJI:FlightData')
if flight_data:
    print(f"Altitude: {flight_data.get('Altitude')}")
    print(f"Speed: {flight_data.get('Speed')}")
```

## Metadata Standards (`metadata_standards.py`)

The `MetadataStandards` class provides parsing for various metadata standards embedded in files.

### Supported Standards

- **JFIF**: JPEG File Interchange Format metadata
- **ICC Profiles**: Color profile information
- **Photoshop IRB**: Photoshop Image Resource Blocks
- **FlashPix**: FlashPix metadata (via FlashPixParser)
- **AFCP**: Audio/Video File Content Profile (via AFCPParser)

### Usage

```python
from dnexif.metadata_standards import MetadataStandards

# Parse JFIF metadata
with open('image.jpg', 'rb') as f:
    file_data = f.read()
jfif_data = MetadataStandards.parse_jfif(file_data)

# Parse ICC profile
icc_data = MetadataStandards.parse_icc_profile(file_data)

# Parse Photoshop IRB
ps_irb_data = MetadataStandards.parse_photoshop_irb(file_data)
```

## Integration with Core API

All specialized formats are automatically parsed when using the main `DNExif` class:

```python
from dnexif import DNExif

# All specialized formats are automatically parsed
with DNExif('image.jpg') as exif:
    metadata = exif.get_all_metadata()
    
    # C2PA metadata (if present)
    if 'C2PA:HasC2PAMetadata' in metadata:
        print("C2PA metadata found")
    
    # AFCP metadata (if present)
    afcp_tags = [k for k in metadata.keys() if k.startswith('AFCP:')]
    
    # FlashPix metadata (if present)
    flashpix_tags = [k for k in metadata.keys() if k.startswith('FlashPix:')]
    
    # MPF metadata (if present)
    if 'MPF:NumberOfImages' in metadata:
        print(f"Multi-picture file with {metadata['MPF:NumberOfImages']} images")
```

## Format Detection

Specialized formats are automatically detected and parsed:

```python
from dnexif.format_detector import FormatDetector

# Detect format
format_name = FormatDetector.detect_format('image.jpg')

# Check for specialized formats
if FormatDetector.is_format('image.fpx', 'FlashPix'):
    print("FlashPix file detected")
```

## See Also

- [Supported Formats](Supported-Formats) - Complete format support list
- [API Reference](API-Reference) - Python API documentation
- [Advanced Features](Advanced-Features) - Advanced capabilities
- [Examples](Examples) - Usage examples
