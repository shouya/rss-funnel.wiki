The app base is the base url of the application (e.g. "https://rss-funnel-demo.fly.dev"). It is used in various parts of the application.

The app base is inferred in the following order:

1. If `RSS_FUNNEL_APP_BASE` environment variable is set, use it.
2. If `X-Forwarded-For` and `X-Forwarded-Proto` headers are both specified, use `{proto}://{host}/` as the base.
3. If `Host` is specified, use `{proto}://{host}/` as the base.

If your app runs behind a reversed proxy like traefik or caddy, then likely the `X-Forwarded-*` are set automatically and you do not need to set `RSS_FUNNEL_APP_BASE` manually.