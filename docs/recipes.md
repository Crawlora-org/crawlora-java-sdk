# Crawlora Java SDK recipes

Common patterns beyond the README. See [`operations.md`](operations.md) for the
full list of operations.

## Authentication

```java
// API key (most endpoints):
CrawloraClient.builder().apiKey("live_…").build();

// JWT (dashboard/user endpoints). A raw token is sent as "Token <jwt>";
// pass "Bearer <jwt>" yourself to override the scheme.
CrawloraClient.builder().jwtToken("eyJ…").build();
```

Both fall back to environment variables: `CRAWLORA_API_KEY` and
`CRAWLORA_BASE_URL`.

## Reddit and Brand

Newer platforms are grouped like every other endpoint:

```java
Object posts = client.reddit().search(Map.of("q", "java", "subreddit", "programming"));
Object postWithMetrics = client.reddit().post(Map.of("id", "1v8hy3q", "include_metrics", true));
Object commentsWithMetrics = client.reddit().comments(Map.of("id", "1v8hy3q", "include_metrics", true, "limit", 25));
Object brand = client.brand().retrieve(Map.of("domain", "stripe.com"));
```

Omit `include_metrics` for the 1-credit feed mode. Set it to `true` for the
3-credit anonymous HTML mode with public post and comment engagement metrics.

## Formula 1, BoardGameGeek, and Cricbuzz

The 1.51.0 contract adds these public platform groups. The full generated
reference is in [`operations.md`](operations.md).

```java
Object seasons = client.request("formula1-seasons", Map.of());
Object taxonomy = client.request("boardgamegeek-taxonomy", Map.of());
Object navigation = client.request("cricbuzz-navigation", Map.of());
```

## Epic Games, Hearthstone, NHL, and Serebii

The contract now includes free-game promotions, card filters, NHL season discovery,
and Pokémon GO event listings. See [`operations.md`](operations.md) for the full
operation reference.

```java
Object promotions = client.request("epicgames-free-promotions", Map.of());
Object filters = client.request("hearthstone-filters", Map.of());
Object seasons = client.request("nhl-seasons", Map.of());
Object events = client.request("serebii-pokemongo-events", Map.of("category", "events.shtml"));
```

## NBA and HLTV

Use the new basketball catalog/standings endpoints alongside competitive Counter-Strike rankings.

```java
Object enums = client.request("nba-enums", Map.of());
Object standings = client.request("nba-standings", Map.of());
Object rankings = client.request("hltv-rankings", Map.of());
```

## Company Job Searches

Search public job listings directly from employer career sites:

```java
Object amazon = client.amazonJobs().search(Map.of("q", "software engineer", "country", "US"));
Object apple = client.appleJobs().search(Map.of("q", "machine learning", "location", "United States"));
Object google = client.googleJobs().search(Map.of("q", "data scientist", "location", "Singapore"));
Object meta = client.metaJobs().search(Map.of("q", "product manager", "is_remote_only", true));
Object tesla = client.teslaJobs().list(Map.of("query", "manufacturing", "location", "Texas"));
```

## Threads Public Lookups

```java
Object profile = client.threads().profile(Map.of("username", "zuck"));
Object post = client.threads().post(Map.of("username", "zuck", "code", "DakyAavlKLZ"));
Object results = client.threads().search(Map.of("q", "openai"));
Object posts = client.threads().profilePosts(Map.of("username", "zuck"));
Object replies = client.threads().postReplies(Map.of("username", "zuck", "code", "DakyAavlKLZ"));
```

## Box Office Mojo Dataset

Search theatrical box-office records, fetch one title, and facet the same filter set.

```java
Object titles = client.datasets().boxofficemojoSearch(Map.of("q", "avatar", "sort", "worldwide_desc"));
Object avatar = client.datasets().boxofficemojoItem(Map.of("title_id", "tt0499549"));
Object years = client.datasets().boxofficemojoFacets(Map.of("facet", "years_active", "gross_band", "over_1b"));
```

## Software, Reviews, And Market Datasets

