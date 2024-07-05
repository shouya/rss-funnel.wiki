Some websites restrict image loading based on certain conditions. Common measures include:
- Validating the [Referer](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Referer) header, often to limit loading to their own sites (known as [Inline linking](https://en.wikipedia.org/wiki/Inline_linking))
- Blocking access from specific IP addresses

RSS Funnel provides a built-in image proxy to circumvent these limitations. This proxy is designed for specific use cases and doesn't include image editing or caching features.

## Enabling the Image Proxy

To enable the image proxy:
1. Set the environment variable `RSS_FUNNEL_IMAGE_PROXY=1` before launching the app
2. Access the proxy endpoint at `https://your.rss-funnel.instance/_image`

## Query Parameters

- `url` (required): The image URL
- `proxy` (optional): Specify a proxy for the image request (see [reqwest::Proxy](https://docs.rs/reqwest/latest/reqwest/struct.Proxy.html) for supported types and formats)
- `referer` (optional, default: `image_url`): The `referer` header for the image request
  - `none`: No referer header
  - `image_url`: Set to the image URL
  - `image_url_domain`: Set to the image URL's domain
  - `transparent`: Set to the user's requesting referer field
  - `transparent_domain`: Set to the domain of the user's requesting referer field
  - (custom string): Set to the specified string
- `user_agent` (optional, default: `transparent`): The `user-agent` header for the image request
  - `none`: No user-agent header
  - `transparent`: Set to the user's requesting user-agent field
  - (custom string): Set to the specified string

Please url-encode the fields if they contain special characters.

## Example Request

```
https://rss-funnel-demo.fly.dev/_image?url=https://upload.wikimedia.org/wikipedia/commons/8/8f/IPA_chart_2020.svg&referer=none
```

## Using built-in image proxy

You may often use the image proxy endpoint by specifying an `image_proxy` filter. The filter will transform all matching image sources to proxied url with the specified parameters. See [Filters] page for details.

If the image proxy does not satisfy your need and you want to use an external image proxy. You can still use the `image_proxy` filter with the `external` config specified.