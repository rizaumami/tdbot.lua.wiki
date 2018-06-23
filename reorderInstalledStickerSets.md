Changes the order of installed sticker sets.

```lua
reorderInstalledStickerSets(is_masks, sticker_set_ids, callback, data)
```  

Field|Type|Description  
-----|----|-----------  
`is_masks` | Bool | Pass true to change the order of mask sticker sets; pass false to change the order of ordinary sticker sets. 
`sticker_set_ids` | vector<int64> | Identifiers of installed sticker sets in the new correct order.

## Example

* Changes the order of installed sticker sets.

  ```lua
  reorderInstalledStickerSets(0, '{[0] = 643524467607207955, 1842540969984001, 106963033770688513}')
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "ok"
  }
  ```
