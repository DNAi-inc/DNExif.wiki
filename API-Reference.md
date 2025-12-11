# API Reference

Complete Python API reference for DNExif.

## Core API - DNExif Class

### Initialization

```python
from dnexif import DNExif

# Basic usage
with DNExif('image.jpg') as exif:
    metadata = exif.get_all_metadata()

# With options
with DNExif('image.jpg', read_only=True, fast_mode=False) as exif:
    metadata = exif.get_all_metadata()
```

#### Parameters

- `file_path` (str or Path): Path to the image file
- `read_only` (bool, default=False): If True, file will not be modified
- `fast_mode` (bool, default=False): If True, skip some processing for faster execution
- `scan_for_xmp` (bool, default=False): If True, scan entire file for XMP packets
- `ignore_minor_errors` (bool, default=False): If True, ignore minor parsing errors
- `length` (int, optional): Maximum number of bytes to read from file for optimization

### Reading Metadata

#### `get_all_metadata(format_values=True) -> Dict[str, Any]`

Get all metadata from the file, including modified tags.

```python
with DNExif('image.jpg') as exif:
    metadata = exif.get_all_metadata()
    # Returns: {'EXIF:Make': 'Canon', 'EXIF:Model': 'EOS', ...}
```

**Parameters:**
- `format_values` (bool, default=True): If True, format values to standard format

**Returns:** Dictionary containing all metadata tags and values

#### `get_tag(tag_name: str, default: Any = None) -> Any`

Get a specific metadata tag value.

```python
with DNExif('image.jpg') as exif:
    make = exif.get_tag('EXIF:Make')
    model = exif.get_tag('EXIF:Model', default='Unknown')
```

**Parameters:**
- `tag_name` (str): Tag name (e.g., 'EXIF:Make', 'IPTC:Keywords')
- `default` (Any, optional): Default value if tag not found

**Returns:** Tag value or default if not found

#### `get_formatted_tag(tag_name: str, default: str = '') -> str`

Get a tag value as a formatted string.

```python
with DNExif('image.jpg') as exif:
    date = exif.get_formatted_tag('EXIF:DateTimeOriginal')
```

#### `get_tag_as_int(tag_name: str, default: int = 0) -> int`

Get a tag value as an integer.

```python
with DNExif('image.jpg') as exif:
    iso = exif.get_tag_as_int('EXIF:ISO', default=100)
```

#### `get_tag_as_float(tag_name: str, default: float = 0.0) -> float`

Get a tag value as a float.

```python
with DNExif('image.jpg') as exif:
    aperture = exif.get_tag_as_float('EXIF:FNumber', default=2.8)
```

#### `get_tag_as_date(tag_name: str, default: Optional[datetime] = None) -> Optional[datetime]`

Get a tag value as a datetime object.

```python
from datetime import datetime
with DNExif('image.jpg') as exif:
    date = exif.get_tag_as_date('EXIF:DateTimeOriginal')
```

### Writing Metadata

#### `set_tag(tag_name: str, value: Any) -> None`

Set a metadata tag value.

```python
with DNExif('image.jpg', read_only=False) as exif:
    exif.set_tag('EXIF:Artist', 'John Doe')
    exif.set_tag('EXIF:Copyright', '2025')
    exif.save()
```

**Parameters:**
- `tag_name` (str): Tag name to set
- `value` (Any): Value to set (string, number, list, etc.)

#### `save() -> None`

Save modified metadata to the file.

```python
with DNExif('image.jpg', read_only=False) as exif:
    exif.set_tag('EXIF:Artist', 'John Doe')
    exif.save()  # Writes changes to file
```

**Note:** File must be opened with `read_only=False` to save changes.

### Metadata Queries

#### `has_tag(tag_name: str) -> bool`

Check if a tag exists in metadata.

```python
with DNExif('image.jpg') as exif:
    if exif.has_tag('EXIF:Make'):
        print("Has camera make")
```

