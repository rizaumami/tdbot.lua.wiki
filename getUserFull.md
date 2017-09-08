Returns full information about a user by its identifier  

```lua
getUserFull(user_id)
```

Field|Type|Description  
-----|----|-----------  
`user_id` | int32 | User identifier    

**Response**

```js
{
  _ = "userFull",
  about = "It was nice to meet you too... And please don't PM me.",
  can_be_called = false,
  common_chat_count = 0,
  has_private_calls = false,
  is_blocked = false
}
```