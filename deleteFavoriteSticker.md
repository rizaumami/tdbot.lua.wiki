Removes a sticker from the list of favorite stickers.

```lua
deleteFavoriteSticker(sticker_file)
```

Field|Type|Description  
-----|----|-----------  
`sticker` | InputFile | Sticker file to delete from the list

## Example

* Removes a sticker which its `persistent_id` is `CAADBQADfwMAAlACfAGaLLFhuPCP4wI` from the list of favorite stickers.
  
  ```lua
  addFavoriteSticker('CAADBQADfwMAAlACfAGaLLFhuPCP4wI')
  ```
  
  Response:
  
  ```js
  {
    _ = "ok"
  }
  ```
  
