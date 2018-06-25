Returns emoji corresponding to a sticker.

```lua
getStickerEmojis(sticker, callback, data)
```  

Field|Type|Description  
-----|----|-----------  
`sticker` | InputFile | Sticker file identifier.

## Example

* Get emoji corresponding to sticker id `11223344556677889900`.

  ```lua
  getStickerEmojis(11223344556677889900)
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "stickerEmojis",
    emojis = {
      [0] = "😏"
    }
  }
  ```
