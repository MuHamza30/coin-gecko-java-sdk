
# Exchange Data

## Structure

`ExchangeData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Optional | exchange name | String getName() | setName(String name) |
| `YearEstablished` | [`Double`](../../doc/models/precision-enum.md) | Optional | exchange established year | Double getYearEstablished() | setYearEstablished(Double yearEstablished) |
| `Country` | `String` | Optional | exchange incorporated country | String getCountry() | setCountry(String country) |
| `Description` | `String` | Optional | exchange description | String getDescription() | setDescription(String description) |
| `Url` | `String` | Optional | exchange website url | String getUrl() | setUrl(String url) |
| `Image` | `String` | Optional | exchange image url | String getImage() | setImage(String image) |
| `FacebookUrl` | `String` | Optional | exchange facebook url | String getFacebookUrl() | setFacebookUrl(String facebookUrl) |
| `RedditUrl` | `String` | Optional | exchange reddit url | String getRedditUrl() | setRedditUrl(String redditUrl) |
| `TelegramUrl` | `String` | Optional | exchange telegram url | String getTelegramUrl() | setTelegramUrl(String telegramUrl) |
| `SlackUrl` | `String` | Optional | exchange slack url | String getSlackUrl() | setSlackUrl(String slackUrl) |
| `OtherUrl1` | `String` | Optional | - | String getOtherUrl1() | setOtherUrl1(String otherUrl1) |
| `OtherUrl2` | `String` | Optional | - | String getOtherUrl2() | setOtherUrl2(String otherUrl2) |
| `TwitterHandle` | `String` | Optional | exchange twitter handle | String getTwitterHandle() | setTwitterHandle(String twitterHandle) |
| `HasTradingIncentive` | `Boolean` | Optional | exchange trading incentive | Boolean getHasTradingIncentive() | setHasTradingIncentive(Boolean hasTradingIncentive) |
| `Centralized` | `Boolean` | Optional | exchange type (true for centralized, false for decentralized) | Boolean getCentralized() | setCentralized(Boolean centralized) |
| `PublicNotice` | `String` | Optional | public notice for exchange | String getPublicNotice() | setPublicNotice(String publicNotice) |
| `AlertNotice` | `String` | Optional | alert notice for exchange | String getAlertNotice() | setAlertNotice(String alertNotice) |
| `TrustScore` | [`Double`](../../doc/models/precision-enum.md) | Optional | exchange trust score | Double getTrustScore() | setTrustScore(Double trustScore) |
| `TrustScoreRank` | [`Double`](../../doc/models/precision-enum.md) | Optional | exchange trust score rank | Double getTrustScoreRank() | setTrustScoreRank(Double trustScoreRank) |
| `TradeVolume24hBtc` | [`Double`](../../doc/models/precision-enum.md) | Optional | - | Double getTradeVolume24hBtc() | setTradeVolume24hBtc(Double tradeVolume24hBtc) |
| `Coins` | [`Double`](../../doc/models/precision-enum.md) | Optional | number of coins listed on the exchange | Double getCoins() | setCoins(Double coins) |
| `Pairs` | [`Double`](../../doc/models/precision-enum.md) | Optional | number of trading pairs on the exchange | Double getPairs() | setPairs(Double pairs) |
| `Tickers` | `List<Object>` | Optional | - | List<Object> getTickers() | setTickers(List<Object> tickers) |

## Example (as JSON)

```json
{
  "name": "Binance",
  "year_established": 2017.0,
  "country": "Cayman Islands",
  "description": "",
  "url": "https://www.binance.com/",
  "image": "https://assets.coingecko.com/markets/images/52/small/binance.jpg?1706864274",
  "facebook_url": "https://www.facebook.com/binanceexchange",
  "reddit_url": "https://www.reddit.com/r/binance/",
  "telegram_url": "",
  "slack_url": "",
  "other_url_1": "https://medium.com/binanceexchange",
  "other_url_2": "https://steemit.com/@binanceexchange",
  "twitter_handle": "binance",
  "has_trading_incentive": false,
  "centralized": true,
  "public_notice": "",
  "alert_notice": "",
  "trust_score": 9,
  "trust_score_rank": 6,
  "trade_volume_24h_btc": 207319.133772613,
  "coins": 384,
  "pairs": 1281,
  "tickers": [
    {
      "base": "BTC",
      "target": "USDT",
      "market": {
        "name": "Binance",
        "identifier": "binance",
        "has_trading_incentive": false,
        "logo": "https://assets.coingecko.com/markets/images/52/small/binance.jpg?1706864274"
      },
      "last": 69476,
      "volume": 20242.03975,
      "cost_to_move_up_usd": 19320706.3958517,
      "cost_to_move_down_usd": 16360235.3694131,
      "converted_last": {
        "btc": 1.000205,
        "eth": 20.291404,
        "usd": 69498
      },
      "converted_volume": {
        "btc": 20249,
        "eth": 410802,
        "usd": 1406996874
      },
      "trust_score": "green",
      "bid_ask_spread_percentage": 0.010014,
      "timestamp": "2024-04-08T04:02:01+00:00",
      "last_traded_at": "2024-04-08T04:02:01+00:00",
      "last_fetch_at": "2024-04-08T04:03:00+00:00",
      "is_anomaly": false,
      "is_stale": false,
      "trade_url": "https://www.binance.com/en/trade/BTC_USDT?ref=37754157",
      "token_info_url": null,
      "coin_id": "bitcoin",
      "target_coin_id": "tether"
    }
  ]
}
```

