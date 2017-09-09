Changes username of the channel.  
Needs creator privileges in the channel  

```lua
changeChannelUsername(channel_id, username)
```

Field|Type|Description  
-----|----|-----------  
`channel_id` | int32 | Identifier of the channel  
`username` | string | New value of username. Use empty string to remove username    

## Example 

Changes username of the channel `1234567890` to "@testchan".

```lua
changeChannelUsername(1234567890, 'testchan')
```

Response:

```js
{
  _ = "ok"
}
```
