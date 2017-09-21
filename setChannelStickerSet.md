Changes sticker set of the channel.
Needs appropriate rights in the channel.

```lua
setChannelStickerSet(channel_id, sticker_set_id)
```  

Field|Type|Description  
-----|----|----------- 
`channel_id` | int32 | Identifier of the channel
`sticker_set_id` | int64 | New value of channel sticker set identifier. Use 0 to remove channel sticker set

## Example
  
  * Set sticker set of the channel `1234567890` to sticker set `106963033770688513`.
  
  ```lua
  setChannelStickerSet(1234567890, 106963033770688513)
  ```
  
  Response:
  
  ```js
  {
    _ = "ok"
  }
  ```
