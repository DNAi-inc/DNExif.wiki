# Advanced Features

DNExif provides advanced features for sophisticated metadata management workflows.

## Metadata Normalization

### Overview

Metadata normalization resolves conflicts between multiple metadata sources, chooses the best timestamps, and unifies date fields across different metadata groups.

### Basic Usage

```python
from dnexif import normalize_metadata, PriorityConfig

metadata = {...}  # Your metadata dictionary
normalized = normalize_metadata(metadata, unify_dates=True)
```

### Priority Configuration

```python
from dnexif import PriorityConfig, normalize_metadata

# Create custom priority configuration
config = PriorityConfig()

# Normalize with custom config
normalized = normalize_metadata(metadata, config=config)
```

### Choosing Best Timestamps

```python
from dnexif import choose_best_timestamps

metadata = {...}
best_timestamps = choose_best_timestamps(metadata)
```

### Unifying Date Fields

```python
from dnexif import unify_date_fields

metadata = {...}
unified = unify_date_fields(metadata)
```

## Privacy & Metadata Stripping

### Overview

DNExif provides comprehensive privacy-focused metadata stripping with configurable presets and PII detection.

### Privacy Presets

```python
from dnexif import strip_metadata, PrivacyPreset

metadata = {...}

# MINIMAL - Remove only critical privacy tags
stripped_minimal = strip_metadata(metadata, config=PrivacyPreset.MINIMAL)

# STANDARD - Remove common privacy-sensitive tags
stripped_standard = strip_metadata(metadata, config=PrivacyPreset.STANDARD)

# STRICT - Remove all potentially identifying information
stripped_strict = strip_metadata(metadata, config=PrivacyPreset.STRICT)
```

### Custom Privacy Configuration

```python
from dnexif import PrivacyConfig, strip_metadata

# Create custom privacy configuration
config = PrivacyConfig(
    strip_gps=True,
    strip_camera_info=False,
    strip_software_info=True,
    strip_personal_info=True
)

stripped = strip_metadata(metadata, config=config)
```

### Group-Based Stripping

```python
from dnexif import strip_by_groups

metadata = {...}

# Strip entire metadata groups
stripped = strip_by_groups(metadata, ['GPS', 'XMP'])
```

### Tag-Based Stripping

```python
from dnexif import strip_by_tags

metadata = {...}

# Strip specific tags
tags_to_strip = ['EXIF:Make', 'EXIF:Model', 'EXIF:SerialNumber']
stripped = strip_by_tags(metadata, tags_to_strip)
```

### PII Detection

```python
from dnexif import PIIDetector

# Check if value contains PII
if PIIDetector.contains_pii("john.doe@example.com"):
    print("Contains PII")

# Detect PII tags in metadata
metadata = {...}
pii_tags = PIIDetector.detect_pii_tags(metadata)
print(f"Found PII in tags: {pii_tags}")
```

### Getting Stripped Count

```python
from dnexif import strip_metadata, PrivacyPreset, get_stripped_count

metadata = {...}
stripped = strip_metadata(metadata, config=PrivacyPreset.STRICT)
count = get_stripped_count(metadata, stripped)
print(f"Stripped {count} tags")
```

## Metadata Diffing

### Overview

Compare metadata between files or dictionaries to identify differences.

### Comparing Files

```python
from dnexif import diff_files

diff = diff_files('image1.jpg', 'image2.jpg')

print(f"Added tags: {diff.added_tags}")
print(f"Removed tags: {diff.removed_tags}")
print(f"Changed tags: {diff.changed_tags}")
print(f"Unchanged tags: {diff.unchanged_tags}")
```

### Comparing Metadata Dictionaries

```python
from dnexif import diff_metadata

meta1 = {...}
meta2 = {...}

diff = diff_metadata(meta1, meta2)
```

### Diff Result Structure

```python
from dnexif import diff_files, DiffResult

diff = diff_files('image1.jpg', 'image2.jpg')

# Access diff components
added = diff.added_tags      # Dict[str, Any] - Tags in file2 but not file1
removed = diff.removed_tags  # Dict[str, Any] - Tags in file1 but not file2
changed = diff.changed_tags  # Dict[str, MetadataDiff] - Tags with different values
unchanged = diff.unchanged_tags  # Dict[str, Any] - Tags with same values

# MetadataDiff structure
for tag_name, diff_info in changed.items():
    print(f"Tag: {tag_name}")
    print(f"  Old value: {diff_info.old_value}")
    print(f"  New value: {diff_info.new_value}")
    print(f"  Diff type: {diff_info.diff_type}")  # DiffType.ADDED, REMOVED, MODIFIED
```

### Formatting Diff Results

```python
from dnexif import diff_files, format_diff_result

diff = diff_files('image1.jpg', 'image2.jpg')

# Format as text
text_output = format_diff_result(diff, format='text')
print(text_output)

# Format as JSON
json_output = format_diff_result(diff, format='json')
print(json_output)
```

## Image Hash Calculation

### Overview

Calculate and embed image data hashes for integrity verification.

### Calculating Hash

```python
from dnexif import calculate_image_data_hash

hash_value = calculate_image_data_hash('image.jpg')
print(f"Image hash: {hash_value}")
```

### Adding Hash to Metadata

```python
from dnexif import add_image_data_hash_to_metadata

# Add hash to file metadata
add_image_data_hash_to_metadata('image.jpg')
```

### Using ImageHashCalculator Class