Build a Chrome extension competitive-intelligence view without downloading the
whole catalog: create a high-adoption shortlist, load chart-ready market
metrics, watch movers, and audit permission changes or one item's history.

```java
Object extensions = client.datasets().chromeExtensionsSearch(Map.of("q", "productivity", "min_users", 10000, "sort", "users_desc", "page_size", 20));
Object metrics = client.datasets().chromeExtensionsMetrics(Map.of("days", 30, "limit", 10));
Object movers = client.datasets().chromeExtensionsTrending(Map.of("item_type", "extension", "page_size", 20));
Object permissionChanges = client.datasets().chromeExtensionsChanges(Map.of("change_type", "permissions", "limit", 25));
Object history = client.datasets().chromeExtensionsHistory(Map.of("id", "fjgncogppolhfdpijihbpfmeohpaadpc", "limit", 90));

Object cities = client.datasets().numbeoCitiesSearch(Map.of("country", "Portugal", "sort", "quality_of_life_desc"));
Object software = client.capterra().search(Map.of("q", "project management"));
Object games = client.metacritic().browse(Map.of("type", "game", "sort", "score"));
```

## Airbnb Host Profiles

Look up a public Airbnb host, then page through their listings and guest reviews.

```java
Object host = client.airbnb().host(Map.of("id", "65056940"));
Object listings = client.airbnb().hostListings(Map.of("id", "65056940", "page", 1));
Object reviews = client.airbnb().hostReviews(Map.of("id", "65056940", "page", 1));
```

## TrustMRR Verified Startup Revenues

Browse verified startup revenues and the acquisition marketplace on TrustMRR: the marketplace snapshot, the revenue leaderboard, startup detail, and categories.

```java
Object deals = client.trustMrr().trustmrrMarketplace(Map.of());
Object board = client.trustMrr().trustmrrLeaderboard(Map.of("metric", "mrr"));
Object startup = client.trustMrr().trustmrrStartup(Map.of("slug", "stan"));
Object cats = client.trustMrr().trustmrrCategories(Map.of());
Object saas = client.trustMrr().trustmrrCategory(Map.of("slug", "saas"));
```

## Retries and Retry-After

```java
CrawloraClient.builder()
        .retries(3)
        .retryDelay(0.5)                       // exponential backoff with jitter
        .maxRetryDelay(10)
        .retryStatuses(java.util.Set.of(429, 503))  // override the default retryable set
        .onRetry((attempt, error, delay) ->
                System.err.println("retry " + attempt + " after " + delay + "s (" + error.getStatus() + ")"))
        .build();
```

A custom predicate wins over the status set:

```java
CrawloraClient.builder()
        .retries(2)
        .retryPredicate((status, error) -> status == 429)
        .build();
```

`Retry-After` (seconds or HTTP-date) is always honored, capped at
`maxRetryDelay`.

## Ticketmaster, MLB, And Target

```java
Object events = client.request("ticketmaster-search-events", Map.of("keyword", "jazz", "page", 1));
Object schedule = client.request("mlb-schedule", Map.of("date", "2026-08-01"));
Object filters = client.request("target-filter-options", Map.of("category_id", "5xt1a"));
```

## Hooks

```java
import java.util.Map;

CrawloraClient client = CrawloraClient.builder()
        .beforeRequest(ctx -> ctx.headers.put("X-Trace-Id", java.util.UUID.randomUUID().toString()))
        .afterResponse((operationId, status, headers, body) -> {
            if (body instanceof Map) {
                Map<String, Object> copy = new java.util.LinkedHashMap<>((Map<String, Object>) body);
                copy.put("_op", operationId);
                copy.put("_status", status);
                return copy;
            }
            return null; // keep body unchanged
        })
        .build();
```

`beforeRequest` receives a mutable `RequestContext` (`operation`, `method`,
`url`, `headers`); editing `url`/`headers` rewrites the outgoing request.
`afterResponse` may return a replacement body (return `null` to keep it).

## Rate limiting and concurrency

