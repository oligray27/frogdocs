---
leafwiki_id: fl-api-ref-comments
leafwiki_title: Comments
leafwiki_created_at: "2026-12-25T00:01:03.638027016Z"
leafwiki_updated_at: "2026-12-25T00:01:03.638027016Z"
leafwiki_creator_id: system
leafwiki_last_author_id: system
---
# Comments

Read and write comments. See [Comments](/social/comments).

Comments belong to a **target type** and the target's ID:

| Target type | Comments on a… |
|---|---|
| `game` | Regular game, including its review |
| `live_service_game` | Live service game, including its review |
| `game_session` | Session on a regular game |
| `live_service_session` | Session on a live service game |
| `screenshot` | Screenshot |
| `clip` | Clip |
| `list` | List |

Private things can't have comments, even for their owner.

## The comment object

| Field | Notes |
|---|---|
| `id` | |
| `parent_id` | The comment this replies to, or `null` |
| `body` | The text. `null` if a moderator has hidden it. |
| `mentions` | The people tagged in it |
| `tagged_me` | Whether you're one of them |
| `created_at`, `edited_at` | `edited_at` is `null` if it hasn't been edited |
| `deleted` | `true` for a deleted comment that still has replies. Its `author` is `null`. |
| `author` | `{ username, display_username, nickname, avatar_url }` |
| `is_mine`, `can_delete` | |
| `like_count`, `liked_by_me` | Like a comment with the `comment` target type. See [Likes](/api-and-integrations/reference/likes). |

## GET /comments/:targetType/:targetId

Top-level comments, oldest first.

| Query | Default | Notes |
|---|---|---|
| `limit` | `20` | Up to 50 |
| `after` | | The `next` value from the page before |

```json
{
  "comments": [
    {
      "id": 91,
      "parent_id": null,
      "body": "That boss took me a week",
      "author": { "username": "alex", "display_username": "Alex", "nickname": null, "avatar_url": null },
      "like_count": 2,
      "liked_by_me": false,
      "reply_count": 1,
      "replies": [],
      "replies_next": null
    }
  ],
  "next": null,
  "can_comment": true,
  "cannot_comment_reason": null
}
```

The example leaves out some fields. Each comment comes with its first 3 `replies`. If there are more, `replies_next` is set.

## GET /comments/:id/replies

The rest of a comment's replies: `{ "replies": [...], "next": null }`. Pass `replies_next` as `after`. Takes `limit` too.

## POST /comments/:targetType/:targetId

Adds a comment and returns it.

| Field | Notes |
|---|---|
| `body` | 1 to 1,000 characters |
| `parent_id` | Optional: the comment to reply to. Replying to a reply adds it to the same top-level comment. |

```bash
curl -X POST https://api.froglog.co.uk/api/comments/screenshot/84 \
  -H "Authorization: Bearer flk_your_key_here" \
  -H "Content-Type: application/json" \
  -d '{ "body": "Great shot" }'
```

`403` if the owner doesn't let you comment. You can post up to 30 comments every 10 minutes.

## PATCH /comments/:id

Changes the `body` of one of your comments and returns it.

## DELETE /comments/:id

Deletes one of your comments, or any comment on something of yours. Returns `{ "success": true }`.
