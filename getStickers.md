Returns stickers from installed ordinary sticker sets corresponding to the given emoji.

```lua
getStickers(emoji, limit)
```  

Field|Type|Description  
-----|----|-----------  
`emoji` | string | String representation of emoji. If empty, returns all known stickers  
`limit` | int32 | Maximum number of stickers to return    

## Example

* Get `2` stickers from installed ordinary sticker sets corresponding to the "😧" emoji.
  
  ```lua
  getStickers('😧', 2)
  ```
  
  Response:
  
  ```js
  {
    _ = "stickers",
    stickers = {
      {
        _ = "sticker",
        emoji = "😧",
        height = 512,
        is_mask = false,
        set_id = "1842540969984001",
        sticker = {
          _ = "file",
          id = 498,
          is_being_downloaded = false,
          is_being_uploaded = false,
          local_size = 0,
          path = "",
          persistent_id = "CAADBQADRAADyIsGAAFtStkoP5sgQQI",
          remote_size = 50446,
          size = 50446
        },
        thumb = {
          _ = "photoSize",
          height = 128,
          photo = {
            _ = "file",
            id = 497,
            is_being_downloaded = false,
            is_being_uploaded = false,
            local_size = 0,
            path = "",
            persistent_id = "AAQFABPsyLEyAAShwwuRp_ZwHDtJAQABAg",
            remote_size = 7002,
            size = 7002
          },
          type = "m",
          width = 100
        },
        width = 400
      },
      [0] = {
        _ = "sticker",
        emoji = "😯",
        height = 512,
        is_mask = false,
        set_id = "1842540969984001",
        sticker = {
          _ = "file",
          id = 494,
          is_being_downloaded = false,
          is_being_uploaded = false,
          local_size = 0,
          path = "",
          persistent_id = "CAADBQADLwADyIsGAAHjj-PTeuEdBgI",
          remote_size = 30130,
          size = 30130
        },
        thumb = {
          _ = "photoSize",
          height = 128,
          photo = {
            _ = "file",
            id = 493,
            is_being_downloaded = false,
            is_being_uploaded = false,
            local_size = 0,
            path = "",
            persistent_id = "AAQFABMw0bEyAAS-lEIRmDebVDFKAQABAg",
            remote_size = 4470,
            size = 4470
          },
          type = "m",
          width = 67
        },
        width = 268
      }
    }
  }
  ```
