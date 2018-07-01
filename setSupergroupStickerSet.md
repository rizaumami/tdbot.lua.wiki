Changes the sticker set of a supergroup; requires appropriate rights in the supergroup.

```lua
setSupergroupStickerSet(supergroup_id, sticker_set_id, callback, data)
```

Field|Type|Description  
-----|----|-----------  
`supergroup_id` | int32 | Identifier of the supergroup.
`sticker_set_id` | int64 | New value of the supergroup sticker set identifier. Use 0 to remove the supergroup sticker set.

## Example

* Changes the sticker set of a supergroup `1234567890` to `283944415402131457`.

  ```lua
  setSupergroupStickerSet(1234567890, 283944415402131457)
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "ok"
  }
  ```