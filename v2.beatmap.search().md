#### Filtered search beatmaps

## Authentication
```js
const { auth } = require('osu-api-extended');

```
```js
await auth.login_lazer(username, password);
```

## function
```js
await v2.beatmap.search()
```
## Parameters

| Parameter | Type | Description
| --------- | ---- | -----------
| query | ``string`` | search query, song ``title`` / ``artist``, ``stars``, ``bpm``, ``date`` and etc.
| general | ``string`` | ``converts`` or ``follows`` or ``recommended``