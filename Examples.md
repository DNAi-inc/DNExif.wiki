# Usage Examples

Practical examples demonstrating DNExif capabilities.

## Basic Examples

### Reading Metadata

```python
from dnexif import DNExif

# Read all metadata
with DNExif('image.jpg') as exif:
    metadata = exif.get_all_metadata()
    print(metadata)

# Read specific tags
with DNExif('image.jpg') as exif:
    make = exif.get_tag('EXIF:Make')
    model = exif.get_tag('EXIF:Model')
    date = exif.get_tag('EXIF:DateTimeOriginal')
    print(f"Camera: {make} {model}")
    print(f"Date: {date}")
```

### Writing Metadata

```python
from dnexif import DNExif

# Write metadata
with DNExif('image.jpg', read_only=False) as exif:
    exif.set_tag('EXIF:Artist', 'John Doe')
    exif.set_tag('EXIF:Copyright', '© 2025 John Doe')
    exif.set_tag('IPTC:Keywords', 'nature, landscape, sunset')
    exif.save()
```

### Copying Metadata

```python
from dnexif import copy_metadata

# Copy all metadata
copy_metadata('source.jpg', 'target.jpg')

# Copy specific tags
copy_metadata('source.jpg', 'target.jpg', tags=['EXIF:Make', 'EXIF:Model'])
```

## Advanced Examples

### Metadata Normalization

```python
from dnexif import DNExif, normalize_metadata, PriorityConfig

with DNExif('image.jpg') as exif:
    metadata = exif.get_all_metadata()
    
    # Normalize metadata
    config = PriorityConfig()
    normalized = normalize_metadata(metadata, config=config, unify_dates=True)
    
    print("Normalized metadata:")
    for tag, value in normalized.items():
        print(f"{tag}: {value}")
```

### Privacy Stripping

```python
from dnexif import DNExif, strip_metadata, PrivacyPreset

# Strip privacy-sensitive metadata
with DNExif('image.jpg', read_only=False) as exif:
    metadata = exif.get_all_metadata()
    
    # Use strict preset
    stripped = strip_metadata(metadata, config=PrivacyPreset.STRICT)
    
    # Apply stripped metadata
    for tag in list(exif.get_all_metadata().keys()):
        if tag not in stripped:
            exif.set_tag(tag, None)
    exif.save()
```

### Metadata Comparison

```python
from dnexif import diff_files, format_diff_result

# Compare two files
diff = diff_files('image1.jpg', 'image2.jpg')

print(f"Added tags: {len(diff.added_tags)}")
print(f"Removed tags: {len(diff.removed_tags)}")
print(f"Changed tags: {len(diff.changed_tags)}")

# Format diff result
formatted = format_diff_result(diff, format='text')
print(formatted)
```

### Batch Processing

```python
from dnexif import batch_read_metadata, batch_write_metadata
from pathlib import Path

# Read metadata from multiple files
files = ['image1.jpg', 'image2.jpg', 'image3.jpg']
all_metadata = batch_read_metadata(files)

for file_path, metadata in all_metadata.items():
    print(f"{file_path}: {len(metadata)} tags")

# Write metadata to multiple files
updates = {
    'EXIF:Artist': 'John Doe',
    'EXIF:Copyright': '© 2025'
}
results = batch_write_metadata(files, updates, create_backup=True)

for file_path, success in results.items():
    print(f"{file_path}: {'Success' if success else 'Failed'}")
```

### Image Hash Calculation

```python
from dnexif import calculate_image_data_hash, add_image_data_hash_to_metadata

# Calculate hash
hash_value = calculate_image_data_hash('image.jpg')
print(f"Image hash: {hash_value}")

# Add hash to metadata
add_image_data_hash_to_metadata('image.jpg')
```

### Geotagging

```python
from dnexif.geotagging import Geotagging

# Parse GPX track log
points = Geotagging.parse_gpx('track.gpx')
print(f"Found {len(points)} GPS points")

# Geotag image from track
Geotagging.geotag_from_track('image.jpg', 'track.gpx', time_offset=timedelta(hours=1))
```

### Filtering Metadata

```python
from dnexif import DNExif

with DNExif('image.jpg') as exif:
    # Get only EXIF tags
    exif_tags = exif.filter_metadata_by_groups(['EXIF'], include=True)
    
    # Search for date-related tags
    date_tags = exif.search_tags('Date')
    
    # Get tags with specific value
    canon_tags = exif.get_tags_by_value('Canon')
```

### Custom Date Formatting

```python
from dnexif import DNExif
from dnexif.date_formatter import DateFormatter

with DNExif('image.jpg') as exif:
    date = exif.get_tag_as_date('EXIF:DateTimeOriginal')
    
    # Format date
    formatter = DateFormatter()
    formatted = formatter.format(date, "%Y-%m-%d %H:%M:%S")
    print(formatted)
```

