Searches for recently used hashtags by their prefix.

```lua
searchHashtags(prefix, limit)
```

Field|Type|Description  
-----|----|-----------  
`prefix` | string | Hashtag prefix to search for.    
`limit` | int32 | Maximum number of hashtags to be returned.

## Example

* Searches for recently used hashtags by their '#tandain' prefix.

  ```lua
  searchHashtags('tandain', 2)
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "hashtags",
    hashtags = {
      "tandain",
      "tandainaja"
    }
  }
  ```