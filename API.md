### `GET` `/`
responses:
* `success`

### `POST` `/roleChance`
request:
responses:
* `error` - Bot internal error, not the API caller's fault
* `invguild` - Guild does not exist or bot is not in guild
* `invuser` - User does not exist or is not in specified guild
* `notlinked` - Bot is not linked to website for this guild
* `unauthorized` - Invalid API key