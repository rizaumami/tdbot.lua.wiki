Changes period of inactivity, after which the account of currently logged in user will be automatically deleted.  

```lua
changeAccountTtl(ttl)
```

Field|Type|Description  
-----|----|-----------  
`ttl` | accountTtl | New account TTL    

## Example

Changes period of inactivity of currently logged in user to 100 days.

```lua
changeAccountTtl(100)
```

Response:

```js
{
  _ = "ok"
}
```
