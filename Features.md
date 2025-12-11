# Features Overview

DNExif provides comprehensive metadata management capabilities for 120+ file formats. This page documents all available features.

## Core Features

### Metadata Reading
- **EXIF Metadata**: Read EXIF data from JPEG, TIFF, RAW, and other formats
- **IPTC Metadata**: Support for IPTC IIM metadata standards
- **XMP Metadata**: XML-based metadata support with namespace parsing
- **DICOM Metadata**: Comprehensive medical imaging metadata support
  - **5,200+ DICOM Data Elements** from DICOM Standard PS3.6
  - Complete DICOM tag registry covering all standard groups
  - Private tag registry for manufacturer-specific tags (GE Medical Systems, Siemens, Philips, etc.)
  - Sequence (SQ) parsing for nested data structures
  - Big-endian and little-endian byte order support
  - All Value Representations (VR) supported
  - UID name registry and formatting
  - Binary block formatting and extraction
- **MakerNote Parsing**: Manufacturer-specific metadata extraction
  - Canon (CR2, CR3, CRW)
  - Nikon (NEF, NRW)
  - Sony (ARW, SRF, SR2)
  - Fujifilm (RAF)
  - Olympus (ORF)
  - Panasonic (RW2)
  - Pentax (PEF)
  - Samsung
  - And more

### Metadata Writing
- **EXIF Writing**: Write EXIF data to supported formats
- **IPTC Writing**: Write IPTC metadata segments
- **XMP Writing**: Write XMP packets and sidecar files
- **DICOM Writing**: Write DICOM metadata with full standard compliance
- **Format Support**: Full write support for JPEG, TIFF, PNG, WebP, GIF, HEIC, DICOM, and many RAW formats

### Format Detection
- **Magic Number Detection**: Automatic format detection via file signatures
- **MIME Type Detection**: Identify file types and MIME types
- **Extension Support**: 120+ file extensions supported
- **Format Detector Class**: Programmatic format detection API

### Specialized Metadata Formats
- **C2PA Support**: Content Provenance and Authenticity metadata (JUMBF format)
  - C2PA manifest parsing
  - CAI (Content Authenticity Initiative) metadata
  - CBOR format handling
  - Salt value extraction
- **AFCP**: Audio/Video File Content Profile metadata (JPEG APP2 segments)
- **AppleDouble**: macOS resource forks and extended attributes
- **APP6**: JPEG APP6 segment parsing
- **FlashPix**: FlashPix file format metadata
- **MPF**: Multi-Picture Format (burst mode, HDR multi-image)
- **DJI RJPEG**: DJI drone RAW format with flight telemetry
- **Metadata Standards**: JFIF, ICC Profiles, Photoshop IRB parsing

## Advanced Features

### Metadata Normalization
- **Conflict Resolution**: Resolve conflicts between multiple metadata sources
- **Timestamp Selection**: Choose best timestamps from multiple sources
- **Date Unification**: Unify date fields across different metadata groups
- **Priority Configuration**: Customizable priority rules for metadata sources

### Privacy & Security
- **Metadata Stripping**: Remove sensitive metadata with configurable presets
  - **MINIMAL**: Remove only critical privacy tags
  - **STANDARD**: Remove common privacy-sensitive tags
  - **STRICT**: Remove all potentially identifying information
- **PII Detection**: Automatically detect personally identifiable information
- **Group-Based Stripping**: Remove entire metadata groups (EXIF, IPTC, XMP, GPS)
- **Tag-Based Stripping**: Remove specific tags by name or pattern

### Metadata Comparison
- **Diff Operations**: Compare metadata between files
- **Detailed Diff Reports**: Generate comprehensive diff reports
- **Change Detection**: Identify added, removed, and modified tags
- **Diff Types**: Track different types of changes (added, removed, modified, unchanged)

### Image Hash Calculation
- **Integrity Verification**: Calculate image data hashes
- **Hash Embedding**: Embed hash values in metadata
- **Multiple Algorithms**: Support for various hash algorithms
- **Verification**: Verify image integrity using embedded hashes

### Batch Operations
- **Batch Reading**: Read metadata from multiple files efficiently
- **Batch Writing**: Write metadata to multiple files
- **Progress Tracking**: Monitor batch operation progress
- **Error Handling**: Robust error handling for batch operations

### Metadata Utilities
- **Copy Metadata**: Copy metadata between files
- **Merge Metadata**: Merge metadata from multiple sources
- **Filter Metadata**: Filter metadata by groups or tags
- **Metadata Summary**: Generate summary statistics
- **Metadata Checking**: Quick check if file has metadata

