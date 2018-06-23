Changes the first and last name of the current user.  
If something changes, `updateUser` will be sent.

```lua
changeName(first_name, last_name)
```

If something changes, updateUser will be sent.  

Field|Type|Description  
-----|----|-----------  
`first_name` | string | The new value of the first name for the user; 1-255 characters.
`last_name` | string | The new value of the optional last name for the user; 0-255 characters 

## Example

* Change currently logged in users first name to "Maman" and last name to "Suparman".

  ```lua
  changeName('Maman', 'Suparman')
  ```

  Response:

  ```js
  {
    ["@type"] = "ok"
  }
  ```