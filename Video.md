# Video Class

## Method Documentation
The Video class provides methods to retrieve and process video information from IMDb, including trailers and other video content. It handles video metadata, associated title information, and direct playback URLs.

## video
Retrieves detailed information about a specific video by its ID, including playback URLs, runtime, description, and associated title data.

### Method Signature
```php
public function video(string $id): array
```

### Parameters
|Parameter|Type|Required|Description|
|---|---|---|---|
|id|string|YES|IMDb video ID (e.g. "vi2051194393")|

### Example Usage
```php
$video = new \Hooshid\ImdbScraper\Video();
$result = $video->video("vi2051194393");
```

### Return Value
|Key|Type|Description|
|---|---|---|
|id|string|Video ID|
|playback_url|string|Full URL to watch the video on IMDb|
|created_date|string\|null|Formatted creation date (YYYY-MM-DD HH:MM:SS)|
|runtime_formatted|string\|null|Human-readable runtime (MM:SS)|
|runtime_seconds|int\|null|Runtime in seconds|
|video_aspect_ratio|float\|null|Video aspect ratio|
|title|string\|null|Video title|
|description|string\|null|Detailed video description|
|content_type|string\|null|Type of video content (e.g. "Trailer")|
|thumbnail|array\|null|Thumbnail image data|
|thumbnail.url|string|Image URL|
|thumbnail.width|int|Image width in pixels|
|thumbnail.height|int|Image height in pixels|
|primary_title|array|Associated movie/TV show information|
|primary_title.id|string|IMDb title ID|
|primary_title.title|string\|null|Title name|
|primary_title.release_date|string\|null|Formatted release date (YYYY-MM-DD)|
|primary_title.release_date_displayable|string\|null|Formatted release date (F j, YYYY)|
|primary_title.year|int\|null|Release year|
|primary_title.image|array\|null|Primary title image data|
|primary_title.image.url|string|Image URL|
|primary_title.image.width|int|Image width in pixels|
|primary_title.image.height|int|Image height in pixels|
|urls|array[]\|null|Array of direct video URLs|
|urls[].quality|string|Video quality (e.g. "1080p", "SD")|
|urls[].mime_type|string|Video format (e.g. "MP4", "M3U8")|
|urls[].url|string|Direct video URL|

### Example Return
```php
[
    "id" => "vi2051194393",
    "playback_url" => "https://www.imdb.com/video/vi2051194393/",
    "created_date" => "2020-08-22 05:38:42",
    "runtime_formatted" => "3:10",
    "runtime_seconds" => 190,
    "video_aspect_ratio" => 1.777778,
    "title" => "Final Trailer",
    "description" => "Armed with only one word, Tenet, and fighting...",
    "content_type" => "Trailer",
    "thumbnail" => [
        "url" => "https://m.media-amazon.com/images/M/MV5BZWM4MDJjNzMtYjk5Ni00MTJkLThlNjAtZDdjODhlNzU4ZTcwXkEyXkFqcGdeQWFybm8@._V1_.jpg",
        "width" => 4754,
        "height" => 3141
    ],
    "primary_title" => [
        "id" => "tt6723592",
        "title" => "Tenet",
        "release_date" => "2020-09-03",
        "release_date_displayable" => "September 3, 2020",
        "year" => 2020,
        "image" => [
            "url" => "https://m.media-amazon.com/images/M/MV5BMTU0ZjZlYTUtYzIwMC00ZmQzLWEwZTAtZWFhMWIwYjMxY2I3XkEyXkFqcGc@._V1_.jpg",
            "width" => 2000,
            "height" => 3000
        ]
    ]
]
```

### Error Handling
- Returns empty array if:
  - Video ID is empty
  - No video found with the specified ID
  - Invalid response structure from API

### Notes
- Video IDs typically start with "vi" followed by numbers
- The playback_url provides a link to the video page on IMDb
- Direct video URLs in the 'urls' array may have expiration timestamps
- All date fields are returned in standardized formats
- Image URLs are returned exactly as provided by IMDb
- The primary_title object contains complete information about the associated movie/TV show