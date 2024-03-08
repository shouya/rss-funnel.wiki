### How to inspect the RSS feed without subscribing it in a RSS reader?

Use the Inspector UI! Visit http://127.0.0.1/ and you'll be redirected.

You can also use extensions like [rss preview](https://github.com/aureliendavid/rsspreview).

### Full-text doesn't work for my RSS reader

The full text is fetched into the [description](https://docs.rs/rss/latest/rss/struct.Item.html#structfield.description) field of an RSS item. However, if the [content](https://docs.rs/rss/latest/rss/struct.Item.html#structfield.content) field is present some RSS reader may render what's in `content` instead. To fix this, you can mask out the `content` field using a JS filter or replace its content with the `description` field:

```
      - js: |
          function modify_post(feed, post) {
            post.content = null;
            // Or,
            // post.content = post.description;
            return post;
          }
```
