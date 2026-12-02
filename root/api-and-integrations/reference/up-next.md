---
leafwiki_id: fl-api-ref-up-next
leafwiki_title: Up Next
leafwiki_created_at: "2026-10-02T11:47:09.406032319Z"
leafwiki_updated_at: "2026-10-02T11:47:09.406032319Z"
leafwiki_creator_id: system
leafwiki_last_author_id: system
---
# Up Next

Your [Up Next](/library/up-next) wishlist. In the API it's called the **wishlist**.

## The wishlist item object

| Field | Notes |
|---|---|
| `id` | |
| `title`, `description`, `img`, `cover_image` | |
| `genre`, `dev`, `studio_country` | |
| `rel_date`, `rel_date_category` | See [release date precision](/api-and-integrations/conventions) |
| `steam_app_id`, `igdb_slug`, `igdb_id` | |
| `steam_link_confirmed` | Whether you'll play it on Steam. Defaults to `true`. If `false`, `steam_app_id` only identifies the store page, and moving the item into your games won't mark it as played on Steam |
| `sort_order` | Position in your list |
| `steam_tags` | `GET /wishlist` only: up to ten of the game's Steam user tags, as on [Games](/api-and-integrations/reference/games) |
| `is_public` | |
| `created_at` | |

---

## GET /wishlist

Your list, in your order.

## GET /wishlist/user/:username

Another user's list, in their order. Works without a key for profiles that are visible to you. Returns `{ "is_public": true, "items": [...] }`, or `{ "is_public": false, "items": [] }` when they haven't turned on **Make Up Next Public**. You always see your own. Each item has `id`, `title`, `description`, `img`, `cover_image`, `genre`, `dev`, `studio_country`, `rel_date`, `rel_date_category`, `steam_app_id`, `igdb_slug`, `igdb_id`, `created_at` and `steam_tags`. A profile you can't see returns `404`.

## POST /wishlist

Adds a game to the top of the list. Send `title` and any other fields above. Returns the new item.

```bash
curl -X POST https://api.froglog.co.uk/api/wishlist \
  -H "Authorization: Bearer flk_your_key_here" \
  -H "Content-Type: application/json" \
  -d '{"title": "Hollow Knight: Silksong", "steam_app_id": 1030300}'
```

Tip: use [`GET /search/fetch`](/api-and-integrations/reference/search) to fill in a game's details from its title first.

## PUT /wishlist/:id

Updates an item. **Replaces the whole item**: send every field. `cover_image` is only changed if you send it.

## DELETE /wishlist/:id

Removes an item. Returns `{ "success": true }`.

## POST /wishlist/reorder

```json
{ "ids": [9, 4, 12] }
```

Sets the order of your list, first to last. Returns `{ "success": true }`.

## POST /wishlist/:id/move-to-games

Moves an item into your games. Send the new game's fields, as for [`POST /games`](/api-and-integrations/reference/games): for example `start_date`, `hours_played`, `rating`, `session_tracking`. Anything you leave out comes from the item: its details, cover, platform, `is_public` and Steam link (as a store page only if `steam_link_confirmed` is `false`). Returns `{ "success": true, "game": {...} }`.

It's added exactly as `POST /games` would add it, except that if you already have the game, it's added as a replay of that one rather than returning `409`. Send `confirm_action: "attach"` to attach it to that game instead.

You can also add it with `POST /games` and its `up_next_id`, which is what the site does: that asks you first when you already have the game.

## POST /wishlist/:id/move-to-live-service

Moves an item into your live service games. Send `title` and any other fields. Returns the new live service game. `409` if you already have one with that title.

## POST /wishlist/sync-steam

**Deletes your whole list** and replaces it with your Steam wishlist. Needs Steam linked and your Steam wishlist public. Limited to 5 an hour.

Returns `{ "synced": 42, "total": 45 }`: how many games were added, out of how many on your Steam wishlist (duplicates are skipped).
