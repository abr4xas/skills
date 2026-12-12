# Reading posts on X

Read a post through its oEmbed:

```bash
curl -sSL -A 'Mozilla/5.0' "https://publish.twitter.com/oembed?omit_script=1&url=https://x.com/<user>/status/<id>"
```

Strip the HTML from the `html` field: it holds the text, the author's name and handle, and the date.

A long post comes back cut with a trailing `…`. Read the full text from the FxTwitter API:

```bash
curl -sSL -A 'Mozilla/5.0' "https://api.fxtwitter.com/<user>/status/<id>"
```

The text is in `tweet.text`, the date in `tweet.created_at`. FxTwitter is a third party, so the brief still lists the post's x.com URL as the source.

When both fail, only the text before the `…` counts as read; the rest is `MISSING` until the user pastes it.

A `t.co` link closing the text is a quoted post or a link card: resolve it with `curl -sSI` and read its `location` header.
