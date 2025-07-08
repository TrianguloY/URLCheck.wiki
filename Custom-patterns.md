The Patterns checker module allows you to create custom patterns and redirections that can even be applied automatically.

You can share them by copying the json, and use them by pasting it in the module settings inside the app.
The full documentation for pattern creation can be found inside the app, in the JSON editor (at the top).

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
<summary>Twitter ➔ FxTwitter (and more)</summary>

Replaces Twitter / X links with [FxTwitter](https://github.com/FixTweet/FxTwitter).

Can also be changed to fixupx.com (shorter) or vxtwitter.com

```json
"Twitter ➔ FxTwitter": {
  "regex": "^https?://(?:[a-z0-9-]+\\.)?(?:twitter|x)\\.com/(\\w+/status/\\d+)",
  "replacement": "https://fxtwitter.com/$1"
}
```

More Twitter-related patterns here: https://gist.github.com/RuiNtD/fd56ead200a315262e27e8fbae062ae6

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

Note: other urls like 'kktiktok .com' may work too.

</details>



<details>
<summary>Instagram ➔ InstaFix</summary>

Replaces Instagram links with [InstaFix](https://github.com/Wikidepia/InstaFix).

```json
"Instagram ➔ InstaFix": {
  "regex": "^https?:\/\/(?:[a-z0-9-]+\\.)*?instagram.com\/(.*)",
  "replacement": "https:\/\/ddinstagram.com\/$1"
}
```

By [RuiNtD](https://github.com/RuiNtD).

Note: other urls like 'kkinstagram.com' may work too.

</details>



<details>
<summary>Search on Google</summary>

```json
"Search on google": {
    "encode": true,
    "regex": "^(.*)$",
    "replacement": "https:\/\/www.google.com\/search?q=$1"
  }

```

[Requested](https://github.com/TrianguloY/URLCheck/issues/377#issuecomment-2330159999) by [KorigamiK](https://github.com/KorigamiK), with fixes from [Bakr-Ali](https://github.com/Bakr-Ali)

</details>



<details>
<summary>Search on DuckDuckGo</summary>

```json
"Search on DuckDuckGo": {
    "encode": true,
    "regex": "^(.*)$",
    "replacement": "https:\/\/duckduckgo.com?q=$1"
  }

```

[Requested](https://github.com/TrianguloY/URLCheck/issues/377#issuecomment-2330159999) by [KorigamiK](https://github.com/KorigamiK), with fixes from [Bakr-Ali](https://github.com/Bakr-Ali)

</details>


<details>
<summary>Try to download using cobalt.tools</summary>

Download video or audio using [cobalt.tools](https://cobalt.tools/).

```json
"Try to download using cobalt.tools": {
    "regex": "^https?:\/\/(?!cobalt\\.tools)",
    "replacement": "https:\/\/cobalt.tools\/#$0"
}
```

Based on [suggestion](https://github.com/TrianguloY/UrlChecker/discussions/386) by [squeak9](https://github.com/squeak9)

</details>

<details>
<summary>Check with urlscan.io</summary>

Scan the url with [urlscan.io](https://urlscan.io/).

```json
"Check with urlscan.io": {
    "regex": "^https?:\/\/(?!urlscan\\.io)",
    "replacement": "https:\/\/urlscan.io\/#$0"
}
```

Based on [suggestion](https://github.com/TrianguloY/UrlChecker/issues/260#issuecomment-1880039527) by [Antsy4904](https://github.com/Antsy4904), (and rediscovered by [squeak9](https://github.com/squeak9))

</details>

<details>
<summary>Music Streaming Service to Songlink page</summary>

For https://odesli.co/

Spotify only (for now)

```json
"Spotify Track ➔ Song.link": {
  "regex": "^https?://(?:[a-z0-9-]+\\.)*?spotify.com/track/([a-zA-Z0-9]+)",
  "replacement": "https://song.link/s/$1"
},
"Spotify Album ➔ Album.link": {
  "regex": "^https?://(?:[a-z0-9-]+\\.)*?spotify.com/album/([a-zA-Z0-9]+)",
  "replacement": "https://album.link/s/$1"
}
```

By [shalva-an](https://github.com/shalva-an) (on https://github.com/TrianguloY/URLCheck/issues/422)

</details>

***

Did you created other useful patterns and want to share them here? Just copy/paste it in a public place ([gist](https://gist.github.com/), any [pastebin](https://pastebin.com/)-related site, a blog...) and [tell us!](https://github.com/TrianguloY/UrlChecker/discussions/categories/show-and-tell) \
Or, upload them to [urlChecker-patternchecker-config](https://github.com/Raj9039852537/urlChecker-patternchecker-config)