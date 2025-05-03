# `News` Class
The `News` class allows you to retrieve the latest news articles from IMDb based on a specified category. It uses GraphQL to fetch structured data and returns simplified information such as title, author, date, source, content, and image details.

## Methods
### `newsList(string $listType, int $limit = 250): array`
This method fetches a list of news articles from IMDb for a given category. It returns structured data as an array.

#### Parameters
Parameter | Type | Description | Example
-- | -- | -- | --
$listType | string | The news category to retrieve. Must be one of: MOVIE, TV, CELEBRITY, TOP, INDIE. | "MOVIE"
$limit | int | Number of news articles to retrieve. Defaults to 250. | 10

#### Returns
An array of news article items containing metadata such as ID, title, date, source, and image information. If the category is invalid or the query fails, an exception may be thrown.

#### Example Usage

```php
$news = new News();
$items = $news->newsList('MOVIE', 5);

print_r($items);
```

This will return an array of the latest 5 movie news articles:
```php
[
  {
    "id": "ni65263726",
    "title": "‘The Equalizer’ Canceled After Five Seasons at CBS",
    "author": "Joe Otterson",
    "date": "2025-05-03T00:30:00Z",
    "sourceUrl": "https://variety.com/2025/tv/news/the-equalizer-canceled-cbs-1236385467/",
    "sourceLabel": "Variety - TV News",
    "plaidHtml": "<a class=\"ipc-md-link ipc-md-link--entity\" href=\"/company/co0070627/\">CBS</a> has canceled...",
    "plainText": "CBS has canceled the reboot of “The Equalizer” after five seasons...",
    "image": {
      "url": "https://m.media-amazon.com/images/M/MV5BZjU1ZTYyNDItMzQzYS00ZjhhLWIxMTctOTQ5ZmRkOWI2NDNmXkEyXkFqcGc@._V1_.jpg",
      "width": 3000,
      "height": 2000
    }
  }
  // ...
]
```

## 📁 Supported Categories
The `newsList` method only accepts the following category types:

Constant | Description
-- | --
MOVIE | Movie-related news
TV | TV news
CELEBRITY | Celebrity news
TOP | Top news
INDIE | Indie-related news


Using an invalid type will result in an `InvalidArgumentException`.

## ⚠️ Exceptions
* `InvalidArgumentException `— Thrown if the provided category is not one of the allowed types.
* `Exception `— Thrown if the GraphQL query fails.