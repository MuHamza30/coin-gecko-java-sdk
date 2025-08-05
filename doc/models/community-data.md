
# Community Data

coin community data

## Structure

`CommunityData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `FacebookLikes` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin facebook likes | Double getFacebookLikes() | setFacebookLikes(Double facebookLikes) |
| `RedditAveragePosts48h` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin reddit average posts in 48 hours | Double getRedditAveragePosts48h() | setRedditAveragePosts48h(Double redditAveragePosts48h) |
| `RedditAverageComments48h` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin reddit average comments in 48 hours | Double getRedditAverageComments48h() | setRedditAverageComments48h(Double redditAverageComments48h) |
| `RedditSubscribers` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin reddit subscribers | Double getRedditSubscribers() | setRedditSubscribers(Double redditSubscribers) |
| `RedditAccountsActive48h` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin reddit active accounts in 48 hours | Double getRedditAccountsActive48h() | setRedditAccountsActive48h(Double redditAccountsActive48h) |
| `TelegramChannelUserCount` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin telegram channel user count | Double getTelegramChannelUserCount() | setTelegramChannelUserCount(Double telegramChannelUserCount) |

## Example (as JSON)

```json
{
  "facebook_likes": 229.36,
  "reddit_average_posts_48h": 177.42,
  "reddit_average_comments_48h": 46.94,
  "reddit_subscribers": 51.76,
  "reddit_accounts_active_48h": 154.58
}
```

