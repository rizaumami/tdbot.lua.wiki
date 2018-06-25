Returns a list of sticker sets attached to a file. Currently only photos and videos can have attached sticker sets.

```lua
getAttachedStickerSets(file_id, callback, data)
```

Field|Type|Description  
-----|----|-----------  
`file_id` | int32 | File identifier    

## Example

* Get a list of sticker sets attached to a file id `123454321`.

  ```lua
  getAttachedStickerSets(123454321)
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "stickerSets",
    sets = {},
    total_count = 0
  }
  ```