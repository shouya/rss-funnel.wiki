## Endpoint

The most important part of the configuration is the definition of endpoints. Each endpoint correspond to a RSS feed ready for consumption.

Properties:

- `path` (required): The path of the endpoint. The path should start with `/`.
- `note` (optional): A note for the endpoint. Only used for display purpose.
- `source` (optional): The source url of the RSS feed.
  - If not specified, you must specify `?source=<url>` query in the request. This allows for usages like applying same filters for different feeds.
  - If the source points to a HTML page, `rss-funnel` will try to generate a RSS feed from the page with a single article. You can then use `split` filter to split the single article into multiple articles. See [Cookbook: Hacker News Top Links](https://github.com/shouya/rss-funnel/wiki/Cookbook#hacker-news-top-links) for an example.
- `filters` (required): A list of filters to apply to the feed.
  - The feed from the `source` goes through the filters in the order specified. You can think of each filter as corresponding to a transformation on the `Feed`.
  - Each filter is specified as an YAML object with the singleton key being the name of the filter and the value being the configuration of the filter.
    - For example, in the filter definition: `- keep_element: .p_mainnew`
      - the filter's name is `keep_element`
      - the configuration is the string value `.p_mainnew`. Depending on the filter, the configuration can have different types.
  - The `Feed` object from the last filter is returned as the response.
- `client` (optional): The configuration for the HTTP client used to fetch the source like the user<sub>agent</sub>. See [Client config](https://github.com/shouya/rss-funnel/wiki/Client-config) for detail.

## Client

There are two places a request needs to be made to the remote servers:

- the initial fetch of the =source=
- in the =full_text= filter
- in the =merge_feed= filter

You may want to specify certain http config for these requests. You have to specify these config through the =client= field.

Here are all the fields you can use:

- timeout (optional, Duration): The timeout in each individual request. You can specify a string value like =20s= ([[https://docs.rs/duration-str/latest/duration_str/index.html][supported formats]]). Default to 10 seconds.
- user_agent (optional, String): The user agent used in fetching the url. Defaults to =rss-funnel/<version>=
- accept (optional, String)
- referer (optional, String)
- set_cookie (optional, String)
- assume_content_type (optional, String): assume the server returns this content_type. Useful for feeds whose server returns wrong content_type that prevents correct parsing.

## Source

TODO

## Filters

See [[Filters]].