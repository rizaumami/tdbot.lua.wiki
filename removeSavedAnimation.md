Removes an animation from the list of saved animations.

```lua
removeSavedAnimation(animation, callback, data)
```

Field|Type|Description  
-----|----|-----------  
`animation` | InputFile | Animation file to be removed.

## Example

* Remove animation id `212` from the list of saved animations.

  ```lua
  removeSavedAnimation(212)
  ```

  Response:

  ```js
  {
    ["@type"] = "ok"
  }
  ```

* Remove animation remote id `abytATfydt2896DSJg9` from the list of saved animations.

  ```lua
  removeSavedAnimation('abytATfydt2896DSJg9')
  ```

  Response:

  ```js
  {
    ["@type"] = "ok"
  }
  ```