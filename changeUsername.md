Changes username of logged in user.  
If something changes, updateUser will be sent.  

```lua
changeUsername(username)
```

Field|Type|Description  
-----|----|-----------  
`username` | string | New value of username. Use empty string to remove username  

## Example

Changes username of logged in user to "@whatsinausername".  

```lua
changeUsername('whatsinausername')
```

Response:

```js
{
  _ = "ok"
}
```
