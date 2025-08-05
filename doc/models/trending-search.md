
# Trending Search

## Structure

`TrendingSearch`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Coins` | [`List<Coin1>`](../../doc/models/coin-1.md) | Optional | - | List<Coin1> getCoins() | setCoins(List<Coin1> coins) |
| `Nfts` | [`List<Nft1>`](../../doc/models/nft-1.md) | Optional | - | List<Nft1> getNfts() | setNfts(List<Nft1> nfts) |
| `Categories` | [`List<Categories2>`](../../doc/models/categories-2.md) | Optional | - | List<Categories2> getCategories() | setCategories(List<Categories2> categories) |

## Example (as JSON)

```json
{
  "coins": [
    {
      "id": "id0",
      "coin_id": 207.66,
      "name": "name0",
      "symbol": "symbol2",
      "market_cap_rank": 144.1
    },
    {
      "id": "id0",
      "coin_id": 207.66,
      "name": "name0",
      "symbol": "symbol2",
      "market_cap_rank": 144.1
    },
    {
      "id": "id0",
      "coin_id": 207.66,
      "name": "name0",
      "symbol": "symbol2",
      "market_cap_rank": 144.1
    }
  ],
  "nfts": [
    {
      "id": "id2",
      "name": "name2",
      "symbol": "symbol6",
      "thumb": "thumb0",
      "nft_contract_id": 123.72
    },
    {
      "id": "id2",
      "name": "name2",
      "symbol": "symbol6",
      "thumb": "thumb0",
      "nft_contract_id": 123.72
    }
  ],
  "categories": [
    {
      "id": 184.48,
      "name": "name8",
      "market_cap_1h_change": 72.34,
      "slug": "slug2",
      "coins_count": 25.9
    }
  ]
}
```

