---
leafwiki_id: fl-api-ref-activity
leafwiki_title: Activity
leafwiki_created_at: "2026-10-02T11:47:09.405032296Z"
leafwiki_updated_at: "2026-10-02T11:47:09.405032296Z"
leafwiki_creator_id: system
leafwiki_last_author_id: system
---
# Activity

The data behind the [Activity](/social/activity) page. Everything covers you and the people you follow, respecting their privacy settings.

## GET /activity

The activity feed, newest first.

| Query | Default | Notes |
|---|---|---|
| `page` | `1` | |
| `limit` | `30` | Up to 100 |
| `usernames` | all | Comma-separated usernames to include |
| `types` | all | Comma-separated activity types to include (see below) |

Activity types: `game_started`, `game_completed`, `game_dnf`, `review_added`, `session_logged`, `wishlist_added`, `list_created`, `list_games_added`, `list_liked`, `screenshots_uploaded`, `clips_uploaded`, `badge_earned`.

`id` is a string, unique across types. Four are grouped: `list_games_added`, `screenshots_uploaded` and `clips_uploaded` per list or game per day, and `badge_earned` per person per day, with `item_count` saying how many. `preview` is up to four image URLs (screenshot paths are relative to the API's address; list covers are full URLs), or `null`. `badge_earned` has `badge_label` (the newest that day) and a `game_type` of `badge`; `list_games_added` has `detail`, the game added when there's one; `list_liked` has `list_owner_username` and `list_owner_name`.

`session_logged` has `played_with`: the people who mirrored that session into their own FrogLog, oldest first, each with `username`, `display_username` and `nickname`, or `null` when nobody did. A mirrored copy isn't listed separately when its original session is in your feed too.

```json
{
  "activity": [
    {
      "id": "a9012",
      "type": "session_logged",
      "game_type": "game",
      "game_id": 12,
      "game_title": "Hades II",
      "parent_title": null,
      "session_id": 501,
      "session_hours": "2.5",
      "created_at": "2026-10-01T21:14:00.000Z",
      "username": "alex",
      "display_username": "Alex",
      "nickname": null,
      "avatar_url": "/uploads/avatars/…",
      "like_count": 2,
      "liked_by_me": false,
      "played_with": [{ "username": "sam", "display_username": "Sam", "nickname": null }]
    }
  ],
  "total": 340,
  "page": 1,
  "totalPages": 12
}
```

`nickname` is the nickname you've given that person, if any. `avatar_url` is a path on `https://api.froglog.co.uk`.

## GET /activity/online

Online Now: the people you follow, and who's playing what.

```json
[
  { "username": "alex", "displayUsername": "Alex", "avatarUrl": null, "online": true, "title": "Balatro", "platform": "steam", "startedAt": "2026-10-01T21:05:00.000Z", "lastSeenAt": null },
  { "username": "sam", "displayUsername": "Sam", "avatarUrl": null, "online": false, "title": null, "platform": null, "startedAt": null, "lastSeenAt": "2026-10-01T22:40:00.000Z" }
]
```

`startedAt` is when the current session began, for people who are online.

## GET /activity/trending

New From Friends: up to 9 games the people you follow have started or played in the last 7 days.

```json
[
  { "title": "Hades II", "img": "https://…", "igdbId": 278156, "inGames": false, "inUpNext": true, "playerCount": 2, "players": [{ "username": "alex", "displayUsername": "Alex", "avatarUrl": null }] }
]
```

`igdbId` is null for a game with no IGDB match. `inGames` and `inUpNext` say whether the game is already in your own Games (or Live Service) and Up Next.

## GET /activity/highlights

The Highlights leaderboards and totals for the last 7 days, the last 30 days and all time. The response is an object with one entry per tile. Field names follow the tiles described in [Activity](/social/activity).
