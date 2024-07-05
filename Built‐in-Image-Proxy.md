Some websites refuse to load images unless certain conditions are met. There are a number of approaches, but most frequently used measures are:

- The web server validates the [Referer](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Referer) header. This is often found on websites where they only expect the image to load on their own sites. (Known as [Inline linking](https://en.wikipedia.org/wiki/Inline_linking))
- The web server blocks access from certain IP addresses.

RSS Funnel features a built-in image proxy to get around these limitations. Note the image proxy is not intended for generic uses so it doesn't include image editing feature or cache the result in any way.

To enable the image proxy, you should set the environment variable `RSS_FUNNEL_IMAGE_PROXY=1` before launching the app. The image proxy endpoint is found at `http(s)://your.rss-funnel.instance/_image`.

Query parameters:

- `url` (required): The url of the image. It should be url-encoded if it contains special characters.
- `proxy` (optional): If specified, request the image through this proxy. See [reqwest::Proxy](https://docs.rs/reqwest/latest/reqwest/struct.Proxy.html) for supported proxy types and format.
- `referer` (optional, default: `image_url`): The `referer` header field in the request to the image. Possible values:
  - `none`: No referer header.
  - `image_url`: The referer header is set to the image url.
  - `image_url_domain`: The referer header is set to the domain of the image url.
  - `transparent`: The referer header is set to the user's requesting referer field of the image proxy.
  - `transparent_domain`: The referer header is set to the user's requesting referer field of the image proxy.
  - (custom string): The referer header is set to the specified string.
- `user_agent` (optional, default: `transparent`): The `user-agent` header field in the request to the image. Possible values:
  - `none`: No user-agent header.
  - `transparent`: The user-agent header is set to the requesting user's requesting user-agent field to the image proxy.
  - (custom string): The user-agent header is set to the specified string.


