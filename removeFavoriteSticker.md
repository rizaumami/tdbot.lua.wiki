Removes a sticker from the list of favorite stickers.

```lua
removeFavoriteSticker(sticker, callback, data)
```  

Field|Type|Description  
-----|----|-----------  
`sticker` | InputFile | Sticker file to delete from the list.

## Example

* Removes sticker id `1234567890` from the list of favorite stickers.

  ```lua
  removeFavoriteSticker(1234567890)
  ```  

  Response:

  ```js
  {
    ["@type"] = "ok"
  }
  ```
