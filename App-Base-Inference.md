The app base is the base url of the application (e.g. "https://rss-funnel-demo.fly.dev") used in various parts of the processing pipeline.

The app base is inferred in the following order:

1. If `RSS_FUNNEL_APP_BASE` environment variable is set, use it.
2. If `X-Forwarded-For` and `X-Forwarded-Proto` headers are both specified, use `{proto}://{host}/` as the base. These headers may be set at the reverse-proxy.

