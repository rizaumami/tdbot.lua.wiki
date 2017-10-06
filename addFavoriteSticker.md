Adds new sticker to the list of favorite stickers.  
New sticker is added to the beginning of the list.  
If the sticker is already in the list, at first it is removed from the list.  
Only stickers belonging to a sticker set can be added to the list.

```lua
addFavoriteSticker(sticker)
```

Field|Type|Description  
-----|----|-----------  
`sticker` | InputFile | Sticker file to add

## Example

Adds a sticker which its `persistent_id` is `CAADBQADfwMAAlACfAGaLLFhuPCP4wI` to the list of favorite stickers.

```lua
addFavoriteSticker('CAADBQADfwMAAlACfAGaLLFhuPCP4wI')
```

Response:

```js
{
  _ = "ok"
}
```
