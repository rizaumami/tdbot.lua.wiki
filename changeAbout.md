Changes about information of logged in user  

```lua
changeAbout(about)
```

Field|Type|Description  
-----|----|-----------  
`about` | string | New value of userFull.about, 0-70 characters without line feeds    


## Example

Changes about information of logged in user to "Just a test"

```lua
changeAbout('Just a test')
```

Response:

```js
{
  _ = "ok"
}
```
