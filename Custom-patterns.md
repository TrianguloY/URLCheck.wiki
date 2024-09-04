The Patterns checker module allows you to create custom patterns and redirections that can even be applied automatically.

You can share them by copying the json, and use them by pasting it in the module settings inside the app.

Here is a list of user-generated patterns that you may find interesting:

***

[urlChecker-patternchecker-config](https://github.com/Raj9039852537/urlChecker-patternchecker-config): An external user-generated repository with multiple patterns.

***

Replace Fandom links with BreezeWiki, by [the-blank-x](https://github.com/the-blank-x). Uses the new field 'excludeRegex':
```json
"Fandom ➔ BreezeWiki": {
    "regex": "^https?:\/\/([a-z0-9-]+)\\.fandom\\.com\/(.*)",
    "excludeRegex": "^https?:\/\/www\\.fandom\\.com\/",
    "replacement": "https:\/\/breezewiki.com\/$1\/$2",
    "enabled": "false"
  }
```


***

Did you created other useful patterns and want to share them here? Just copy/paste it in a public place ([gist](https://gist.github.com/), any [pastebin](https://pastebin.com/)-related site, a blog...) and [tell us!](https://github.com/TrianguloY/UrlChecker/discussions/categories/show-and-tell) \
Or, upload them to [urlChecker-patternchecker-config](https://github.com/Raj9039852537/urlChecker-patternchecker-config)