Changes first and last names of logged in user.  
If something changes, updateUser will be sent  

```lua
changeName(first_name, last_name)
```

Field|Type|Description  
-----|----|-----------  
`first_name` | string | New value of user first name, 1-255 characters  
`last_name` | string | New value of optional user last name, 0-255 characters    

## Example 

Changes first name of loged in user to "Kuncen" and last names of logged in user to "Sepuh".  

```lua
changeName('Kuncen', 'Sepuh')
```

Response:

```js
{
  _ = "ok"
}
```
