Toggles sender signatures messages sent in a channel; requires appropriate administrator rights in the channel.

```lua
toggleSupergroupSignMessages(supergroup_id, sign_messages, callback, data)
```

Field|Type|Description  
-----|----|----------- 
`supergroup_id` | int32 | Identifier of the channel.
`sign_messages` | Bool | New value of `sign_messages`. 


## Example

* Toggles on sender signatures messages sent in channel `1234567890`.

  ```lua
  toggleSupergroupSignMessages(1234567890, 1)
  ```

  Response:

  ```js
  {
    ["@type"] = "ok"
  }
  ```

* Toggles off sender signatures messages sent in channel `1234567890`.

  ```lua
  toggleSupergroupSignMessages(1234567890, 0)
  ```

  Response:

  ```js
  {
    ["@type"] = "ok"
  }
  ```