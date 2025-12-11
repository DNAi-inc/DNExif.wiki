# CLI Commands Reference

Complete reference for DNExif command-line interface. DNExif provides a comprehensive CLI for reading and writing metadata from files.

## Basic Usage

```bash
dnexif [OPTIONS] FILE [FILE ...]
```

## File Selection

### Basic File Operations
```bash
# Process single file
dnexif image.jpg

# Process multiple files
dnexif image1.jpg image2.jpg image3.jpg

# Process directory
dnexif /path/to/images/

# Recursive directory processing
dnexif -r /path/to/images/

# Include hidden directories
dnexif -r. /path/to/images/
```

### File Filtering
```bash
# Process only specific extension
dnexif -ext jpg /path/to/images/

# Process files without extension too
dnexif -ext+jpg /path/to/images/

# Process files with specific suffix
dnexif -suffix _backup /path/to/images/

# Ignore specific directories
dnexif -i ignored_dir /path/to/images/
```

### Conditional Processing
```bash
# Process only Canon cameras
dnexif -if "EXIF:Make == 'Canon'" /path/to/images/

# Process only files with GPS data
dnexif -if "GPS:GPSLatitude" /path/to/images/
```

## Reading Metadata

### Basic Reading
```bash
# Read all metadata
dnexif image.jpg

# Read specific tag
dnexif -EXIF:Make image.jpg

# Read multiple tags
dnexif -EXIF:Make -EXIF:Model -EXIF:DateTimeOriginal image.jpg

# Read tags from specific group
dnexif -EXIF:* image.jpg
dnexif -IPTC:* image.jpg
dnexif -XMP:* image.jpg
```

### Output Formats

#### JSON Output
```bash
# JSON to stdout
dnexif -j image.jpg

# JSON to file
dnexif -j=output.json image.jpg
```

#### CSV Output
```bash
# CSV to stdout
dnexif -csv image.jpg

# CSV to file
dnexif -csv=output.csv image.jpg

# Custom CSV delimiter
dnexif -csvDelim ";" -csv=output.csv image.jpg
```

#### XML Output
```bash
dnexif -X image.jpg
```

#### HTML Output
```bash
dnexif --html image.jpg

# HTML binary dump
dnexif -htmlDump image.jpg
```

#### PHP Array
```bash
dnexif -php image.jpg
```

### Output Formatting

#### Short Formats
```bash
# Short format (tag names only)
dnexif -s image.jpg

# Very short format
dnexif -S image.jpg

# Tab-separated
dnexif -t image.jpg

# Table format
dnexif -T image.jpg
```

#### Grouping
```bash
# Group by metadata type (level 1)
dnexif -g image.jpg

# Multiple grouping levels
dnexif -g1 -g2 image.jpg

# Show group names
dnexif -G image.jpg
```

#### Sorting and Filtering
```bash
# Sort output by tag name
dnexif -sort image.jpg

# Exclude specific tags
dnexif -x EXIF:ProcessingSoftware image.jpg

# Exclude multiple tags
dnexif -x EXIF:ProcessingSoftware -x XMP:History image.jpg

# Extract unknown tags
dnexif -u image.jpg

# Allow duplicate tags
dnexif -a image.jpg
```

### Advanced Reading Options

#### Coordinate Formatting
```bash
# Custom coordinate format
dnexif -c "%d°%d'%.2f\"%c" image.jpg
```

#### Tag ID Display
```bash
# Show tag IDs in decimal
dnexif -D image.jpg

# Show tag IDs in hexadecimal
dnexif -H image.jpg
```

#### Print Conversion
```bash
# Disable print conversion (raw values)
dnexif -n image.jpg

# Long output format
dnexif -l image.jpg
```

#### Date Formatting
```bash
# Custom date format
dnexif -d "%Y-%m-%d %H:%M:%S" image.jpg

# Alias for date format
dnexif -z "%Y-%m-%d" image.jpg
```

## Writing Metadata

