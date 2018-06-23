Deletes a supergroup or channel along with all messages in the corresponding chat.  
This will release the supergroup or channel username and remove all members; requires creator privileges in the supergroup or channel.  
Chats with more than 1000 members can't be deleted using this method.

```lua
deleteSupergroup(supergroup_id, callback, data)
```

Field|Type|Description  
-----|----|-----------  
`supergroup_id` | int32 | Identifier of the supergroup or channel.

## Example

* Deletes supergroup `1234567890`.

  ```lua
  deleteSupergroup(1234567890)
  ```

  Response:

  ```js
  {
    ["@type"] = "ok"
  }
  ```
