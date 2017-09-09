Manually adds new sticker to the list of recently used stickers.  
New sticker is added to the beginning of the list.  
If the sticker is already in the list, at first it is removed from the list  

```lua
addRecentSticker(is_attached, sticker)
```

Field|Type|Description  
-----|----|-----------  
`is_attached` | Bool | Pass true to add the sticker to the list of stickers recently attached to photo or video files, pass false to add the sticker to the list of recently sent stickers.   
`sticker` | InputFile | Sticker file to add.

## Example

Manually adds new sticker (with sticker id `13`) to the list of recently used stickers.

```lua
addRecentSticker(0, 13)
```

Response:

```js
{
  _ = "ok"
}
```
