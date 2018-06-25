Searches for ordinary sticker sets by looking for specified query in their title and name.  
Excludes installed sticker sets from the results.

```lua
searchStickerSets(query, callback, data)
```

Field|Type|Description  
-----|----|-----------  
`query` | string | Query to search for.

## Example

* Searches for ordinary sticker sets by looking for query "kabayan" in their title and name.

  ```lua
  searchStickerSets('kabayan')
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "stickerSets",
    sets = {},
    total_count = 0
  }
  ```

