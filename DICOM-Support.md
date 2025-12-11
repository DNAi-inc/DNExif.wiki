# DICOM Support

DNExif provides **extensive DICOM (Digital Imaging and Communications in Medicine) support** for medical imaging metadata management.

## Overview

DNExif includes comprehensive DICOM support with:
- **5,200+ DICOM Data Elements** from DICOM Standard PS3.6
- Complete DICOM tag registry
- Private tag support for manufacturer-specific tags
- Full sequence parsing
- Big-endian and little-endian support
- All Value Representations (VR) supported

## DICOM Standard Compliance

DNExif implements support for the **DICOM Standard PS3.6 - Registry of DICOM Data Elements**, providing comprehensive coverage of all standard DICOM tags.

### Standard DICOM Groups Supported

- **Group 0002**: File Meta Information
- **Group 0008**: Identification
- **Group 0010**: Patient
- **Group 0018**: Acquisition
- **Group 0020**: Relationship
- **Group 0028**: Image Presentation
- **Group 0040**: Procedure Step
- **Group 7FE0**: Pixel Data
- And all other standard DICOM groups

## Features

### Comprehensive Tag Registry

DNExif includes a complete registry of **5,200+ DICOM data elements**, each with:
- **Tag**: (Group, Element) tuple
- **Name**: Full descriptive name
- **Keyword**: Short keyword identifier
- **VR**: Value Representation (data type)
- **VM**: Value Multiplicity

### Private Tag Support

Support for manufacturer-specific private tags including:

#### GE Medical Systems
- Group 0009: GE private tags
- Group 0011: GEMS_PATI_01 tags
- Group 0019: GEMS_ACQU_01 tags
- Group 0021: GEMS_IMAG_01 tags
- Groups 0023, 0025, 0027, 0029, 0043: Additional GE private tags

#### Other Manufacturers
- Framework for additional manufacturer private tag support

### Sequence Parsing

Full support for DICOM Sequence (SQ) data elements:
- Nested data structure parsing
- Sequence item handling
- Recursive sequence traversal

### Byte Order Support

- **Big-endian**: Explicit VR, Implicit VR
- **Little-endian**: Explicit VR, Implicit VR
- Automatic detection and handling

### Value Representations

All DICOM Value Representations (VR) are supported:

- **AE**: Application Entity
- **AS**: Age String
- **CS**: Code String
- **DA**: Date
- **DS**: Decimal String
- **DT**: Date Time
- **FL**: Floating Point Single
- **FD**: Floating Point Double
- **IS**: Integer String
- **LO**: Long String
- **LT**: Long Text
- **OB**: Other Byte String
- **OD**: Other Double String
- **OF**: Other Float String
- **OL**: Other Long String
- **OW**: Other Word String
- **PN**: Person Name
- **SH**: Short String
- **SL**: Signed Long
- **SQ**: Sequence of Items
- **SS**: Signed Short
- **ST**: Short Text
- **TM**: Time
- **UI**: Unique Identifier
- **UL**: Unsigned Long
- **UN**: Unknown
- **US**: Unsigned Short
- **UT**: Unlimited Text
- **UV**: Unsigned Very Long

### UID Registry

DICOM UID name registry for standardized identification:
- SOP Class UID names
- Transfer Syntax UID names
- Implementation UID names
- Other standard UIDs

## Usage Examples

### Reading DICOM Metadata

```python
from dnexif import DNExif

# Read DICOM file
with DNExif('image.dcm') as exif:
    # Get all DICOM metadata
    metadata = exif.get_all_metadata()
    
    # Read specific DICOM tags
    patient_name = exif.get_tag('DICOM:PatientName')
    study_date = exif.get_tag('DICOM:StudyDate')
    modality = exif.get_tag('DICOM:Modality')
    manufacturer = exif.get_tag('DICOM:Manufacturer')
    
    print(f"Patient: {patient_name}")
    print(f"Study Date: {study_date}")
    print(f"Modality: {modality}")
    print(f"Manufacturer: {manufacturer}")
```

### Reading DICOM Sequences

```python
from dnexif import DNExif

with DNExif('image.dcm') as exif:
    # Read sequence data
    sequence_data = exif.get_tag('DICOM:SequenceTag')
    
    # Sequences are parsed and accessible
    if sequence_data:
        for item in sequence_data:
            # Access sequence item data
            pass
```

### Filtering DICOM Metadata

```python
from dnexif import DNExif

with DNExif('image.dcm') as exif:
    # Get only DICOM tags
    dicom_tags = exif.filter_metadata_by_groups(['DICOM'], include=True)
    
    # Get patient information
    patient_tags = exif.search_tags('Patient')
    
    # Get study information
    study_tags = exif.search_tags('Study')
```

### Writing DICOM Metadata

```python
from dnexif import DNExif

with DNExif('image.dcm', read_only=False) as exif:
    # Write DICOM tags
    exif.set_tag('DICOM:PatientName', 'Doe^John')
    exif.set_tag('DICOM:StudyDescription', 'CT Scan')
    exif.set_tag('DICOM:SeriesDescription', 'Head')
    
    exif.save()
```

## DICOM Data Elements

### Common DICOM Tags

#### Patient Information
- `DICOM:PatientName` - Patient's name
- `DICOM:PatientID` - Patient identifier
- `DICOM:PatientBirthDate` - Patient's birth date
- `DICOM:PatientSex` - Patient's sex
- `DICOM:PatientAge` - Patient's age

#### Study Information
- `DICOM:StudyDate` - Study date
- `DICOM:StudyTime` - Study time
- `DICOM:StudyDescription` - Study description
- `DICOM:StudyInstanceUID` - Study instance UID
- `DICOM:AccessionNumber` - Accession number

