Sets current network type.    
Can be called before authorization.    
Call to this method forces reopening of all network connections mitigating delay in switching between different networks, so it should be called whenever network is changed even network type remains the same.    
Network type is used to check if library can use network at all and for collecting detailed network data usage statistics  
  
Field|Type|Description  
-----|----|-----------  
`type` | NetworkType | New network type, defaults to networkTypeNone  


## Example

```js
{
  _ = "ok"
}
```
