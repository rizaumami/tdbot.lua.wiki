Informs that some trending sticker sets are viewed by the user.  

```lua
viewTrendingStickerSets(sticker_set_ids)
```

Field|Type|Description  
-----|----|-----------  
`sticker_set_ids` | vector<int64> | Identifiers of viewed trending sticker sets  

## Example
  
  * Informs that trending sticker sets `1153520807163461634`, `627702366434492422`, and `6052948949860359` are viewed by the user.  
  
  ```lua
  viewTrendingStickerSets({[0] = 1153520807163461634, 627702366434492422, 6052948949860359)
  ```
  
  Response:
  
  ```js
  {
    _ = "ok"
  }
  ```  
