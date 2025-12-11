# Advanced Utilities

DNExif provides a comprehensive set of advanced utility modules for specialized metadata operations, tag management, filtering, and data extraction.

## Tag Lister (`tag_lister.py`)

The `TagLister` class provides functionality to list all available tags, writable tags, and tag names compatible with standard `-list`, `-listw`, and `-listx` options.

### Features

- **List All Tags**: List all available tags across all metadata groups
- **List Writable Tags**: List tags that can be written/modified
- **List by Group**: Filter tags by metadata group (EXIF, IPTC, XMP, GPS, IFD0, IFD1, MakerNote)
- **Tag Name Mapping**: Map tag IDs to tag names and vice versa
- **MakerNote Support**: Include manufacturer-specific MakerNote tags

### Usage

```python
from dnexif.tag_lister import TagLister

# List all EXIF tags
exif_tags = TagLister.list_all_tags(group='EXIF')

# List all IPTC tags
iptc_tags = TagLister.list_all_tags(group='IPTC')

# List all writable tags
writable_tags = TagLister.list_writable_tags()

# List tags by group
all_tags = TagLister.list_all_tags()  # All groups
```

### Methods

- `list_all_tags(group=None)`: List all available tags, optionally filtered by group
- `list_writable_tags(group=None)`: List writable tags, optionally filtered by group
- `get_tag_name(tag_id, group='EXIF')`: Get tag name from tag ID
- `get_tag_id(tag_name, group='EXIF')`: Get tag ID from tag name

## Tag Filter (`tag_filter.py`)

The `TagFilter` class provides advanced tag filtering capabilities including regex-based filtering, conditional operations, and tag creation.

### Features

- **Regex Filtering**: Filter tags using regular expressions
- **Group Filtering**: Filter by metadata groups (EXIF, IPTC, XMP, etc.)
- **Value Filtering**: Filter tags based on value conditions
- **Conditional Operations**: Apply conditional logic to tag filtering
- **Dynamic Tag Creation**: Create new tags based on filters

### Usage

```python
from dnexif.tag_filter import TagFilter

# Filter tags by regex pattern
filtered = TagFilter.filter_tags(metadata, pattern=r'EXIF:.*Date.*', include=True)

# Filter by group
exif_only = TagFilter.filter_by_group(metadata, groups=['EXIF'], include=True)

# Filter by value condition
non_empty = TagFilter.filter_by_value(metadata, condition=lambda v: v is not None and v != '')

# Conditional tag creation
TagFilter.create_conditional_tag(
    file_path='image.jpg',
    target_tag='EXIF:DateTimeOriginal',
    condition=lambda m: 'EXIF:CreateDate' in m,
    source_tag='EXIF:CreateDate'
)
```

### Methods

- `filter_tags(metadata, pattern, include=True)`: Filter tags by regex pattern
- `filter_by_group(metadata, groups, include=True)`: Filter tags by group names
- `filter_by_value(metadata, condition)`: Filter tags by value condition
- `create_conditional_tag(file_path, target_tag, condition, source_tag)`: Create tag conditionally

## Tag Operations (`tag_operations.py`)

The `TagOperations` class provides tag redirection, copying, and transformation capabilities compatible with standard tag redirection syntax.

### Features

- **Tag Redirection**: Copy tag values from source to target (`-TAG1<-TAG2`)
- **Conditional Copying**: Copy only if target doesn't exist (`-TAG1<+TAG2`)
- **Copy and Delete**: Copy value and delete source tag (`-TAG1<-TAG2@`)
- **Batch Redirection**: Redirect multiple tags at once

### Usage

```python
from dnexif.tag_operations import TagOperations

# Copy value from one tag to another
result = TagOperations.redirect_tag(
    file_path='image.jpg',
    target_tag='EXIF:DateTimeOriginal',
    source_tag='EXIF:CreateDate',
    delete_source=False
)

# Copy only if target doesn't exist
result = TagOperations.redirect_tag(
    file_path='image.jpg',
    target_tag='EXIF:DateTimeOriginal',
    source_tag='EXIF:CreateDate',
    only_if_missing=True
)

# Copy and delete source
result = TagOperations.redirect_tag(
    file_path='image.jpg',
    target_tag='EXIF:DateTimeOriginal',
    source_tag='EXIF:CreateDate',
    delete_source=True
)

# Batch redirect multiple tags
TagOperations.batch_redirect(file_path='image.jpg', redirects=[
    ('EXIF:DateTimeOriginal', 'EXIF:CreateDate'),
    ('IPTC:DateCreated', 'EXIF:CreateDate'),
])
```

