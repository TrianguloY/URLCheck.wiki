# Twitter ➔ FxTwitter

Replaces Twitter / X links with [FxTwitter] \
Can also be changed to fixupx.com (shorter) or vxtwitter.com

```json
"Twitter ➔ FxTwitter": {
  "regex": "^https?://(?:[a-z0-9-]+\\.)*?(?:twitter|x).com/(.*)",
  "replacement": "https://fxtwitter.com/$1"
}
```

# TikTok ➔ VxTikTok

Replaces TikTok links with [vxtiktok]

```json
"TikTok ➔ VxTikTok": {
  "regex": "^https?://(?:[a-z0-9-]+\\.)*?tiktok.com/(.*)",
  "replacement": "https://vxtiktok.com/$1"
}
```

[fxtwitter]: https://github.com/FixTweet/FxTwitter
[vxtiktok]: https://github.com/dylanpdx/vxtiktok