### Advanced Tag Operations
- **Tag Lister**: List all available tags, writable tags, tag names
  - List by group (EXIF, IPTC, XMP, GPS, IFD0, IFD1, MakerNote)
  - Tag ID to name mapping
  - MakerNote tag support
- **Tag Filter**: Advanced filtering capabilities
  - Regex-based tag filtering
  - Group-based filtering
  - Value-based conditional filtering
  - Dynamic tag creation
- **Tag Operations**: Tag redirection and copying
  - Copy tags between files (`-TAG1<-TAG2`)
  - Conditional copying (`-TAG1<+TAG2`)
  - Copy and delete source (`-TAG1<-TAG2@`)
  - Batch tag redirection
- **Tag Formatting**: Advanced value formatting
  - Standard value formatting
  - Tag-specific formatting
  - Context-aware formatting
  - Date/time normalization

## Geotagging Features

### GPS Operations
- **GPS Reading**: Extract GPS coordinates from metadata
- **GPS Writing**: Write GPS coordinates to images
- **Coordinate Formats**: Support for various coordinate formats (DMS, decimal, etc.)
- **Reverse Geocoding**: Convert GPS coordinates to location names
- **Map Links**: Generate map service links (Google Maps, Apple Maps, OpenStreetMap)

### Track Log Support
- **GPX Parsing**: Parse GPS track logs from GPX files
- **KML Parsing**: Parse GPS data from KML files
- **NMEA Parsing**: Parse NMEA GPS data
- **Time Synchronization**: Synchronize geotagging with image timestamps
- **Automatic Geotagging**: Geotag images from GPS track logs

### GPX/KML Generation
- **GPX Export**: Generate GPX files from image GPS data
- **KML Export**: Generate KML files from image GPS data
- **Waypoint Creation**: Create waypoints from image locations

## File Operations

### File Management
- **File Renaming**: Rename files while preserving metadata
- **Backup Creation**: Automatic backup creation before modifications
- **File Validation**: Validate file formats and metadata integrity
- **Symbolic Link Handling**: Support for symbolic links

### Binary Data Extraction
- **Thumbnail Extraction**: Extract embedded thumbnails
  - IFD1 thumbnail extraction
  - Preview image extraction
  - Embedded JPEG extraction from RAW files
  - Multiple format support (JPEG, uncompressed)
- **Preview Extraction**: Extract preview images
- **Embedded File Extraction**: Extract embedded files and data
- **Binary Block Extraction**: Extract raw binary metadata blocks
- **Thumbnail Extractor Class**: Programmatic thumbnail extraction API

## Output Formats

### Text Formats
- **Standard Output**: Human-readable metadata output
- **Short Format**: Tag names only
- **Very Short Format**: Minimal output
- **Tab-Separated**: Tab-delimited output
- **Table Format**: Formatted table output

### Structured Formats
- **JSON Output**: Metadata in JSON format
- **XML Output**: Metadata in XML format
- **CSV Output**: Metadata in CSV format
- **HTML Output**: Metadata in HTML format
- **PHP Array**: PHP array format

### Special Formats
- **Argument Format**: Format as command-line arguments
- **SVG Plot**: Generate SVG plot files
- **Binary Dump**: HTML-format binary dumps

## Processing Options

### Performance Options
- **Fast Mode**: Skip some processing for faster execution
- **Read-Only Mode**: Open files in read-only mode
- **Selective Scanning**: Scan only specific parts of files
- **XMP Scanning**: Scan entire file for XMP packets

### Filtering Options
- **Tag Filtering**: Include/exclude specific tags
- **Group Filtering**: Filter by metadata groups
- **Conditional Processing**: Process files based on conditions
- **Unknown Tags**: Extract unknown/binary tags

### Formatting Options
- **Date Formatting**: Custom date format strings
  - Standard format specifiers (%Y, %m, %d, %H, %M, %S, etc.)
  - ISO week number support
  - Time zone formatting
  - Date Formatter class for programmatic formatting
- **Coordinate Formatting**: Custom GPS coordinate formats
- **Value Formatting**: Control value representation
  - Standard value formatting
  - Tag-specific formatting
  - Context-aware formatting
  - Value Formatter module
- **Print Conversion**: Enable/disable automatic value conversion

## API Options

### Available Options
- **UndefTags**: Handle undefined tags in expressions
- **WindowsLongPath**: Support long paths on Windows
- **PrintCSV**: Optimize CSV output
- **GeolocAltNames**: Use alternate city names for geolocation
- **GeolocFeature**: Specify feature type for geolocation
- **GeolocMaxDist**: Filter geolocation by maximum distance
- **GeolocMinPop**: Filter geolocation by minimum population
- **BlockExtract**: Extract metadata blocks as binary
- **FilterW**: Filter tags when writing
- **NoPDFList**: Exclude PDF object tags
- **QuickTimePad**: Pad QuickTime atoms
- **QuickTimeHandler**: Control QuickTime handler type
- **SymLink**: Handle symbolic links
- **WindowsWideFile**: Wide character path normalization
- **ExtractEmbedded**: Extract embedded files and images

