Manually adds new animation to the list of saved animations.  
New animation is added to the beginning of the list.  
If the animation is already in the list, at first it is removed from the list.  
Only non-secret video animations with MIME type "video/mp4" can be added to the list  

```lua
addSavedAnimation(animation)
```

Field|Type|Description  
-----|----|-----------  
`animation` | InputFile | Animation file to add. Only known to server animations (i.e. successfully sent via message) can be added to the list.  

## Example

Manually adds new animation (with animation id `17`) to the list of saved animations.  

```lua
addSavedAnimation(17)
```

Response:

```js
{
  _ = "ok"
}
```
