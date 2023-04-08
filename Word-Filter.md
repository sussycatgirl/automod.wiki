AutoMod offers a basic word filter, which can be configured using `/botctl filter`.

Every word on the list can have a different filter strictness. The possible values are:

- ### `SOFT`
  This will only match full words. For example, the filter "bean" would match "I ate a bean", but not "I ate several beans". \
  This behavior will likely be changed in the future.
- ### `HARD`
  This will match every message including the filtered word as a substring. For example, the filter "car" matches "I like **car**s", but also "#admin-erp s**car**red my soul". \
  If no other option is provided, this is the default.
- ### `STRICT`
  This matches like "HARD" does, but does the following changes to the message beforehand:
  - All whitespaces are removed
  - Common lookalike characters are replaced, e.g. `1` => `i`, `@` => `a`. The full list of substitutions can be found [here](https://github.com/janderedev/automod/blob/master/bot/src/bot/modules/antispam.ts#L206).
  - If the filter is "sex", this will match "s3x" as well as "The car**s ex**ploded".

It should be noted that all matches are case insensitive, no matter the strictness level. Moderators are excluded from word filters.

After adding filters, you can check whether a message matches a filter using `/botctl filter test [phrase]`.