#### `has_metadata_group(group: str) -> bool`

Check if metadata group exists.

```python
with DNExif('image.jpg') as exif:
    if exif.has_metadata_group('EXIF'):
        print("Has EXIF metadata")
```

#### `get_tag_names(group: Optional[str] = None) -> List[str]`

Get list of tag names, optionally filtered by group.

```python
with DNExif('image.jpg') as exif:
    exif_tags = exif.get_tag_names('EXIF')
    all_tags = exif.get_tag_names()
```

#### `search_tags(pattern: str, case_sensitive: bool = False) -> Dict[str, Any]`

Search for tags matching a pattern.

```python
with DNExif('image.jpg') as exif:
    date_tags = exif.search_tags('Date')
```

### Metadata Filtering

#### `filter_metadata_by_groups(groups: List[str], include: bool = True) -> Dict[str, Any]`

Filter metadata by group names.

```python
with DNExif('image.jpg') as exif:
    exif_only = exif.filter_metadata_by_groups(['EXIF'], include=True)
```

#### `filter_by_value(condition: Callable[[Any], bool], use_formatted_values: bool = False) -> Dict[str, Any]`

Filter metadata by value condition.

```python
with DNExif('image.jpg') as exif:
    # Get tags with non-empty values
    non_empty = exif.filter_by_value(lambda v: v is not None and v != '')
```

#### `get_tags_by_value(value: Any, case_sensitive: bool = True) -> Dict[str, Any]`

Get tags with specific value.

```python
with DNExif('image.jpg') as exif:
    canon_tags = exif.get_tags_by_value('Canon')
```

### Metadata Statistics

#### `get_metadata_summary(include_group_counts: bool = True) -> Dict[str, Any]`

Get summary statistics about metadata.

```python
with DNExif('image.jpg') as exif:
    summary = exif.get_metadata_summary()
    # Returns: {'total_tags': 50, 'groups': {'EXIF': 30, 'IPTC': 10, 'XMP': 10}}
```

#### `get_metadata_count() -> int`

Get total number of metadata tags.

```python
with DNExif('image.jpg') as exif:
    count = exif.get_metadata_count()
```

#### `get_metadata_count_by_group(group: str) -> int`

Get number of tags in specific group.

```python
with DNExif('image.jpg') as exif:
    exif_count = exif.get_metadata_count_by_group('EXIF')
```

#### `get_metadata_statistics() -> Dict[str, Any]`

Get detailed metadata statistics.

```python
with DNExif('image.jpg') as exif:
    stats = exif.get_metadata_statistics()
```

### Metadata Manipulation

#### `copy_metadata_from(source: Union['DNExif', Dict[str, Any]], tags: Optional[List[str]] = None, overwrite: bool = True) -> int`

Copy metadata from another DNExif instance or dictionary.

```python
with DNExif('source.jpg') as source:
    with DNExif('target.jpg', read_only=False) as target:
        count = target.copy_metadata_from(source)
        target.save()
```

#### `merge_metadata_from(source: Union['DNExif', Dict[str, Any]], tags: Optional[List[str]] = None, overwrite: bool = True) -> int`

Merge metadata from another source.

```python
with DNExif('image.jpg', read_only=False) as exif:
    exif.merge_metadata_from(other_metadata)
    exif.save()
```

#### `diff_with(other: Union['DNExif', Dict[str, Any]], ignore_tags: Optional[List[str]] = None, ignore_groups: Optional[List[str]] = None) -> DiffResult`

Compare metadata with another source.

```python
with DNExif('image1.jpg') as exif1:
    with DNExif('image2.jpg') as exif2:
        diff = exif1.diff_with(exif2)
        print(f"Added: {diff.added_tags}")
        print(f"Removed: {diff.removed_tags}")
        print(f"Changed: {diff.changed_tags}")
```

### Change Tracking

#### `get_modified_tags() -> Dict[str, Any]`

Get tags that have been modified but not saved.