### Methods

- `redirect_tag(file_path, target_tag, source_tag, delete_source=False, only_if_missing=False)`: Redirect (copy) tag value
- `batch_redirect(file_path, redirects)`: Redirect multiple tags at once

## Thumbnail Extractor (`thumbnail_extractor.py`)

The `ThumbnailExtractor` class extracts thumbnails and preview images from EXIF/TIFF files.

### Features

- **IFD1 Thumbnails**: Extract thumbnails from IFD1 (thumbnail IFD)
- **Preview Images**: Extract preview images from various tags
- **Embedded JPEG**: Extract embedded JPEG previews in RAW files
- **Multiple Formats**: Support for JPEG and uncompressed thumbnails

### Usage

```python
from dnexif.thumbnail_extractor import ThumbnailExtractor

# Extract thumbnail from file
extractor = ThumbnailExtractor(file_path='image.jpg')
thumbnail_data = extractor.extract_thumbnail()

if thumbnail_data:
    # Save thumbnail
    with open('thumbnail.jpg', 'wb') as f:
        f.write(thumbnail_data)

# Extract from file data
with open('image.jpg', 'rb') as f:
    file_data = f.read()
extractor = ThumbnailExtractor(file_data=file_data)
thumbnail = extractor.extract_thumbnail()
```

### Methods

- `extract_thumbnail()`: Extract thumbnail from file
- `extract_ifd1_thumbnail()`: Extract thumbnail from IFD1
- `extract_preview_image()`: Extract preview image from tags
- `extract_embedded_jpeg()`: Extract embedded JPEG from RAW files

## Date Formatter (`date_formatter.py`)

The `DateFormatter` class provides custom date formatting capabilities compatible with standard `-d` option.

### Features

- **Standard Format Specifiers**: Support for all standard date format specifiers
- **Custom Format Strings**: Create custom date format strings
- **Multiple Date Sources**: Format dates from various metadata sources
- **Time Zone Support**: Handle time zone offsets and formatting

### Format Specifiers

- `%Y` - 4-digit year
- `%y` - 2-digit year
- `%m` - Month (01-12)
- `%d` - Day (01-31)
- `%H` - Hour (00-23)
- `%M` - Minute (00-59)
- `%S` - Second (00-59)
- `%f` - Fractional seconds
- `%z` - Time zone offset
- `%:z` - Time zone offset with colon
- `%A` - Full weekday name
- `%a` - Abbreviated weekday name
- `%B` - Full month name
- `%b` - Abbreviated month name
- `%w` - Weekday number (0=Sunday)
- `%j` - Day of year (001-366)
- `%U` - Week number (00-53, Sunday first)
- `%W` - Week number (00-53, Monday first)
- `%V` - ISO week number (01-53)
- `%G` - ISO 4-digit year
- `%g` - ISO 2-digit year

### Usage

```python
from dnexif.date_formatter import DateFormatter
from datetime import datetime

# Format date with custom format string
date_value = datetime.now()
formatted = DateFormatter.format_date(date_value, '%Y:%m:%d %H:%M:%S')
# Output: "2025:12:12 14:30:45"

# Format date string
date_str = "2025-12-12 14:30:45"
formatted = DateFormatter.format_date(date_str, '%Y-%m-%d')
# Output: "2025-12-12"

# Format with time zone
formatted = DateFormatter.format_date(date_value, '%Y:%m:%d %H:%M:%S%z')
```

### Methods

- `format_date(date_value, format_string)`: Format a date value using format string

## Value Formatter (`value_formatter.py`)

The `value_formatter` module provides standard value formatting for all EXIF tags, converting raw EXIF values to human-readable strings.

### Features

