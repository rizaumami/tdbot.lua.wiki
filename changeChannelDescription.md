Changes information about the channel.  
Needs appropriate rights in the channel  

```lua
changeChannelDescription(channel_id, description)
```

Field|Type|Description  
-----|----|-----------  
`channel_id` | int32 | Identifier of the channel  
`description` | string | New channel description, 0-255 characters    

## Example

Changes information about the channel `1234567890` to "Just a test channel". 

```lua
changeChannelDescription(1234567890, 'Just a test channel')
```

Response:

```js
{
  _ = "ok"
}
```
