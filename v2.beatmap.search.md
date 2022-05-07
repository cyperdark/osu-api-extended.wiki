#### Filtered search beatmaps

## Authentication
```js
const { auth } = require('osu-api-extended');

```
```js
await auth.login(client_id, client_secret);
```

## Function
```js
await v2.beatmap.search()
```
## Parameters

| Parameter | Type | Description
| --------- | ---- | -----------
| query | ``string`` | search query, song ``title`` / ``artist``, ``stars``, ``bpm``, ``date`` and etc.
| general | ``string`` | ``converts`` or ``follows`` or ``recommended``
| mode | ``string`` | ``osu`` or ``fruits`` or ``mania`` or ``taiko``
| section | ``string`` | ``ranked`` or ``qualified`` or ``loved`` or ``favourites`` or ``pending`` or ``graveyard`` or ``mine``
| genre | ``string`` | ``Unspecified`` or ``Video Game`` or ``Anime`` or ``Rock`` or ``Pop`` or ``Other`` or ``Novelty`` or ``Hip Hop`` or ``Electronic`` or ``Metal`` or ``Classical`` or ``Folk`` or ``Jazz``
| language | ``string`` | ``English`` or ``Chinese`` or ``French`` or ``German`` or ``Italian`` or ``Japanese`` or ``Korean`` or ``Spanish`` or ``Swedish`` or ``Russian`` or ``Polish`` or ``Instrumental`` or ``Unspecified`` or ``Other``
| include | ``string`` | ``video`` or ``storyboard``
| rank | ``string`` | ``XH`` or ``X`` or ``SH`` or ``S`` or ``A`` or ``B`` or ``C`` or ``D``
| nfsw | ``boolean`` | ``true`` or ``false``

## Response
```typescript
export interface response {
  beatmapsets: {
    artist: string;
    artist_unicode: string;
    covers: {
      cover: string;
      'cover@2x': string;
      card: string;
      'card@2x': string;
      list: string;
      'list@2x': string;
      slimcover: string;
      'slimcover@2x': string;
    };
    creator: string;
    favourite_count: number;
    id: number;
    nsfw: boolean;
    offset: number;
    play_count: number;
    preview_url: string;
    source: string;
    status: string;
    title: string;
    title_unicode: string;
    user_id: number;
    video: boolean;
    availability: {
      download_disabled: boolean;
    };
    bpm: number;
    can_be_hyped: boolean;
    discussion_enabled: boolean;
    discussion_locked: boolean;
    is_scoreable: boolean;
    last_updated: string;
    legacy_thread_url: string;
    nominations_summary: {
      current: number;
      required: number;
    };
    ranked: number;
    ranked_date: string;
    storyboard: boolean;
    submitted_date: string;
    tags: string;
    has_favourited: boolean;
    beatmaps: {
      beatmapset_id: number;
      difficulty_rating: number;
      id: number;
      mode: string;
      status: string;
      total_length: number;
      user_id: number;
      version: string;
      accuracy: number;
      ar: number;
      bpm: number;
      convert: boolean;
      count_circles: number;
      count_sliders: number;
      count_spinners: number;
      cs: number;
      deleted_at: object;
      drain: number;
      hit_length: number;
      is_scoreable: boolean;
      last_updated: string;
      mode_int: number;
      passcount: number;
      playcount: number;
      ranked: number;
      url: string;
      checksum: string;
      max_combo: number;
    }[];
    track_id?: number;
  }[];
  search: {
    sort: string;
  };
  recommended_difficulty: number;
  total: number;
  cursor: {
    approved_date: string;
    id: string;
  };
  cursor_string: string;
};
```