```java
CrawloraClient client = CrawloraClient.builder()
        .rateLimit(10)
        .maxConcurrency(4)   // throttled to 10 rps / 4 in-flight
        .build();

queries.parallelStream().forEach(q -> client.bing().search(Map.of("q", q)));
```

## Response modes

```java
import net.crawlora.RequestOptions;

client.request("youtube-transcript", Map.of("id", "abc"),
        new RequestOptions().responseType("text"));   // String

Object stream = client.request("bing-search", Map.of("q", "x"),
        new RequestOptions().responseType("stream"));  // java.io.InputStream
```

`auto` (default) parses JSON when the response is JSON and returns text
otherwise.

## Custom transport (testing)

Implement the `Transport` functional interface and return a `TransportResponse`:

```java
import net.crawlora.*;

Transport fake = (method, url, headers, body, timeout) ->
        new TransportResponse(200, Map.of("content-type", "application/json"),
                "{\"data\":[]}".getBytes(java.nio.charset.StandardCharsets.UTF_8));

CrawloraClient client = CrawloraClient.builder().transport(fake).build();
```

## Etsy

```java
Object results = client.etsy().search(Map.of("q", "handmade mug"));
Object listing = client.etsy().listing(Map.of("id", "4474501681"));
Object shop = client.etsy().shop(Map.of("id", "gaguatelier"));
```

## Twitch And SoundCloud

```java
Object channel = client.twitch().channel(Map.of("login", "caedrel"));
Object streams = client.twitch().streams(Map.of("game", "league-of-legends", "limit", 20));
Object track = client.soundCloud().soundcloudTrack(Map.of("url", "https://soundcloud.com/artist/track-name"));
```

## Recipe Search in v1.53.0

Search AllRecipes through the generated client; the full endpoint contract is in [`operations.md`](operations.md).

```java
Object recipes = client.request("allrecipes-search", Map.of("q", "vegetarian pasta"));
```

## Racing, Golf, and Tennis in v1.53.0

The current contract includes NASCAR race schedules, PGA Tour player records, MotoGP riders, and WTA player and tournament data. See [`operations.md`](operations.md) for every operation.

```java
Object tracks = client.request("nascar-tracks", Map.of());
Object players = client.request("wta-player-search", Map.of("q", "Iga Swiatek"));
```


## Additional Platform Catalogs

Yahoo Flea catalog relation lookup:

```java
Object related = client.request("yahooflea-catalog-related-catalogs", Map.of("catalog_id", "catalog-id"));
```


```java
Object arenaClub = client.request("arenaclub-auction-wins", Map.of());
Object refurbished = client.request("backmarket-categories", Map.of("market", "us"));
Object beckett = client.request("beckett-pop-report-card", Map.of("master_item_id", 12345, "grade_value", "10"));
Object bunjang = client.request("bunjang-categories", Map.of());
Object cardTrader = client.request("cardtrader-blueprint", Map.of("id", 123, "game", "magic"));
Object collectr = client.request("collectr-filters", Map.of("kind", "categories"));
Object dlsite = client.request("dlsite-genres", Map.of("site", "maniax"));
Object kream = client.request("kream-brand-products", Map.of("slug", "brand-slug"));
Object vividSeats = client.request("vividseats-categories", Map.of("category_id", "2"));
Object auctions = client.request("yahooauctions-categories", Map.of());
Object flea = client.request("yahooflea-barter-fan-favorites", Map.of("q", "cards"));
Object yuyutei = client.request("yuyutei-card", Map.of("game", "ws", "set", "set-id", "card_id", "card-id"));
```

```java
Object crunchbase = client.request("crunchbase-filters", Map.of());
Object hackernews = client.request("hackernews-maxitem", Map.of());
Object kworb = client.request("kworb-radio", Map.of());
Object linkme = client.request("linkme-page", Map.of());
Object pillar = client.request("pillar-page", Map.of());
Object stan = client.request("stan-page", Map.of());
Object steamcharts = client.request("steamcharts-search", Map.of("q", "dota 2"));
Object taplink = client.request("taplink-page", Map.of());
Object tcdb = client.request("tcdb-card-of-the-day", Map.of());
```
