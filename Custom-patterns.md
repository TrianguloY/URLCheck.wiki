The Patterns checker module allows you to create custom patterns and redirections that can even be applied automatically.

You can share them by copying the json, and use them by pasting it in the module settings inside the app.

Here is a list of user-generated patterns that you may find interesting:

***

[urlChecker-patternchecker-config](https://github.com/Raj9039852537/urlChecker-patternchecker-config): An external user-generated repository with multiple patterns.

***


<details>
<summary>Fandom ➔ BreezWiki</summary>

Replace Fandom links with BreezeWiki.

Uses the new field 'excludeRegex':

```json
"Fandom ➔ BreezeWiki": {
    "regex": "^https?:\/\/([a-z0-9-]+)\\.fandom\\.com\/(.*)",
    "excludeRegex": "^https?:\/\/www\\.fandom\\.com\/",
    "replacement": "https:\/\/breezewiki.com\/$1\/$2",
    "enabled": "false"
  }
```

By [the-blank-x](https://github.com/the-blank-x)

</details>



<details>
<summary>Twitter ➔ FxTwitter</summary>

Replaces Twitter / X links with [FxTwitter](https://github.com/FixTweet/FxTwitter).

Can also be changed to fixupx.com (shorter) or vxtwitter.com

```json
"Twitter ➔ FxTwitter": {
  "regex": "^https?://(?:[a-z0-9-]+\\.)*?(?:twitter|x).com/(.*)",
  "replacement": "https://fxtwitter.com/$1"
}
```

By [RuiNtD](https://github.com/RuiNtD).

</details>



<details>
<summary>TikTok ➔ Vxtiktok</summary>

Replaces TikTok links with [vxtiktok](https://github.com/dylanpdx/vxtiktok).

```json
"TikTok ➔ VxTikTok": {
  "regex": "^https?://(?:[a-z0-9-]+\\.)*?tiktok.com/(.*)",
  "replacement": "https://vxtiktok.com/$1"
}
```

By [RuiNtD](https://github.com/RuiNtD).

</details>



<details>
<summary>Search on Google</summary>

```json
"Search on google": {
    "encode": true,
    "regex": ".*",
    "replacement": "https:\/\/www.google.com\/search?q=$0"
  }

```
</details>



<details>
<summary>Search on DuckDuckGo</summary>

```json
"Search on google": {
    "encode": true,
    "regex": ".*",
    "replacement": "https:\/\/duckduckgo.com?q=$0"
  }

```
</details>

***

Did you created other useful patterns and want to share them here? Just copy/paste it in a public place ([gist](https://gist.github.com/), any [pastebin](https://pastebin.com/)-related site, a blog...) and [tell us!](https://github.com/TrianguloY/UrlChecker/discussions/categories/show-and-tell) \
Or, upload them to [urlChecker-patternchecker-config](https://github.com/Raj9039852537/urlChecker-patternchecker-config)