## Real-World Use Cases

### Photo Organization Script

```python
from dnexif import DNExif, batch_read_metadata
from pathlib import Path
from datetime import datetime

def organize_photos_by_date(directory):
    """Organize photos by date taken."""
    files = list(Path(directory).glob('*.jpg'))
    metadata = batch_read_metadata(files)
    
    for file_path, meta in metadata.items():
        date_tag = meta.get('EXIF:DateTimeOriginal') or meta.get('EXIF:CreateDate')
        if date_tag:
            try:
                date = datetime.strptime(str(date_tag), '%Y:%m:%d %H:%M:%S')
                year_month = date.strftime('%Y-%m')
                new_dir = Path(directory) / year_month
                new_dir.mkdir(exist_ok=True)
                file_path.rename(new_dir / file_path.name)
            except:
                pass

organize_photos_by_date('/path/to/photos')
```

### Metadata Backup Script

```python
from dnexif import DNExif, batch_read_metadata
import json
from pathlib import Path

def backup_metadata(directory, output_file):
    """Backup all metadata from directory."""
    files = list(Path(directory).rglob('*.jpg'))
    all_metadata = batch_read_metadata(files)
    
    # Convert Path objects to strings for JSON
    backup = {str(k): v for k, v in all_metadata.items()}
    
    with open(output_file, 'w') as f:
        json.dump(backup, f, indent=2, default=str)
    
    print(f"Backed up metadata from {len(files)} files")

backup_metadata('/path/to/photos', 'metadata_backup.json')
```

### Privacy Cleanup Script

```python
from dnexif import DNExif, strip_metadata, PrivacyPreset
from pathlib import Path

def cleanup_privacy(directory):
    """Remove privacy-sensitive metadata from all images."""
    files = list(Path(directory).rglob('*.jpg'))
    
    for file_path in files:
        try:
            with DNExif(file_path, read_only=False) as exif:
                metadata = exif.get_all_metadata()
                stripped = strip_metadata(metadata, config=PrivacyPreset.STRICT)
                
                # Remove tags not in stripped metadata
                for tag in list(metadata.keys()):
                    if tag not in stripped:
                        exif.set_tag(tag, None)
                
                exif.save()
                print(f"Cleaned {file_path}")
        except Exception as e:
            print(f"Error processing {file_path}: {e}")

cleanup_privacy('/path/to/photos')
```

### GPS Track Generator

```python
from dnexif import DNExif, batch_read_metadata
from pathlib import Path

def generate_gps_track(image_directory, output_gpx):
    """Generate GPX track from geotagged images."""
    files = list(Path(image_directory).glob('*.jpg'))
    metadata = batch_read_metadata(files)
    
    waypoints = []
    for file_path, meta in metadata.items():
        if 'GPS:GPSLatitude' in meta and 'GPS:GPSLongitude' in meta:
            waypoints.append({
                'file': str(file_path),
                'lat': meta['GPS:GPSLatitude'],
                'lon': meta['GPS:GPSLongitude']
            })
    
    # Generate GPX file
    gpx_content = """<?xml version="1.0"?>
<gpx version="1.1">
  <trk>
    <trkseg>
"""
    for wp in waypoints:
        gpx_content += f'      <trkpt lat="{wp["lat"]}" lon="{wp["lon"]}"/>\n'
    
    gpx_content += """    </trkseg>
  </trk>
</gpx>"""
    
    with open(output_gpx, 'w') as f:
        f.write(gpx_content)
    
    print(f"Generated GPX with {len(waypoints)} waypoints")

generate_gps_track('/path/to/photos', 'track.gpx')
```

### Metadata Validation Script

```python
from dnexif import DNExif, batch_read_metadata
from pathlib import Path

def validate_metadata(directory):
    """Validate metadata in all images."""
    files = list(Path(directory).glob('*.jpg'))
    metadata = batch_read_metadata(files)
    
    for file_path, meta in metadata.items():
        try:
            with DNExif(file_path) as exif:
                errors = exif.validate_metadata()
                if errors:
                    print(f"{file_path}: {len(errors)} errors")
                    for error in errors:
                        print(f"  - {error}")
        except Exception as e:
            print(f"{file_path}: Exception - {e}")

validate_metadata('/path/to/photos')
```

### Metadata Statistics

