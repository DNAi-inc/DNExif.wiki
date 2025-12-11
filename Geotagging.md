# Geotagging Guide

Complete guide to geotagging features in DNExif.

## Overview

DNExif provides comprehensive geotagging capabilities including GPS track log parsing, time-synchronized geotagging, and GPS data export.

## Reading GPS Data

### Basic GPS Reading

```python
from dnexif import DNExif

with DNExif('image.jpg') as exif:
    # Read GPS coordinates
    latitude = exif.get_tag('GPS:GPSLatitude')
    longitude = exif.get_tag('GPS:GPSLongitude')
    altitude = exif.get_tag('GPS:GPSAltitude')
    
    print(f"Location: {latitude}, {longitude}")
    if altitude:
        print(f"Altitude: {altitude}")
```

### Reading All GPS Data

```python
from dnexif import DNExif

with DNExif('image.jpg') as exif:
    # Get all GPS tags
    gps_tags = exif.filter_metadata_by_groups(['GPS'], include=True)
    
    for tag, value in gps_tags.items():
        print(f"{tag}: {value}")
```

## Writing GPS Data

### Setting GPS Coordinates

```python
from dnexif import DNExif

with DNExif('image.jpg', read_only=False) as exif:
    # Set GPS coordinates
    exif.set_tag('GPS:GPSLatitude', '40.7128')
    exif.set_tag('GPS:GPSLongitude', '-74.0060')
    exif.set_tag('GPS:GPSLatitudeRef', 'N')
    exif.set_tag('GPS:GPSLongitudeRef', 'W')
    exif.set_tag('GPS:GPSAltitude', '10.5')
    exif.set_tag('GPS:GPSAltitudeRef', '0')
    
    exif.save()
```

### Setting GPS from Decimal Coordinates

```python
from dnexif import DNExif

def set_gps_decimal(exif, lat, lon, alt=None):
    """Set GPS coordinates from decimal values."""
    # Set latitude
    exif.set_tag('GPS:GPSLatitude', abs(lat))
    exif.set_tag('GPS:GPSLatitudeRef', 'N' if lat >= 0 else 'S')
    
    # Set longitude
    exif.set_tag('GPS:GPSLongitude', abs(lon))
    exif.set_tag('GPS:GPSLongitudeRef', 'E' if lon >= 0 else 'W')
    
    # Set altitude if provided
    if alt is not None:
        exif.set_tag('GPS:GPSAltitude', abs(alt))
        exif.set_tag('GPS:GPSAltitudeRef', '0' if alt >= 0 else '1')

with DNExif('image.jpg', read_only=False) as exif:
    set_gps_decimal(exif, 40.7128, -74.0060, 10.5)
    exif.save()
```

## GPS Track Log Parsing

### Parsing GPX Files

```python
from dnexif.geotagging import Geotagging

# Parse GPX file
points = Geotagging.parse_gpx('track.gpx')
print(f"Found {len(points)} GPS points")

# Access GPS points
for point in points:
    print(f"Lat: {point.latitude}, Lon: {point.longitude}")
    print(f"Time: {point.timestamp}")
    if point.altitude:
        print(f"Altitude: {point.altitude}")
```

### Parsing KML Files

```python
from dnexif.geotagging import Geotagging

# Parse KML file
points = Geotagging.parse_kml('track.kml')
```

### Parsing NMEA Files

```python
from dnexif.geotagging import Geotagging

# Parse NMEA file
points = Geotagging.parse_nmea('track.nmea')
```

### Parsing Other Formats

```python
from dnexif.geotagging import Geotagging

# Parse Columbus CSV
points = Geotagging.parse_columbus_csv('track.csv')

# Parse Google Takeout JSON
points = Geotagging.parse_google_takeout_json('takeout.json')
```

## Geotagging from Track Logs

### Basic Geotagging

```python
from dnexif.geotagging import Geotagging

# Geotag image from GPS track
Geotagging.geotag_from_track('image.jpg', 'track.gpx')
```

### Geotagging with Time Synchronization

```python
from dnexif.geotagging import Geotagging
from datetime import timedelta

# Geotag with time offset (e.g., camera clock was 1 hour ahead)
Geotagging.geotag_from_track(
    'image.jpg',
    'track.gpx',
    time_offset=timedelta(hours=-1)
)
```

### Geotagging Multiple Images

```python
from dnexif.geotagging import Geotagging
from pathlib import Path

# Geotag all images in directory
image_files = list(Path('photos/').glob('*.jpg'))
for image_file in image_files:
    Geotagging.geotag_from_track(str(image_file), 'track.gpx')
```

### Geotagging with Options

```python
from dnexif.geotagging import Geotagging

# Geotag with positioning error and quadrant
Geotagging.geotag_from_track(
    'image.jpg',
    'track.gpx',
    horizontal_position_error=10.5,  # meters
    gps_quadrant='NE'
)
```

## GPS Point Operations

### GPSPoint Class

