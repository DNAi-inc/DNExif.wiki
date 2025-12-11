# DNExif Wiki

Welcome to the DNExif documentation wiki! This wiki provides comprehensive documentation for DNExif, a powerful **100% pure Python** metadata manager for reading and writing metadata from image files.

## Quick Links

- **[Features Overview](Features)** - Complete list of all features
- **[CLI Commands](CLI-Commands)** - Command-line interface reference
- **[API Reference](API-Reference)** - Python API documentation
- **[Supported Formats](Supported-Formats)** - Complete format support list
- **[Usage Examples](Examples)** - Code examples and tutorials
- **[Advanced Features](Advanced-Features)** - Advanced capabilities guide
- **[Advanced Utilities](Advanced-Utilities)** - Tag operations, filtering, extraction utilities
- **[Specialized Formats](Specialized-Formats)** - C2PA, AFCP, FlashPix, and other specialized formats
- **[DICOM Support](DICOM-Support)** - Comprehensive medical imaging metadata guide

## What is DNExif?

DNExif is a complete native Python implementation with **NO external dependencies**. All metadata parsing is done by directly reading binary file structures in pure Python.

### Key Highlights

- ✅ **100% Pure Python** - No external dependencies
- ✅ **120+ File Formats** - Images, RAW, video, audio, documents, and more
- ✅ **Multiple Metadata Standards** - EXIF, IPTC, XMP, and **DICOM** (5,200+ medical imaging data elements)
- ✅ **Advanced Features** - Normalization, stripping, diffing, batch operations
- ✅ **Privacy-Focused** - PII detection and metadata stripping
- ✅ **Comprehensive CLI** - Full command-line interface
- ✅ **Clean API** - Simple, intuitive Python API

## Installation

DNExif is available directly from GitHub. Install using pip:

```bash
pip install git+https://github.com/DNAi-inc/dnexif.git
```

Or clone the repository and install:

```bash
git clone https://github.com/DNAi-inc/dnexif.git
cd dnexif
pip install .
```

## Quick Start

### Python API

```python
from dnexif import DNExif

# Read metadata from an image
with DNExif('image.jpg') as exif:
    # Get all metadata
    metadata = exif.get_all_metadata()
    
    # Get specific tag
    camera = exif.get_tag('EXIF:Make')
    
    # Write metadata
    exif.set_tag('EXIF:Artist', 'Your Name')
    exif.save()
```

### Command Line

```bash
# Read all metadata
dnexif image.jpg

# Read specific tag
dnexif -EXIF:Make image.jpg

# Write metadata
dnexif -EXIF:Artist="Your Name" image.jpg
```

## Documentation Structure

### Core Documentation
- **[Features](Features)** - Complete feature list and capabilities
- **[API Reference](API-Reference)** - Detailed Python API documentation
- **[CLI Commands](CLI-Commands)** - All command-line options and usage

### Format Support
- **[Supported Formats](Supported-Formats)** - Complete list of 120+ supported formats

### Advanced Topics
- **[Advanced Features](Advanced-Features)** - Normalization, stripping, diffing, etc.
- **[Geotagging](Geotagging)** - GPS and geotagging features
- **[Examples](Examples)** - Code examples and tutorials

## License

DNExif is dual-licensed:
- **DNAi Free License v1.1** - For non-commercial use
- **DNAi Commercial License v1.1** - For commercial use

See the LICENSE files in the project root for details.

## Contributing

Contributions are welcome! Please see the [Contributing Guide](../CONTRIBUTING.md) for details.

## Support

For issues, questions, or feature requests, please use the project's issue tracker.

---

**Copyright © 2025 DNAi inc.** All rights reserved.