```python
from dnexif import DNExif, batch_read_metadata
from collections import Counter

def analyze_metadata(directory):
    """Analyze metadata statistics."""
    files = list(Path(directory).glob('*.jpg'))
    metadata = batch_read_metadata(files)
    
    cameras = Counter()
    total_tags = 0
    
    for file_path, meta in metadata.items():
        make = meta.get('EXIF:Make', 'Unknown')
        model = meta.get('EXIF:Model', 'Unknown')
        cameras[f"{make} {model}"] += 1
        total_tags += len(meta)
    
    print(f"Total files: {len(files)}")
    print(f"Average tags per file: {total_tags / len(files):.1f}")
    print("\nTop cameras:")
    for camera, count in cameras.most_common(10):
        print(f"  {camera}: {count}")

analyze_metadata('/path/to/photos')
```

## Advanced Utility Examples

### Tag Listing and Filtering

```python
from dnexif.tag_lister import TagLister
from dnexif.tag_filter import TagFilter
from dnexif import DNExif

# List all available EXIF tags
exif_tags = TagLister.list_all_tags(group='EXIF')
print(f"Found {len(exif_tags)} EXIF tags")

# List writable tags
writable = TagLister.list_writable_tags()
print(f"Found {len(writable)} writable tags")

# Filter metadata by regex pattern
with DNExif('image.jpg') as exif:
    metadata = exif.get_all_metadata()
    
    # Get all date-related tags
    date_tags = TagFilter.filter_tags(metadata, pattern=r'.*Date.*', include=True)
    print(f"Found {len(date_tags)} date-related tags")
    
    # Get only EXIF tags
    exif_only = TagFilter.filter_by_group(metadata, groups=['EXIF'], include=True)
    print(f"Found {len(exif_only)} EXIF tags")
    
    # Filter non-empty tags
    non_empty = TagFilter.filter_by_value(metadata, lambda v: v is not None and v != '')
    print(f"Found {len(non_empty)} non-empty tags")
```

### Tag Operations

```python
from dnexif.tag_operations import TagOperations

# Copy date from CreateDate to DateTimeOriginal
result = TagOperations.redirect_tag(
    'image.jpg',
    'EXIF:DateTimeOriginal',
    'EXIF:CreateDate',
    only_if_missing=True
)

if result['copied']:
    print("Date copied successfully")
else:
    print(f"Copy skipped: {result.get('reason', 'Unknown')}")

# Batch redirect multiple tags
redirects = [
    ('EXIF:DateTimeOriginal', 'EXIF:CreateDate'),
    ('IPTC:DateCreated', 'EXIF:CreateDate'),
    ('XMP:DateCreated', 'EXIF:CreateDate'),
]

for target, source in redirects:
    TagOperations.redirect_tag('image.jpg', target, source, only_if_missing=True)
```

### Thumbnail Extraction

```python
from dnexif.thumbnail_extractor import ThumbnailExtractor
from pathlib import Path

# Extract thumbnail from image
extractor = ThumbnailExtractor(file_path='image.jpg')
thumbnail = extractor.extract_thumbnail()

if thumbnail:
    output_path = Path('image_thumb.jpg')
    with open(output_path, 'wb') as f:
        f.write(thumbnail)
    print(f"Thumbnail extracted: {output_path}")
else:
    print("No thumbnail found")

# Extract thumbnails from multiple files
for image_file in Path('photos').glob('*.jpg'):
    extractor = ThumbnailExtractor(file_path=str(image_file))
    thumbnail = extractor.extract_thumbnail()
    if thumbnail:
        thumb_path = image_file.parent / f"{image_file.stem}_thumb.jpg"
        with open(thumb_path, 'wb') as f:
            f.write(thumbnail)
```

### Date Formatting

```python
from dnexif.date_formatter import DateFormatter
from datetime import datetime

# Format current date/time
now = datetime.now()

# Standard format
formatted = DateFormatter.format_date(now, '%Y:%m:%d %H:%M:%S')
print(f"Standard: {formatted}")

# Custom format
formatted = DateFormatter.format_date(now, '%A, %B %d, %Y at %I:%M %p')
print(f"Custom: {formatted}")

# ISO week format
formatted = DateFormatter.format_date(now, '%G-W%V-%u')
print(f"ISO week: {formatted}")

# Format date from metadata
from dnexif import DNExif

with DNExif('image.jpg') as exif:
    date_str = exif.get_tag('EXIF:DateTimeOriginal')
    if date_str:
        # Parse and reformat
        date_obj = datetime.strptime(str(date_str), '%Y:%m:%d %H:%M:%S')
        formatted = DateFormatter.format_date(date_obj, '%Y-%m-%d')
        print(f"Reformatted: {formatted}")
```

### Format Detection