```python
from dnexif.geotagging import GPSPoint
from datetime import datetime

# Create GPS point
point = GPSPoint(
    latitude=40.7128,
    longitude=-74.0060,
    timestamp=datetime.now(),
    altitude=10.5,
    speed=5.0,  # m/s
    accuracy_horizontal=5.0,  # meters
    direction=45.0  # degrees
)
```

### Calculating Distance

```python
from dnexif.geotagging import GPSPoint

point1 = GPSPoint(40.7128, -74.0060, datetime.now())
point2 = GPSPoint(40.7580, -73.9855, datetime.now())

# Calculate distance in meters
distance = point1.distance_to(point2)
print(f"Distance: {distance:.2f} meters")
```

## GPS Data Export

### Exporting to GPX

```python
from dnexif.geotagging import Geotagging

# Export GPS data from images to GPX
Geotagging.export_to_gpx(
    ['image1.jpg', 'image2.jpg', 'image3.jpg'],
    'output.gpx'
)
```

### Exporting to KML

```python
from dnexif.geotagging import Geotagging

# Export GPS data from images to KML
Geotagging.write_timed_gps_to_kml(
    ['image1.jpg', 'image2.jpg', 'image3.jpg'],
    'output.kml'
)
```

### Exporting Timed GPS to GPX

```python
from dnexif.geotagging import Geotagging

# Export timed GPS data to GPX
Geotagging.write_timed_gps_to_gpx(
    ['image1.jpg', 'image2.jpg', 'image3.jpg'],
    'output.gpx'
)
```

## Reverse Geocoding

### Geolocating City Names

```python
from dnexif import DNExif

with DNExif('image.jpg') as exif:
    exif.set_option('GeolocAltNames', True)
    location = exif.geolocate_city('New York')
    
    if location:
        print(f"Latitude: {location.get('GPS:GPSLatitude')}")
        print(f"Longitude: {location.get('GPS:GPSLongitude')}")
```

### Generating Map Links

```python
from dnexif.cli_enhanced import generate_map_links

# Generate map links from coordinates
links = generate_map_links(40.7128, -74.0060, service='all')

print(f"Google Maps: {links.get('google_maps')}")
print(f"Apple Maps: {links.get('apple_maps')}")
print(f"OpenStreetMap: {links.get('openstreetmap')}")
```

## CLI Geotagging Commands

### Reading GPS Data

```bash
# Read all GPS tags
dnexif -GPS:* image.jpg

# Read specific GPS tag
dnexif -GPS:GPSLatitude image.jpg
```

### Writing GPS Data

```bash
# Set GPS coordinates
dnexif -GPS:GPSLatitude="40.7128" -GPS:GPSLongitude="-74.0060" image.jpg
```

### Geotagging from Track Log

```bash
# Geotag from GPX file
dnexif -geotag track.gpx image.jpg

# Geotag with time synchronization
dnexif -geotag track.gpx -geosync "+1:00:00" image.jpg

# Geotag with positioning error
dnexif -geotag track.gpx -geohposerr 10.5 image.jpg

# Geotag with quadrant
dnexif -geotag track.gpx -gpsquadrant NE image.jpg
```

### Generating GPS Files

```bash
# Generate GPX from images
dnexif -gpx output.gpx image1.jpg image2.jpg image3.jpg

# Generate KML from images
dnexif -kml output.kml image1.jpg image2.jpg image3.jpg
```

### Reverse Geocoding

```bash
# Reverse geocode coordinates
dnexif -geolocate image.jpg

# Generate map links
dnexif -maplink google image.jpg
dnexif -maplink all image.jpg
```

## Advanced Geotagging

### Time-Synchronized Geotagging

```python
from dnexif.geotagging import Geotagging
from datetime import timedelta

# Geotag with time offset
Geotagging.geotag_from_track(
    'image.jpg',
    'track.gpx',
    time_offset=timedelta(hours=1, minutes=30)
)
```

### Matching GPS Points by Time

```python
from dnexif.geotagging import Geotagging, GPSPoint
from datetime import datetime

# Parse track log
points = Geotagging.parse_gpx('track.gpx')

# Find closest GPS point to image time
image_time = datetime(2025, 12, 12, 10, 30, 0)
closest_point = min(
    points,
    key=lambda p: abs((p.timestamp - image_time).total_seconds())
)

print(f"Closest point: {closest_point.latitude}, {closest_point.longitude}")
```

### Batch Geotagging

```python
from dnexif.geotagging import Geotagging
from pathlib import Path

# Geotag all images in directory
images = list(Path('photos/').glob('*.jpg'))
track_file = 'track.gpx'

for image_file in images:
    try:
        Geotagging.geotag_from_track(str(image_file), track_file)
        print(f"Geotagged {image_file}")
    except Exception as e:
        print(f"Error geotagging {image_file}: {e}")
```

## See Also

- [CLI Commands](CLI-Commands) - Command-line geotagging options
- [API Reference](API-Reference) - Python API documentation
- [Examples](Examples) - More geotagging examples
