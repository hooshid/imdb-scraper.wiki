
<h1><code inline="">News</code> Class</h1>
<p>The <code inline="">News</code> class allows you to retrieve the latest news articles from IMDb based on a specified category. It uses GraphQL to fetch structured data and returns simplified information such as title, author, date, source, content, and image details.</p>
<h2>Methods</h2>
<h3><code inline="">newsList(string $listType, int $limit = 250): array</code></h3>
<p>This method fetches a list of news articles from IMDb for a given category. It returns structured data as an array.</p>
<h4>Parameters</h4>

Parameter | Type | Description | Example
-- | -- | -- | --
$listType | string | The news category to retrieve. Must be one of: MOVIE, TV, CELEBRITY, TOP, INDIE. | "MOVIE"
$limit | int | Number of news articles to retrieve. Defaults to 250. | 10


<h4>Returns</h4>
<p>An array of news article items containing metadata such as ID, title, date, source, and image information. If the category is invalid or the query fails, an exception may be thrown.</p>
<h4>Example Usage</h4>
<pre><code class="language-php">$news = new News();
$items = $news-&gt;newsList('MOVIE', 5);

print_r($items);
</code></pre>
<p>This will return an array of the latest 5 movie news articles:</p>
<pre><code class="language-php">[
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
</code></pre>
<h2>Valid Categories</h2>
<p>The <code inline="">newsList</code> method only accepts the following category types:</p>
<ul>
<li>
<p><code inline="">MOVIE</code></p>
</li>
<li>
<p><code inline="">TV</code></p>
</li>
<li>
<p><code inline="">CELEBRITY</code></p>
</li>
<li>
<p><code inline="">TOP</code></p>
</li>
<li>
<p><code inline="">INDIE</code></p>
</li>
</ul>
<p>Using an invalid type will result in an <code inline="">InvalidArgumentException</code>.</p>
<h2>Exceptions</h2>
<ul>
<li>
<p><code inline="">InvalidArgumentException</code> — Thrown if the provided category is not one of the allowed types.</p>
</li>
<li>
<p><code inline="">Exception</code> — Thrown if the GraphQL query fails.</p>
</li>
</ul>