```python
with DNExif('image.jpg', read_only=False) as exif:
    exif.set_tag('EXIF:Artist', 'John Doe')
    modified = exif.get_modified_tags()
```

#### `has_pending_changes() -> bool`

Check if there are unsaved changes.

```python
with DNExif('image.jpg', read_only=False) as exif:
    exif.set_tag('EXIF:Artist', 'John Doe')
    if exif.has_pending_changes():
        exif.save()
```

#### `clear_modified_tags() -> int`

Clear all modified tags without saving.

```python
with DNExif('image.jpg', read_only=False) as exif:
    exif.set_tag('EXIF:Artist', 'John Doe')
    cleared = exif.clear_modified_tags()  # Discards changes
```

### API Options

#### `set_option(option_name: str, value: Any) -> None`

Set an API option.

```python
with DNExif('image.jpg') as exif:
    exif.set_option('UndefTags', True)
    exif.set_option('WindowsLongPath', True)
```

#### `get_option(option_name: str, default: Any = None) -> Any`

Get an API option value.

```python
with DNExif('image.jpg') as exif:
    value = exif.get_option('UndefTags', False)
```

#### `available_options() -> Dict[str, Dict[str, Any]]`

Get all available options.

```python
with DNExif('image.jpg') as exif:
    options = exif.available_options()
```

### File Operations

#### `set_file_name(new_name: Union[str, Path]) -> None`

Rename the file.

```python
with DNExif('image.jpg', read_only=False) as exif:
    exif.set_file_name('renamed_image.jpg')
```

### Geolocation

#### `geolocate_city(city_name: str) -> Optional[Dict[str, Any]]`

Geolocate a city name to GPS coordinates.

```python
with DNExif('image.jpg') as exif:
    exif.set_option('GeolocAltNames', True)
    location = exif.geolocate_city('New York')
```

### Binary Block Extraction

#### `extract_binary_blocks(output_dir: Optional[Union[str, Path]] = None) -> Dict[str, Union[bytes, str]]`

Extract binary metadata blocks (thumbnails, previews, embedded data).

```python
with DNExif('image.jpg') as exif:
    exif.set_option('BlockExtract', True)
    blocks = exif.extract_binary_blocks(output_dir='./extracted')
```

#### `extract_embedded(output_dir: Optional[Union[str, Path]] = None) -> Dict[str, Union[str, bytes]]`

Extract embedded files, images, thumbnails, and previews.

```python
with DNExif('image.jpg') as exif:
    exif.set_option('ExtractEmbedded', True)
    embedded = exif.extract_embedded(output_dir='./embedded')
```

### Validation

#### `validate_tag_name(tag_name: str) -> bool`

Validate a tag name format.

```python
with DNExif('image.jpg') as exif:
    if exif.validate_tag_name('EXIF:Make'):
        exif.set_tag('EXIF:Make', 'Canon')
```

#### `is_tag_writable(tag_name: str) -> bool`

Check if a tag can be written.

```python
with DNExif('image.jpg') as exif:
    if exif.is_tag_writable('EXIF:Artist'):
        exif.set_tag('EXIF:Artist', 'John Doe')
```

#### `validate_metadata() -> List[str]`

Validate metadata and return list of errors.

```python
with DNExif('image.jpg') as exif:
    errors = exif.validate_metadata()
    if errors:
        print(f"Validation errors: {errors}")
```

## Metadata Utilities

### Batch Operations

#### `batch_read_metadata(file_paths, tags=None, skip_no_metadata=False) -> Dict[Path, Dict[str, Any]]`

Read metadata from multiple files in batch.

```python
from dnexif import batch_read_metadata

files = ['image1.jpg', 'image2.jpg', 'image3.jpg']
metadata = batch_read_metadata(files, skip_no_metadata=True)
```

#### `batch_write_metadata(file_paths, metadata_updates, create_backup=False) -> Dict[Path, bool]`

Write metadata to multiple files in batch.