```python
from dnexif.format_detector import FormatDetector
from pathlib import Path

# Detect format from file path
format_name = FormatDetector.detect_format('image.jpg')
print(f"Detected format: {format_name}")

# Detect from file data
with open('image.jpg', 'rb') as f:
    file_data = f.read(1024)  # Read first 1KB
format_name = FormatDetector.detect_format(file_data=file_data)
print(f"Detected from data: {format_name}")

# Get MIME type
mime_type = FormatDetector.get_mime_type('image.jpg')
print(f"MIME type: {mime_type}")

# Check if file is specific format
is_jpeg = FormatDetector.is_format('image.jpg', 'JPEG')
print(f"Is JPEG: {is_jpeg}")

# Process files by format
for file_path in Path('photos').iterdir():
    if file_path.is_file():
        format_name = FormatDetector.detect_format(str(file_path))
        print(f"{file_path.name}: {format_name}")
```

## Specialized Format Examples

### C2PA Metadata

```python
from dnexif.c2pa_parser import C2PAParser

# Parse C2PA metadata
parser = C2PAParser(file_path='image.jpg')
c2pa_metadata = parser.parse()

if c2pa_metadata.get('C2PA:HasC2PAMetadata'):
    print("C2PA metadata found!")
    print(f"Manifests: {c2pa_metadata.get('C2PA:Manifests', [])}")
    
    # Extract salt values
    salt_values = {k: v for k, v in c2pa_metadata.items() if 'Salt' in k}
    if salt_values:
        print(f"Salt values: {salt_values}")
else:
    print("No C2PA metadata found")
```

### FlashPix Format

```python
from dnexif.flashpix_parser import FlashPixParser

# Parse FlashPix file
parser = FlashPixParser(file_path='image.fpx')
metadata = parser.parse()

# Extract FlashPix-specific metadata
flashpix_tags = {k: v for k, v in metadata.items() if k.startswith('FlashPix:')}
print(f"Found {len(flashpix_tags)} FlashPix tags")
```

### MPF (Multi-Picture Format)

```python
from dnexif.mpf_parser import MPFParser

# Parse MPF metadata
parser = MPFParser(file_path='burst_image.jpg')
metadata = parser.parse()

# Check for multi-picture format
num_images = metadata.get('MPF:NumberOfImages', 1)
if num_images > 1:
    print(f"Multi-picture file with {num_images} images")
    
    # Extract individual image information
    for i in range(num_images):
        image_info = metadata.get(f'MPF:Image{i+1}')
        if image_info:
            print(f"Image {i+1}: {image_info}")
```

### AFCP Metadata

```python
from dnexif.afcp_parser import AFCPParser

# Parse AFCP metadata
parser = AFCPParser(file_path='image.jpg')
afcp_metadata = parser.parse()

if afcp_metadata:
    print("AFCP metadata found")
    for key, value in afcp_metadata.items():
        print(f"{key}: {value}")
```

## Complete Workflow Example

```python
from dnexif import DNExif
from dnexif.tag_filter import TagFilter
from dnexif.tag_operations import TagOperations
from dnexif.thumbnail_extractor import ThumbnailExtractor
from dnexif.format_detector import FormatDetector
from pathlib import Path

def process_image(image_path):
    """Complete image processing workflow."""
    # Detect format
    format_name = FormatDetector.detect_format(str(image_path))
    print(f"Processing {image_path.name} ({format_name})")
    
    # Read metadata
    with DNExif(image_path) as exif:
        metadata = exif.get_all_metadata()
        
        # Filter date tags
        date_tags = TagFilter.filter_tags(metadata, pattern=r'.*Date.*')
        print(f"Found {len(date_tags)} date tags")
        
        # Normalize dates
        if 'EXIF:CreateDate' in metadata and 'EXIF:DateTimeOriginal' not in metadata:
            TagOperations.redirect_tag(
                str(image_path),
                'EXIF:DateTimeOriginal',
                'EXIF:CreateDate',
                only_if_missing=True
            )
        
        # Extract thumbnail
        extractor = ThumbnailExtractor(file_path=str(image_path))
        thumbnail = extractor.extract_thumbnail()
        if thumbnail:
            thumb_path = image_path.parent / f"{image_path.stem}_thumb.jpg"
            with open(thumb_path, 'wb') as f:
                f.write(thumbnail)
            print(f"Thumbnail extracted: {thumb_path.name}")

# Process all images in directory
for image_file in Path('photos').glob('*.jpg'):
    try:
        process_image(image_file)
    except Exception as e:
        print(f"Error processing {image_file.name}: {e}")
```

## See Also

- [API Reference](API-Reference) - Complete API documentation
- [CLI Commands](CLI-Commands) - Command-line examples
- [Advanced Features](Advanced-Features) - Advanced usage patterns
- [Advanced Utilities](Advanced-Utilities) - Utility module documentation
- [Specialized Formats](Specialized-Formats) - Specialized format documentation
