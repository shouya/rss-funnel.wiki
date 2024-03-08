
## Remove gifs or ad elements

``` yaml
filters:
  - remove_element:
      - 'img[src$=".gif"]'
      - ".ad, .banner"
```

## Hacker News top links

``` yaml
- path: /hn-best.xml
  source: https://news.ycombinator.com/best
  note: Hacker News Top Links
  filters:
    - split:
        title_selector: ".titleline > a"
        link_selector: ".titleline > a"
        description_selector: "tr.athing + tr"
```

## Inspect all fields in a post

``` yaml
  - path: /inspect.xml
    note: Utility for inspecting RSS feeds
    filters:
      - modify_post: post.content = `<pre>${JSON.stringify(post, null, 2)}</pre>`;
```

Note you need to supply `?source=http://your-domain.com/feed.xml` in the query string if you omit the `source` field in the endpoint definition.

## Scan for magnet links and put into enclosure

``` yaml
filters:
  - js: |
      function find_magnet(text) {
        const regex = /\b(?<info_hash>[0-9a-fA-F]{40})\b/g;
        const match = regex.exec(text);
        if (match === null) {
          return null;
        }
        return `magnet:?xt=urn:btih:${match.groups.info_hash}`;
      }

      function modify_post(feed, post) {
        if (post.enclosures) {
          return post;
        }
        if (post.description === null) {
          return post;
        }
        const magnet = find_magnet(post.description);
        if (magnet === null) {
          return post;
        }
        post.enclosure = {
           url: magnet,
           mime_type: "application/x-bittorrent",
           length: '1337'
        };
        return post;
      }
```

## Subreddits post listing with comments

```yaml
  - path: /reddit-comments.xml
    source: https://www.reddit.com/r/selfhosted.rss
    filters:
      - modify_post: |
          // load comment from old reddit pages
          post.links[0].href = post.links[0].href.replace(/www\.reddit\.com/, "old.reddit.com");
      - full_text:
          append_mode: true
          keep_element: .nestedlisting.sitetable
      - remove_element:
          # the list of buttons like "permalink", "embed", etc.
          - ".flat-list.buttons"
          # the vote buttons
          - ".midcol.unvoted"
          # the expand "[+]" button
          - ".expand"
          # deleted comments
          - ".deleted.comment"
      - modify_post: |
          const dom = DOM.parse_document(post.content.value);
          for (const comment of dom.select("form.usertext")) {
            comment.set_outer_html(comment.inner_text());
          }
          post.content.value = dom.to_html();
```

Note that you can leave out the `source` field and supply any reddit's official rss via the `?source=` parameter. e.g. http://example.com/reddit-comments.xml?source=https://old.reddit.com/r/selfhosted/top/.rss.

## DeArrow YouTube feed

https://github.com/ajayyy/DeArrow is a crowdsourced database providing de-clickbait-ed YouTube title and thumbnail. The following config demonstrate the use of `fetch` API in `modify_post` to replace the YouTube feed's title and thumbnail.

```yaml
  - path: /kurtzgesagt-dearrow.xml
    source: https://www.youtube.com/feeds/videos.xml?channel_id=UCsXVk37bltHxD1rDPwtNM8Q
    filters:
      - modify_post: |
          const video_id = post.id.split(':').pop(); // video id is the last segment of the post's id
          const resp = await fetch(`https://sponsor.ajay.app/api/branding?videoID=${video_id}`);
          if (resp.status != 200) return;

          // update the title
          const [{title}] = resp.json().titles;
          post.title.value = title;

          // update the thumbnail
          const thumbnail = post.extensions.media.group.filter(g => g.name == 'media:group')[0].children.thumbnail[0];
          thumbnail.attrs.url = `https://dearrow-thumb.ajay.app/api/v1/getThumbnail?videoID=${video_id}`;
```

## Remove YouTube shorts

```yaml
  - path: /kurtzgesagt-dearrow.xml
    source: https://www.youtube.com/feeds/videos.xml?channel_id=UCsXVk37bltHxD1rDPwtNM8Q
    filters:
      - modify_post: |
          if (post.title.value.includes('#shorts')) {
            return null;
          }
```

## Aggregate feeds from multiple sources


```yaml
  - path: /rss-tool-releases.xml
    note: Merging multiple feeds into one
    source:
      format: rss
      title: RSS Tool Releases
      description: An aggregated feed of releases from various projects
    filters:
      - merge:
          source:
            - /github-release.xml?source=https://github.com/shouya/rss-funnel/releases
            - /github-release.xml?source=https://github.com/RSS-Bridge/rss-bridge/releases
      - convert_to: atom
      - merge:
          - https://selfh.st/releases/feed/latest/project/yarr.xml
          - https://selfh.st/releases/feed/latest/project/miniflux.xml
```