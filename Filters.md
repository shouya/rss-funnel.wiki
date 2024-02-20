*NOTE: Rss-funnel is under rapid development. This document attempts to describe the up-to-date filters with the code in latest `master` branch. The described features here may not fully align with that of the latest released version.*

## Full Text (`full_text`)

This filter fetches the full HTML of the article from the article's `link` and fill it in the `content` field of the article.

Configuration type: Object

Properties:

- parallelism (optional, number): The number of parallel requests to make. Default to `20`.
- simplify (optional, boolean): Whether to simplify the HTML using [readability](https://github.com/kumabook/readability). Default to `false`.
- append_mode (optional, boolean): Whether to **append** the full text to the existing content. If not, the content is **replaced** with the full text. Default to `false`.
- keep_element (optional, string): Specify a selector to only keep the given element in the HTML.
- client (optional, [Client config][Client config]): you can specify special http settings for the request like setting Cookies or User-Agent.

## Simplify HTML (`simplify_html`)

This filter simplifies the HTML using [readability](https://github.com/kumabook/readability).

Configuration type: Object. Only an empty object without property is accepted.

## Remove HTML elements (`remove_element`)

This filter removes HTML elements matching the CSS selectors.

Configuration type: Array of strings. Each string is a CSS selector.

## Keep HTML elements (`keep_element`)

This filter keeps HTML elements matching the given CSS selector.

Configuration type: string. The string is a CSS selector.

## Split (`split`)

This filter splits one article into multiple ones. It is useful for splitting aggregated RSS feeds into individual articles (like [Hacker News Daily](https://www.daemonology.net/hn-daily/)).

Each article is split by the given CSS selector. You must specify the css selectors for various fields, including `title`, `link`, `content`, as well as `author`. The `author` field is optional.

Configuration type: Object

Properties:

- title (required, string): The CSS selector for the title.
- link (required, string): The CSS selector for the link.
- content (required, string): The CSS selector for the content.
- author (optional, string): The CSS selector for the author.

The selectors are evaluated against the article's HTML. There is an validation to ensure that all selectors match the same number of elements. Or else the unsplit article is returned.

## Sanitize text (`sanitize`)

This filter allows you to redact or replace text in the content of the articles. The operations are executed in the order specified.

Configuration type: Array of "operations".

Operations:

- `remove` (string): Remove the matched text.
- `remove_regex` (string): Remove the text matching the given regular expression.
- `replace` (object): Replace the matched text with the given string.
  - keys:
    - `from` (string): The text to replace.
    - `to` (string): The replacement.
- `replace_regex` (object): Replace the text matching the given regular expression with the given string.
  - keys:
    - `from` (string): The regular expression to match. Use `(?<name>...)` for named capture groups.
    - `to` (string): The replacement. Use `$name` to refer to the named captured groups. Or use `$1`, `$2`, etc. to refer to the groups by index.

## Keep_only/Discard Posts Filter (`keep_only` / `discard`)

The keep_only/discard filter enables users to selectively retain or discard posts based on specified keywords or patterns.

Configuration Type: Object

- field (optional, enum): One of `title`, `description`, or `any` (default: `any`). If `any` is chosen, the filter applies to both the title and description of a post.
- matches (string, or a list of strings): Regular expressions to match in the selected `field` of a post.
- contains (string, or a list of strings): Plain strings to identify in the selected `field` of a post.
- case_sensitive (optional, boolean): Specifies whether the matching should be case-sensitive or not (default: false).

For simple matching of non-regex keywords across any fields, users can directly specify the string or a list of strings as a short-hand. Example:

```yaml
- path: /show-or-ask-hn.xml source: <https://news.ycombinator.com/rss> filters:
  - discard:
    - crypto
    - blockchain
  - discard: openai
  - keep_only: field: title matches:
    - '<sup>Show</sup> HN:'
    - '<sup>Ask</sup> HN:'
    case_sensitive: true
```

This example demonstrates discarding posts containing the keywords "crypto" and "blockchain" while keeping only those with titles starts with "Show HN:" or "Ask HN:".

## Highlighter (`highlight`)

Highlight matching keywords or any regular expression patterns in the posts' description.

Configuration Type: Object

- keywords (optional, list of strings): A list of literal strings to match on. Either `keywords` or `patterns` must be specified.
- patterns (optional, list of strings): A list of regular expressions. Either `keywords` or `patterns` must be specified.
- bg_color (optional, string): The background color to the highlighted text (default: "#ffff00")

## Merge extra feed (`merge_feed`)

Merge articles from other feeds into the current feed. This is useful for merging multiple feeds into one.

Configuration type: Object or String

- source (required, string): The URL of the feed to merge.
- client (optional, [Client config][Client config]): you can specify special http settings for the request like setting Cookies or User-Agent.
- filters: (optional, list of filters): The filters to apply to the merged feed. The filters are applied in the order specified.

You can also specify the source as a string, in which case the source is the URL of the feed and no filters are applied.

Here's an example of merging multiple feeds:

``` yaml
- path: /merge.xml
  source: https://example.com/feed1.xml
  filters:
    - merge_feed: https://example.com/feed2.xml
    - merge_feed: https://example.com/feed3.xml
    - merge_feed:
        source: https://example.com/feed4.xml
        filters:
          - remove_element:
              - .ads
```

## JS (`js`)

This filter allows you to run arbitrary JS code to transform the articles. The JS runtime is built upon Fabrice Bellard's [QuickJS](https://bellard.org/quickjs/) (via [rquickjs](https://github.com/DelSkayn/rquickjs) lib).

Configuration type: string. The string is the JS code to run.

You must define either (or both) of the two global functions: `modify_feed` and `modify_post`.

### modify_feed

You can define a function named `modify_feed` that takes one argument: `feed`, where `feed` is the RSS feed. The function should return the updated `feed`.

Depending on the source's content_type, the feed's available fields are different. Check out either [Channel](https://docs.rs/rss/latest/rss/struct.Channel.html) or [Feed](https://docs.rs/atom_syndication/latest/atom_syndication/struct.Feed.html). Here's an example on updating a feed's title:

``` yaml
- path: /set-title.xml
  source: https://tokio.rs/_next/static/feed.xml
  filters:
    - js: |
        function modify_feed(feed) {
          feed.title = "My Modified Tokio Blog Feed"
          return feed;
        }
```

You can use this function to modify arbitrary fields in the feed or even add new posts.

### modify_post

More often you may want to run a filter on individual posts instead of the whole feed. In such case you can define a function named `modify_post` that takes two arguments: `feed` and `post`, where `feed` is the RSS feed and `post` is the article. The function should return the updated `post`. If you want to remove the article, return `null`.

The actual fields of `feed` and `post` can be found at:

- rss: [Channel](https://docs.rs/rss/latest/rss/struct.Channel.html), [Item](https://docs.rs/rss/latest/rss/struct.Item.html)
- atom: [Feed](https://docs.rs/atom_syndication/latest/atom_syndication/struct.Feed.html), [Entry](https://docs.rs/atom_syndication/latest/atom_syndication/struct.Entry.html)

It's best to print out the `feed` and `post` to see what fields are available. The sample `/inspect.xml` endpoint is useful for this purpose.

``` yaml
- path: /inspect.xml
  filters:
    - js: |
        function modify_post(feed, post) {
          post.content = `<pre>${JSON.stringify(post, null, 2)}</pre>`;
          return post;
        }
```

You can use `console.log(string)` function to print debugging info to the stdout.