```python
from dnexif import batch_write_metadata

files = ['image1.jpg', 'image2.jpg']
updates = {'EXIF:Artist': 'John Doe', 'EXIF:Copyright': '2025'}
results = batch_write_metadata(files, updates, create_backup=True)
```

### File Operations

#### `copy_metadata(source_file, target_file, tags=None, overwrite=True) -> bool`

Copy metadata from source file to target file.

```python
from dnexif import copy_metadata

success = copy_metadata('source.jpg', 'target.jpg')
# Or copy specific tags
success = copy_metadata('source.jpg', 'target.jpg', tags=['EXIF:Make', 'EXIF:Model'])
```

#### `has_metadata(file_path, quick_check=True) -> bool`

Quickly check if a file has metadata without fully parsing it.

```python
from dnexif import has_metadata

if has_metadata('image.jpg'):
    # Process file
    pass
```

### Metadata Manipulation

#### `filter_metadata_by_groups(metadata, groups, include=True) -> Dict[str, Any]`

Filter metadata by group names.

```python
from dnexif import filter_metadata_by_groups

metadata = {'EXIF:Make': 'Canon', 'IPTC:Keywords': 'test', 'XMP:Title': 'Image'}
filtered = filter_metadata_by_groups(metadata, ['EXIF'], include=True)
```

#### `merge_metadata(*metadata_dicts, priority=None) -> Dict[str, Any]`

Merge multiple metadata dictionaries.

```python
from dnexif import merge_metadata

meta1 = {'EXIF:Make': 'Canon'}
meta2 = {'IPTC:Keywords': 'test'}
merged = merge_metadata(meta1, meta2)
```

#### `get_metadata_summary(metadata, include_counts=True) -> Dict[str, Any]`

Get summary statistics about metadata.

```python
from dnexif import get_metadata_summary

metadata = {'EXIF:Make': 'Canon', 'EXIF:Model': 'EOS', 'IPTC:Keywords': 'test'}
summary = get_metadata_summary(metadata)
```

## Metadata Normalization

### `normalize_metadata(metadata, config=None, unify_dates=True) -> Dict[str, Any]`

Normalize metadata by resolving priorities and unifying date fields.

```python
from dnexif import normalize_metadata, PriorityConfig

metadata = {...}
normalized = normalize_metadata(metadata, unify_dates=True)
```

### `choose_best_timestamps(metadata) -> Dict[str, Any]`

Choose best timestamp values from metadata.

```python
from dnexif import choose_best_timestamps

metadata = {...}
timestamps = choose_best_timestamps(metadata)
```

### `unify_date_fields(metadata) -> Dict[str, Any]`

Unify date fields across different metadata groups.

```python
from dnexif import unify_date_fields

metadata = {...}
unified = unify_date_fields(metadata)
```

### `resolve_priority(metadata, config=None) -> Dict[str, Any]`

Resolve priority conflicts between metadata sources.

```python
from dnexif import resolve_priority, PriorityConfig

metadata = {...}
config = PriorityConfig()
resolved = resolve_priority(metadata, config)
```

## Metadata Stripping

### `strip_metadata(metadata, config=None) -> Dict[str, Any]`

Strip metadata based on privacy configuration.

```python
from dnexif import strip_metadata, PrivacyConfig, PrivacyPreset

# Use preset
stripped = strip_metadata(metadata, config=PrivacyPreset.STRICT)

# Custom config
config = PrivacyConfig(strip_gps=True, strip_camera_info=False)
stripped = strip_metadata(metadata, config=config)
```

### `strip_by_groups(metadata, groups) -> Dict[str, Any]`

Strip entire metadata groups.

```python
from dnexif import strip_by_groups

metadata = {...}
stripped = strip_by_groups(metadata, ['GPS', 'XMP'])
```

### `strip_by_tags(metadata, tags) -> Dict[str, Any]`

Strip specific tags.

