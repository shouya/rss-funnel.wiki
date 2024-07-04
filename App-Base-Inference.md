The App base are inferred in the following order:

- If `RSS_FUNNEL_APP_BASE` environment variable is set, use it.
- If `X-Forwarded-For` and `X-Forwarded-Proto` headers are both specified, use `{proto}://{host}/` as the base. These headers may be set at the reverse-proxy.