- **Standard Formatting**: Format values to match standard output
- **Tag-Specific Formatting**: Format values based on tag type
- **Context-Aware**: Use context (Make, FileType) for better formatting
- **Date Normalization**: Normalize date/time fields from various formats
- **Byte Decoding**: Decode byte sequences to readable strings

### Usage

```python
from dnexif.value_formatter import format_exif_value

# Format EXIF tag value
value = format_exif_value('EXIF:Compression', 6)
# Output: "JPEG (old-style)"

# Format with context
context = {'Make': 'SONY', 'FileType': 'ARW'}
value = format_exif_value('EXIF:Make', 'SONY', context=context)

# Format date/time
value = format_exif_value('EXIF:DateTimeOriginal', b'2025:12:12 14:30:45')
# Output: "2025:12:12 14:30:45"
```

### Function

- `format_exif_value(tag_name, value, context=None)`: Format EXIF tag value to human-readable string

## Format Detector (`format_detector.py`)

The `FormatDetector` class detects file formats from file signatures (magic numbers) and extensions.

### Features

- **Magic Number Detection**: Detect formats from file signatures
- **Extension Mapping**: Map file extensions to formats
- **MIME Type Detection**: Identify MIME types
- **Comprehensive Format Support**: Support for 120+ formats

### Usage

```python
from dnexif.format_detector import FormatDetector

# Detect format from file path
format_name = FormatDetector.detect_format(file_path='image.jpg')
# Output: "JPEG"

# Detect from file data
with open('image.jpg', 'rb') as f:
    file_data = f.read(1024)  # Read first 1KB
format_name = FormatDetector.detect_format(file_data=file_data)
# Output: "JPEG"

# Get MIME type
mime_type = FormatDetector.get_mime_type('image.jpg')
# Output: "image/jpeg"
```

### Methods

- `detect_format(file_path=None, file_data=None)`: Detect file format
- `get_mime_type(file_path)`: Get MIME type for file
- `is_format(file_path, format_name)`: Check if file is specific format

## Advanced Features (`advanced_features.py`)

The `AdvancedFeatures` class provides advanced metadata manipulation features.

### Features

- **Tag Copying**: Copy metadata tags from one file to another
- **Batch Processing**: Process multiple files in batch
- **Advanced Filtering**: Filter tags with complex conditions
- **Metadata Transformation**: Transform metadata values

### Usage

```python
from dnexif.advanced_features import AdvancedFeatures

# Copy tags from source to target
result = AdvancedFeatures.copy_tags(
    source_file='source.jpg',
    target_file='target.jpg',
    tag_filter=['EXIF:Make', 'EXIF:Model'],
    metadata_types=['EXIF']
)

# Batch process files
results = AdvancedFeatures.batch_process(
    file_paths=['image1.jpg', 'image2.jpg', 'image3.jpg'],
    operation=lambda f: DNExif(f).get_all_metadata()
)
```

### Methods

- `copy_tags(source_file, target_file, tag_filter=None, metadata_types=None)`: Copy tags between files
- `batch_process(file_paths, operation, **kwargs)`: Process multiple files

## Integration Examples

### Complete Workflow

```python
from dnexif import DNExif
from dnexif.tag_filter import TagFilter
from dnexif.tag_operations import TagOperations
from dnexif.thumbnail_extractor import ThumbnailExtractor

# Read metadata
with DNExif('image.jpg') as exif:
    metadata = exif.get_all_metadata()
    
    # Filter EXIF date tags
    date_tags = TagFilter.filter_tags(metadata, pattern=r'EXIF:.*Date.*')
    
    # Redirect date tags
    TagOperations.redirect_tag(
        'image.jpg',
        'EXIF:DateTimeOriginal',
        'EXIF:CreateDate',
        only_if_missing=True
    )
    
    # Extract thumbnail
    extractor = ThumbnailExtractor(file_path='image.jpg')
    thumbnail = extractor.extract_thumbnail()
    if thumbnail:
        with open('thumb.jpg', 'wb') as f:
            f.write(thumbnail)
```

## See Also

- [API Reference](API-Reference) - Complete API documentation
- [Advanced Features](Advanced-Features) - Other advanced capabilities
- [CLI Commands](CLI-Commands) - Command-line usage
- [Examples](Examples) - Usage examples
