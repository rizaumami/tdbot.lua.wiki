Removes a hashtag from the list of recently used hashtags.

```lua
removeRecentHashtag(hashtag, callback, data)
```

Field|Type|Description  
-----|----|-----------  
`hashtag` | string | Hashtag to delete.

## Example

* Removes hashtag "tandain" from the list of recently used hashtags.

  ```lua
  removeRecentHashtag('tandain')
  ```

  Response:

  ```js
  {
    ["@type"] = "ok"
  }
  ```