```python
from dnexif import ImageHashCalculator

calculator = ImageHashCalculator()

# Calculate hash
hash_value = calculator.calculate('image.jpg')

# Add hash to metadata
calculator.add_to_metadata('image.jpg')
```

### Verifying Image Integrity

```python
from dnexif import DNExif, calculate_image_data_hash

# Calculate current hash
current_hash = calculate_image_data_hash('image.jpg')

# Get stored hash from metadata
with DNExif('image.jpg') as exif:
    stored_hash = exif.get_tag('Composite:ImageDataHash')

if current_hash == stored_hash:
    print("Image integrity verified")
else:
    print("Image may have been modified")
```

## Batch Operations

### Batch Reading

```python
from dnexif import batch_read_metadata
from pathlib import Path

files = ['image1.jpg', 'image2.jpg', 'image3.jpg']
metadata = batch_read_metadata(files, skip_no_metadata=True)

for file_path, meta in metadata.items():
    print(f"{file_path}: {len(meta)} tags")
```

### Batch Writing

```python
from dnexif import batch_write_metadata

files = ['image1.jpg', 'image2.jpg']
updates = {
    'EXIF:Artist': 'John Doe',
    'EXIF:Copyright': '© 2025'
}

results = batch_write_metadata(files, updates, create_backup=True)

for file_path, success in results.items():
    print(f"{file_path}: {'Success' if success else 'Failed'}")
```

### Advanced Batch Processing

```python
from dnexif.advanced_features import AdvancedFeatures

def process_file(file_path):
    """Custom processing function."""
    with DNExif(file_path, read_only=False) as exif:
        # Your processing logic
        exif.set_tag('EXIF:Artist', 'Processed')
        exif.save()

files = ['image1.jpg', 'image2.jpg', 'image3.jpg']
results = AdvancedFeatures.batch_process(files, process_file)
```

## Geotagging

### Overview

Advanced geotagging features including GPS track log parsing and time-synchronized geotagging.

### Parsing GPS Track Logs

```python
from dnexif.geotagging import Geotagging, GPSPoint

# Parse GPX file
points = Geotagging.parse_gpx('track.gpx')
print(f"Found {len(points)} GPS points")

# Parse KML file
points = Geotagging.parse_kml('track.kml')

# Parse NMEA file
points = Geotagging.parse_nmea('track.nmea')
```

### Geotagging from Track Log

```python
from dnexif.geotagging import Geotagging
from datetime import timedelta

# Geotag image from GPS track
Geotagging.geotag_from_track(
    'image.jpg',
    'track.gpx',
    time_offset=timedelta(hours=1)  # Optional time offset
)
```

### GPS Point Operations

```python
from dnexif.geotagging import GPSPoint

point1 = GPSPoint(40.7128, -74.0060, datetime.now())
point2 = GPSPoint(40.7580, -73.9855, datetime.now())

# Calculate distance
distance = point1.distance_to(point2)
print(f"Distance: {distance:.2f} meters")
```

## Advanced Metadata Manipulation

### Tag Filtering with Patterns

```python
from dnexif.advanced_features import AdvancedFeatures

metadata = {...}

# Filter by include patterns
filtered = AdvancedFeatures.filter_tags(
    metadata,
    include_patterns=['EXIF:*', 'IPTC:*']
)

# Filter by exclude patterns
filtered = AdvancedFeatures.filter_tags(
    metadata,
    exclude_patterns=['XMP:*']
)
```

### Tag Copying with Filters

```python
from dnexif.advanced_features import AdvancedFeatures

# Copy all tags
result = AdvancedFeatures.copy_tags('source.jpg', 'target.jpg')

# Copy specific tags
result = AdvancedFeatures.copy_tags(
    'source.jpg',
    'target.jpg',
    tag_filter=['EXIF:Make', 'EXIF:Model']
)

# Copy specific metadata types
result = AdvancedFeatures.copy_tags(
    'source.jpg',
    'target.jpg',
    metadata_types=['EXIF', 'IPTC']
)
```

## Date Formatting

### Custom Date Formats

```python
from dnexif.date_formatter import DateFormatter
from datetime import datetime

formatter = DateFormatter()

# Format with custom format string
formatted = formatter.format(
    datetime.now(),
    "%Y-%m-%d %H:%M:%S"
)

# Parse date string
parsed = formatter.parse("2025-12-12 10:30:00", "%Y-%m-%d %H:%M:%S")
```

## Metadata Utilities

### Merging Metadata

```python
from dnexif import merge_metadata

meta1 = {'EXIF:Make': 'Canon'}
meta2 = {'IPTC:Keywords': 'test'}
meta3 = {'XMP:Title': 'Image'}

merged = merge_metadata(meta1, meta2, meta3)
```

### Filtering by Groups

```python
from dnexif import filter_metadata_by_groups

metadata = {
    'EXIF:Make': 'Canon',
    'IPTC:Keywords': 'test',
    'XMP:Title': 'Image'
}

# Include only EXIF
exif_only = filter_metadata_by_groups(metadata, ['EXIF'], include=True)

# Exclude XMP
no_xmp = filter_metadata_by_groups(metadata, ['XMP'], include=False)
```

### Getting Metadata Summary

```python
from dnexif import get_metadata_summary

metadata = {...}
summary = get_metadata_summary(metadata)

print(f"Total tags: {summary['total_tags']}")
print(f"Groups: {summary['groups']}")
```

## See Also

- [API Reference](API-Reference) - Complete API documentation
- [Examples](Examples) - More usage examples
- [CLI Commands](CLI-Commands) - Command-line interface