### Basic Writing
```bash
# Write single tag
dnexif -EXIF:Artist="John Doe" image.jpg

# Write multiple tags
dnexif -EXIF:Artist="John Doe" -EXIF:Copyright="2025" image.jpg

# Write to new file
dnexif -EXIF:Artist="John Doe" image.jpg -o output.jpg

# Overwrite original (with backup)
dnexif -overwrite_original -EXIF:Artist="John Doe" image.jpg

# Overwrite original (no backup)
dnexif -overwrite_original_in_place -EXIF:Artist="John Doe" image.jpg
```

### Copying Metadata
```bash
# Copy all tags from source file
dnexif -tagsFromFile source.jpg target.jpg

# Copy specific tags
dnexif -tagsFromFile source.jpg -EXIF:Make -EXIF:Model target.jpg

# Copy from alternate source file
dnexif -file0 source.jpg -tagsFromFile @file0 target.jpg
```

### Deleting Metadata
```bash
# Delete all metadata
dnexif -all= image.jpg

# Delete all metadata from all groups
dnexif -all:all= image.jpg

# Delete specific tag
dnexif -EXIF:ProcessingSoftware= image.jpg

# Delete entire group
dnexif -EXIF:= image.jpg
```

### Privacy Stripping
```bash
# Strip privacy-sensitive metadata (minimal)
dnexif --strip-privacy minimal image.jpg

# Strip privacy-sensitive metadata (standard)
dnexif --strip-privacy standard image.jpg

# Strip privacy-sensitive metadata (strict)
dnexif --strip-privacy strict image.jpg

# Strip PII
dnexif --strip-pii image.jpg

# Strip GoPro telemetry
dnexif --strip-gopro-telemetry video.mp4
```

## Geotagging

### Reading GPS Data
```bash
# Read GPS coordinates
dnexif -GPS:* image.jpg

# Reverse geocode coordinates
dnexif -geolocate image.jpg

# Generate map links
dnexif -maplink google image.jpg
dnexif -maplink all image.jpg
```

### Writing GPS Data
```bash
# Set GPS coordinates
dnexif -GPS:GPSLatitude="40.7128" -GPS:GPSLongitude="-74.0060" image.jpg

# Geotag from GPS track log
dnexif -geotag track.gpx image.jpg

# Geotag with time synchronization
dnexif -geotag track.gpx -geosync "+1:00:00" image.jpg

# Set GPS positioning error
dnexif -geotag track.gpx -geohposerr 10.5 image.jpg

# Set GPS quadrant
dnexif -geotag track.gpx -gpsquadrant NE image.jpg
```

### GPS Track Log Generation
```bash
# Generate GPX file from images
dnexif -gpx output.gpx image1.jpg image2.jpg image3.jpg

# Generate KML file from images
dnexif -kml output.kml image1.jpg image2.jpg image3.jpg
```

## Time Operations

### Time Shifting
```bash
# Shift all timestamps forward
dnexif -globalTimeShift "+1:00:00" image.jpg

# Shift all timestamps backward
dnexif -globalTimeShift "-30" image.jpg
```

### Date Formatting
```bash
# Custom date format
dnexif -d "%Y-%m-%d %H:%M:%S" image.jpg
```

## Binary Data Extraction

### Thumbnail and Preview Extraction
```bash
# Extract binary data (thumbnails, previews)
dnexif -b image.jpg

# Extract to specific directory
dnexif -b -o ./extracted/ image.jpg

# Extract embedded information
dnexif -ee image.jpg

# Extract specific embedded file
dnexif -extractEmbedded 1 image.jpg

# Extract binary data block
dnexif -extractBinary 1 image.jpg
```

## List Operations

### Tag Lists
```bash
# List all available tags
dnexif -list

# List writable tags
dnexif -listw

# List tags in XML format
dnexif -listx
```

### Format Lists
```bash
# List all supported file extensions
dnexif -listf

# List writable file extensions
dnexif -listwf

# List recognized file extensions
dnexif -listr
```

### Group Lists
```bash
# List group names
dnexif -listg

# List deletable groups
dnexif -listd
```

### Geolocation Lists
```bash
# List geolocation database
dnexif -listgeo

# List geolocation database (specific language)
dnexif -listgeo en
```

## Performance Options

### Fast Mode
```bash
# Fast mode (level 1)
dnexif -fast image.jpg

# Fast mode (level 2)
dnexif -fast2 image.jpg

# Fast mode (level 4 - maximum speed)
dnexif -fast4 image.jpg
```

