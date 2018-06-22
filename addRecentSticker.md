Manually adds a new sticker to the list of recently used stickers.  
The new sticker is added to the top of the list.  
If the sticker was already in the list, it is removed from the list first.  
Only stickers belonging to a sticker set can be added to this list.

```lua
addRecentSticker(is_attached, sticker, callback, data)
```

Field|Type|Description  
-----|----|-----------  
`is_attached` | Bool | Pass true to add the sticker to the list of stickers recently attached to photo or video files; pass false to add the sticker to the list of recently sent stickers.
`sticker` | InputFile | Sticker file to add.

## Example

* Manually adds new sticker (with sticker id `13`) to the list of recently used stickers.

  ```lua
  addRecentSticker(0, 13)
  ```

  Response:

  ```js
  {
    ["@type"] = "ok"
  }
  ```
