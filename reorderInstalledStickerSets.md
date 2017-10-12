Changes the order of installed sticker sets.

```lua
reorderInstalledStickerSets(ismasks, sticker_set_ids)
```  

Field|Type|Description  
-----|----|-----------  
`is_masks` | Bool | Pass true to change mask sticker sets order, pass false to change ordinary sticker sets order  
`sticker_set_ids` | vector<int64> | Identifiers of installed sticker sets in the new right order    

## Example

* Changes the order of installed sticker sets.

  ```lua
  reorderInstalledStickerSets(0, {[0] = 643524467607207955, 1842540969984001, 106963033770688513})
  ```
  
  Response:
  
  ```js
  {
    _ = "ok"
  }
  ```
