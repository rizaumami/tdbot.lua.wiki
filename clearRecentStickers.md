Clears list of recently used stickers.

```lua
clearRecentStickers(is_attached)
```  

Field|Type|Description  
-----|----|-----------  
`is_attached` | Bool | Pass true to clear list of stickers recently attached to photo or video files, pass false to clear the list of recently sent stickers    

## Example

Clear list of stickers recently attached to photo or video files.

```lua
clearRecentStickers(1)
```  

Response:

```js
{
  _ = "ok"
}
```
