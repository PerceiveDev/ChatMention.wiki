Configuring this plugin is actually super simple! This wiki page will walk you through the entire (short) process.

# Config structure
The structure of a "replacer" goes as follows:

    replaceName:
      type: "name highlighter"
      prefix: ""
      suffix: ""
      playerNamePrefix: ""
      playerNameSuffix: ""

The `type` is always `name highlighter`, but it is there so that we could expand in the future to other replacer types.

Prefix is what must come before the name for it to match. For example, if `prefix` is `@` and `suffix` is an empty string, then it would match `@SomePlayerName`. If for example `prefix` was `<` and `suffix` was `>`, then it would match `<SomePlayerName>`.

`playerNamePrefix` and `playerNameSuffix` are what it should insert before and after the player name. If the `prefix` is `@`, for example, and `playerNameSuffix` is set to `&a&o`, then all the text after an @mention of a player's name would be highlighted italic-green. The colors are only displayed for the person who was mentioned.

# Examples
    atMention:
      type: "name highlighter"
      prefix: "@"
      suffix: ""
      playerNamePrefix: "&4"
      playerNameSuffix: "&c&l"

For Bob, the message `Hello @Bob! How are you today?` would be translated to `Hello &4@Bob&c&l! How are you today?`

    warnings:
      type: "name highlighter"
      prefix: "!"
      suffix: "!"
      playerNamePrefix: "&c&l"
      playerNameSuffix: "&e&n"

This would match `Warning !Bob!, do that again and you will be banned!`, and would show as `Warning &c&l!Bob!&e&n, do that again and you will be banned!`