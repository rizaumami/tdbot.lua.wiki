Returns a list of installed sticker sets.

```lua
getInstalledStickerSets(is_masks, callback, data)
```  

Field|Type|Description  
-----|----|-----------  
`is_masks` | Bool | Pass true to return mask sticker sets; pass false to return ordinary sticker sets.   

## Example
  
* Get a list of installed sticker sets.
  
  ```lua
  getInstalledStickerSets(0)
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "stickerSets",
    sets = {
      {
        ["@type"] = "stickerSetInfo",
        covers = {},
        id = "1541480731950186501",
        is_archived = false,
        is_installed = true,
        is_masks = false,
        is_official = false,
        is_viewed = true,
        name = "Tahbul",
        size = 75,
        title = "TahuBulat"
      },
      {
        ["@type"] = "stickerSetInfo",
        covers = {},
        id = "283944415402131457",
        is_archived = false,
        is_installed = true,
        is_masks = false,
        is_official = false,
        is_viewed = true,
        name = "MeowZhuaComplete",
        size = 120,
        title = "Meow Zhua Zhua"
      },
      {
        ["@type"] = "stickerSetInfo",
        covers = {},
        id = "106963033770688513",
        is_archived = false,
        is_installed = true,
        is_masks = false,
        is_official = false,
        is_viewed = true,
        name = "kabayankababayan",
        size = 4,
        title = "kabayankababayan"
      },
      {
        ["@type"] = "stickerSetInfo",
        covers = {},
        id = "961295285223426",
        is_archived = false,
        is_installed = true,
        is_masks = false,
        is_official = false,
        is_viewed = true,
        name = "SuperPepe",
        size = 23,
        title = "Pepelicious"
      },
      {
        ["@type"] = "stickerSetInfo",
        covers = {},
        id = "822095790297055233",
        is_archived = false,
        is_installed = true,
        is_masks = false,
        is_official = false,
        is_viewed = true,
        name = "Artistboy",
        size = 25,
        title = "Pierre de Penciliere"
      },
      {
        ["@type"] = "stickerSetInfo",
        covers = {},
        id = "7173162320003073",
        is_archived = false,
        is_installed = true,
        is_masks = false,
        is_official = false,
        is_viewed = true,
        name = "Animals",
        size = 35,
        title = "Just zoo it! (@TrendingStickers)"
      },
      {
        ["@type"] = "stickerSetInfo",
        covers = {},
        id = "1842540969984001",
        is_archived = false,
        is_installed = true,
        is_masks = false,
        is_official = true,
        is_viewed = true,
        name = "TelegramGreatMinds",
        size = 50,
        title = "Great Minds"
      }
    },
    total_count = 7
  }
  ```