### Processing Options
```bash
# Scan entire file for XMP
dnexif -scanForXMP image.jpg

# Ignore minor errors
dnexif -m image.jpg

# Limit file reading (optimization)
dnexif -length 1000000 image.jpg
```

## Output Control

### File Output
```bash
# Write output to file
dnexif -w output.txt image.jpg

# Write tag output to file
dnexif -W tags.txt image.jpg

# Write only specific file types
dnexif -Wext jpg -W tags.txt image.jpg
```

### Progress and Verbosity
```bash
# Quiet mode
dnexif -q image.jpg

# Verbose output (level 1)
dnexif -v image.jpg

# Verbose output (level 2)
dnexif -v2 image.jpg

# Verbose output (level 3)
dnexif -v3 image.jpg

# Show progress
dnexif -progress image.jpg

# Show progress with title
dnexif -progress "Processing" image.jpg
```

### Separators and Formatting
```bash
# Custom separator
dnexif -sep " | " image.jpg

# Structured output
dnexif -struct image.jpg

# Escape HTML
dnexif -E image.jpg

# Escape XML
dnexif -ex image.jpg

# Escape C
dnexif -ec image.jpg
```

## Advanced Options

### Character Encoding
```bash
# Set character encoding
dnexif -charset UTF8 image.jpg
dnexif -charset Latin1 image.jpg
```

### Language
```bash
# Set output language
dnexif -lang en image.jpg
```

### Print Format
```bash
# Custom print format
dnexif -p "Make: %EXIF:Make%" image.jpg
```

### Validation
```bash
# Validate metadata
dnexif -validate image.jpg
```

## File Operations

### File Preservation
```bash
# Preserve file modification date/time
dnexif -P -EXIF:Artist="John Doe" image.jpg
```

### Backup Operations
```bash
# Delete original backup files
dnexif -delete_original image.jpg

# Restore from backup
dnexif -restore_original image.jpg
```

### File Renaming
```bash
# Rename file
dnexif -o newname.jpg image.jpg
```

## Batch Operations

### Processing Multiple Files
```bash
# Process all files in directory
dnexif -r /path/to/images/ -EXIF:Artist="John Doe"

# Process files in order
dnexif -fileOrder image1.jpg image2.jpg image3.jpg

# Process files in specified order
dnexif -fileOrderList "image1.jpg,image2.jpg,image3.jpg" -EXIF:Artist="John Doe"
```

### Argument Files
```bash
# Read arguments from file
dnexif -@ args.txt image.jpg

# Keep reading argument file
dnexif -stay_open -@ args.txt
```

### Error Handling
```bash
# Save error file names
dnexif -efile errors.txt image1.jpg image2.jpg

# Force write even if corrupted
dnexif -forcewrite image.jpg
```

## Utility Commands

### Echo and Execute
```bash
# Echo text
dnexif -echo "Processing..." image.jpg

# Echo to stdout
dnexif -echo3 "Info" image.jpg

# Echo to stderr
dnexif -echo4 "Error" image.jpg

# Execute command for each file
dnexif -execute "echo %f" image.jpg
```

### Testing
```bash
# Test file name matching
dnexif -testname image.jpg
```

### Version
```bash
# Print version
dnexif -V
```

## Examples

### Common Use Cases

```bash
# Read camera make and model
dnexif -EXIF:Make -EXIF:Model image.jpg

# Read all GPS data
dnexif -GPS:* image.jpg

# Write copyright information
dnexif -EXIF:Copyright="© 2025 John Doe" image.jpg

# Copy metadata from one file to another
dnexif -tagsFromFile source.jpg target.jpg

# Strip all metadata
dnexif -all= image.jpg

# Export metadata to JSON
dnexif -j=metadata.json image.jpg

# Process all JPEG files recursively
dnexif -r -ext jpg -EXIF:Artist="John Doe" /path/to/images/

# Generate GPX from images with GPS
dnexif -gpx track.gpx *.jpg

# Geotag images from GPS track
dnexif -geotag track.gpx *.jpg
```

## See Also

- [API Reference](API-Reference) - Python API documentation
- [Examples](Examples) - More usage examples
- [Advanced Features](Advanced-Features) - Advanced capabilities