#### Series Information
- `DICOM:SeriesDate` - Series date
- `DICOM:SeriesTime` - Series time
- `DICOM:SeriesDescription` - Series description
- `DICOM:SeriesInstanceUID` - Series instance UID
- `DICOM:SeriesNumber` - Series number

#### Image Information
- `DICOM:InstanceNumber` - Instance number
- `DICOM:SOPInstanceUID` - SOP instance UID
- `DICOM:ImageType` - Image type
- `DICOM:Modality` - Modality (CT, MR, US, etc.)

#### Equipment Information
- `DICOM:Manufacturer` - Equipment manufacturer
- `DICOM:ManufacturerModelName` - Equipment model
- `DICOM:DeviceSerialNumber` - Device serial number
- `DICOM:SoftwareVersions` - Software versions

#### Acquisition Parameters
- `DICOM:SliceThickness` - Slice thickness
- `DICOM:KVP` - Kilovoltage peak
- `DICOM:ExposureTime` - Exposure time
- `DICOM:XRayTubeCurrent` - X-ray tube current
- `DICOM:ImagePositionPatient` - Image position
- `DICOM:ImageOrientationPatient` - Image orientation

## Private Tags

### GE Medical Systems Private Tags

DNExif includes extensive support for GE Medical Systems private tags:

```python
from dnexif import DNExif

with DNExif('ge_image.dcm') as exif:
    # GE private tags
    suite_id = exif.get_tag('DICOM:SuiteID')
    product_id = exif.get_tag('DICOM:ProductID')
    software_version = exif.get_tag('DICOM:SoftwareVersion')
```

### Accessing Private Tags

Private tags are accessible using their keyword names when available:

```python
from dnexif import DNExif

with DNExif('image.dcm') as exif:
    # Search for private tags
    ge_tags = exif.search_tags('GE')
    
    # Access by group:element format if needed
    private_tag = exif.get_tag('DICOM:0019,1002')  # Group 0019, Element 1002
```

## CLI Usage

### Reading DICOM Files

```bash
# Read all DICOM metadata
dnexif image.dcm

# Read specific DICOM tags
dnexif -DICOM:PatientName -DICOM:StudyDate image.dcm

# Read all patient information
dnexif -DICOM:Patient* image.dcm

# Read all study information
dnexif -DICOM:Study* image.dcm

# Output as JSON
dnexif -j image.dcm

# Output as XML
dnexif -X image.dcm
```

### Writing DICOM Metadata

```bash
# Write DICOM tags
dnexif -DICOM:PatientName="Doe^John" -DICOM:StudyDescription="CT Scan" image.dcm

# Write to new file
dnexif -DICOM:PatientName="Doe^John" image.dcm -o output.dcm
```

## Technical Details

### Implementation

DNExif's DICOM support is implemented across multiple modules:

- **`dicom_parser.py`**: Main DICOM parsing engine
- **`dicom_data_elements.py`**: Complete DICOM data element registry (5,200+ elements)
- **`dicom_writer.py`**: DICOM metadata writing support

### Code Statistics

- **8,721+ lines of code** dedicated to DICOM support
- **5,200+ DICOM data elements** defined
- **Comprehensive private tag registry**
- **Full sequence parsing support**

### Standards Compliance

- **DICOM Standard PS3.6**: Registry of DICOM Data Elements
- **DICOM Standard PS3.10**: Media Storage and File Format
- Support for both Explicit VR and Implicit VR transfer syntaxes
- Big-endian and little-endian byte order support

## Use Cases

### Medical Image Analysis

```python
from dnexif import DNExif, batch_read_metadata

# Process DICOM study
dicom_files = ['image1.dcm', 'image2.dcm', 'image3.dcm']
metadata = batch_read_metadata(dicom_files)

# Extract study information
for file_path, meta in metadata.items():
    study_uid = meta.get('DICOM:StudyInstanceUID')
    series_uid = meta.get('DICOM:SeriesInstanceUID')
    modality = meta.get('DICOM:Modality')
    print(f"{file_path}: {modality} - Study: {study_uid}")
```

### DICOM De-identification

```python
from dnexif import DNExif, strip_metadata, PrivacyPreset

# Remove patient identifying information
with DNExif('image.dcm', read_only=False) as exif:
    metadata = exif.get_all_metadata()
    
    # Strip patient information
    tags_to_remove = [
        'DICOM:PatientName',
        'DICOM:PatientID',
        'DICOM:PatientBirthDate',
        'DICOM:PatientAddress'
    ]
    
    for tag in tags_to_remove:
        if exif.has_tag(tag):
            exif.set_tag(tag, None)
    
    exif.save()
```

### DICOM Metadata Analysis

```python
from dnexif import DNExif

with DNExif('image.dcm') as exif:
    # Get metadata summary
    summary = exif.get_metadata_summary()
    
    # Get DICOM-specific statistics
    dicom_tags = exif.filter_metadata_by_groups(['DICOM'], include=True)
    
    print(f"Total DICOM tags: {len(dicom_tags)}")
    print(f"Patient tags: {len([t for t in dicom_tags.keys() if 'Patient' in t])}")
    print(f"Study tags: {len([t for t in dicom_tags.keys() if 'Study' in t])}")
```

## See Also

- [API Reference](API-Reference) - Python API for DICOM operations
- [CLI Commands](CLI-Commands) - Command-line DICOM operations
- [Supported Formats](Supported-Formats) - Format support information
- [Examples](Examples) - DICOM usage examples