## Error Handling

### Exception Types
- **DNExifError**: Base exception for all errors
- **MetadataReadError**: Errors reading metadata
- **MetadataWriteError**: Errors writing metadata
- **UnsupportedFormatError**: Unsupported file format
- **InvalidTagError**: Invalid tag name or value

### Error Recovery
- **Minor Error Ignoring**: Ignore minor parsing errors
- **Error Reporting**: Detailed error messages
- **Validation**: Metadata validation and error reporting

## Developer Features

### Type Hints
- **Full Type Annotations**: Complete type hint support
- **IDE Integration**: Better IDE autocomplete and error detection

### Context Managers
- **Resource Management**: Automatic file handling
- **Exception Safety**: Proper cleanup on errors

### Extensibility
- **Custom Parsers**: Framework for custom format parsers
- **Plugin Support**: Extensible architecture
- **Tag Definitions**: Custom tag name mappings

## Format-Specific Features

### RAW Format Support
- **Sub-IFD Parsing**: Parse nested IFD structures
- **MakerNote Decoding**: Decode manufacturer-specific data
- **Preview Extraction**: Extract embedded previews
- **Thumbnail Extraction**: Extract RAW thumbnails

### Video Format Support
- **QuickTime Atoms**: Parse QuickTime metadata
- **MP4 Metadata**: Extract MP4 metadata
- **Track Information**: Video and audio track metadata
- **Duration Calculation**: Calculate video durations

### Audio Format Support
- **ID3 Tags**: Extract ID3 metadata
- **Vorbis Comments**: Parse OGG Vorbis comments
- **Audio Properties**: Extract audio properties

### Document Format Support
- **PDF Metadata**: Extract PDF document metadata

### DICOM (Medical Imaging) Support
- **Comprehensive DICOM Support**: Extensive medical imaging metadata capabilities
  - **5,200+ DICOM Data Elements**: Complete registry from DICOM Standard PS3.6
  - **Standard Tags**: All DICOM standard groups supported (File Meta Information, Identification, Patient, Study, Series, Image, Equipment, etc.)
  - **Private Tag Registry**: Manufacturer-specific private tags including:
    - GE Medical Systems private tags (groups 0009, 0011, 0019, 0021, 0023, 0025, 0027, 0029, 0043)
    - Support for other manufacturer private tags
  - **Sequence Parsing**: Full support for DICOM Sequence (SQ) data elements with nested structures
  - **Byte Order Support**: Both big-endian and little-endian DICOM files
  - **Value Representations**: All DICOM VR types supported (AE, AS, CS, DA, DS, DT, FL, FD, IS, LO, LT, OB, OD, OF, OL, OW, PN, SH, SL, SQ, SS, ST, TM, UI, UL, UN, US, UT, UV)
  - **UID Registry**: DICOM UID name registry for standardized UID identification
  - **Binary Data**: Binary block formatting and extraction capabilities
  - **De-identification Hooks**: Framework for DICOM de-identification workflows

## Utility Modules

### Core Utilities
- **Tag Lister**: List and enumerate all available tags
- **Tag Filter**: Advanced tag filtering with regex and conditions
- **Tag Operations**: Tag redirection, copying, and transformations
- **Thumbnail Extractor**: Extract thumbnails and preview images
- **Date Formatter**: Custom date formatting with standard specifiers
- **Value Formatter**: Format EXIF values to human-readable strings
- **Format Detector**: Detect file formats from signatures and extensions

### Specialized Parsers
- **C2PA Parser/Writer**: Content Provenance and Authenticity metadata
- **AFCP Parser**: Audio/Video File Content Profile
- **AppleDouble Parser**: macOS resource forks
- **APP6 Parser**: JPEG APP6 segments
- **FlashPix Parser**: FlashPix file format
- **MPF Parser**: Multi-Picture Format
- **DJI RJPEG Parser**: DJI drone RAW format
- **Metadata Standards**: JFIF, ICC, Photoshop IRB parsing

## See Also

- [CLI Commands](CLI-Commands) - Command-line interface reference
- [API Reference](API-Reference) - Python API documentation
- [Supported Formats](Supported-Formats) - Complete format list
- [Advanced Features](Advanced-Features) - Detailed advanced features guide
- [Advanced Utilities](Advanced-Utilities) - Tag operations, filtering, extraction utilities
- [Specialized Formats](Specialized-Formats) - C2PA, AFCP, FlashPix, and other specialized formats