```python
from dnexif import strip_by_tags

metadata = {...}
stripped = strip_by_tags(metadata, ['EXIF:Make', 'EXIF:Model'])
```

### `PIIDetector`

Detect personally identifiable information in metadata.

```python
from dnexif import PIIDetector

# Check if value contains PII
if PIIDetector.contains_pii("john.doe@example.com"):
    print("Contains PII")

# Detect PII tags in metadata
pii_tags = PIIDetector.detect_pii_tags(metadata)
```

### Privacy Presets

```python
from dnexif import PrivacyPreset

# Available presets:
# PrivacyPreset.MINIMAL - Remove only critical privacy tags
# PrivacyPreset.STANDARD - Remove common privacy-sensitive tags
# PrivacyPreset.STRICT - Remove all potentially identifying information
```

## Metadata Diffing

### `diff_metadata(metadata1, metadata2) -> DiffResult`

Compare two metadata dictionaries.

```python
from dnexif import diff_metadata

meta1 = {...}
meta2 = {...}
diff = diff_metadata(meta1, meta2)
print(diff.added_tags)  # Tags in meta2 but not in meta1
print(diff.removed_tags)  # Tags in meta1 but not in meta2
print(diff.changed_tags)  # Tags with different values
```

### `diff_files(file1, file2) -> DiffResult`

Compare metadata between two files.

```python
from dnexif import diff_files

diff = diff_files('image1.jpg', 'image2.jpg')
```

### `format_diff_result(diff_result, format='text') -> str`

Format diff result for display.

```python
from dnexif import format_diff_result

diff = diff_files('image1.jpg', 'image2.jpg')
formatted = format_diff_result(diff, format='text')
```

## Image Hash Calculation

### `calculate_image_data_hash(file_path) -> str`

Calculate hash of image data (excluding metadata).

```python
from dnexif import calculate_image_data_hash

hash_value = calculate_image_data_hash('image.jpg')
```

### `add_image_data_hash_to_metadata(file_path) -> None`

Add image data hash to file metadata.

```python
from dnexif import add_image_data_hash_to_metadata

add_image_data_hash_to_metadata('image.jpg')
```

### `ImageHashCalculator`

Class for calculating image hashes.

```python
from dnexif import ImageHashCalculator

calculator = ImageHashCalculator()
hash_value = calculator.calculate('image.jpg')
```

## Error Handling

### Exception Classes

```python
from dnexif import (
    DNExifError,
    MetadataReadError,
    MetadataWriteError,
    UnsupportedFormatError,
    InvalidTagError
)

try:
    with DNExif('image.jpg') as exif:
        metadata = exif.get_all_metadata()
except MetadataReadError as e:
    print(f"Error reading metadata: {e}")
except UnsupportedFormatError as e:
    print(f"Unsupported format: {e}")
```

## Advanced Features

### `AdvancedFeatures`

Advanced metadata manipulation features.

```python
from dnexif.advanced_features import AdvancedFeatures

# Copy tags between files
result = AdvancedFeatures.copy_tags('source.jpg', 'target.jpg')

# Batch process files
results = AdvancedFeatures.batch_process(files, operation_function)

# Filter tags by patterns
filtered = AdvancedFeatures.filter_tags(metadata, include_patterns=['EXIF:*'])
```

### `Geotagging`

Geotagging features.

```python
from dnexif.geotagging import Geotagging

# Parse GPX file
points = Geotagging.parse_gpx('track.gpx')

# Geotag image from GPS track
Geotagging.geotag_from_track('image.jpg', 'track.gpx')
```

### `DateFormatter`

Custom date formatting.

```python
from dnexif.date_formatter import DateFormatter

formatter = DateFormatter()
formatted = formatter.format(datetime.now(), "%Y-%m-%d %H:%M:%S")
```

## See Also

- [CLI Commands](CLI-Commands) - Command-line interface reference
- [Examples](Examples) - Usage examples
- [Advanced Features](Advanced-Features) - Advanced capabilities guide
