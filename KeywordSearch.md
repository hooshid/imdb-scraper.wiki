# KeywordSearch Class

The `KeywordSearch` class provides functionality to search for keywords on IMDb and retrieve associated metadata. It returns matching keywords along with their IMDb identifiers and title associations.

Results will be just like IMDb is doing on their keyword search page:
https://www.imdb.com/find/?s=kw&q=gold

## search()

### Method Documentation
Searches IMDb's keyword database for terms matching the provided search string. Returns structured keyword data including the keyword text, unique identifier, and count of associated titles.

### Method Signature
```php
public function search(string $keyword, int $limit = 50): array
```

### Parameters

|Parameter|Type|Default|Required|Description|
|---|---|---|---|---|
|keyword|string||YES|Search phrase to query against IMDb's keyword database|
|limit|int|50|NO|Maximum quantity of results to retrieve|

### Example Usage
```php
$searcher = new \Hooshid\ImdbScraper\KeywordSearch();
$goldKeywords = $searcher->search("gold");
$limitedResults = $searcher->search("space", 10);
```

### Return Value

|Key|Type|Description|
|---|---|---|
|id|string|IMDb's unique identifier for the keyword|
|keyword|string|The actual keyword text as stored in IMDb|
|total_titles|int|Number of titles associated with this keyword|

### Example Return
```php
[
    {
        "id": "kw0011635",
        "keyword": "gold",
        "total_titles": 1980
    },
    {
        "id": "kw0011978", 
        "keyword": "gold digger",
        "total_titles": 819
    }
]
```

### Error Handling
- Returns empty array when:
  - Provided keyword string is empty after whitespace removal
  - No matching keywords found
  - API response contains invalid data structure
- Throws Exception on:
  - Failed API communication
  - Network connectivity issues

### Notes
- Search is case-insensitive
- Results are ordered by IMDb's relevance algorithm
- The total_titles count includes all associated titles, not filtered by search term
- Keyword IDs follow IMDb's "kw" prefix convention
- Maximum effective limit is constrained by IMDb's API policies