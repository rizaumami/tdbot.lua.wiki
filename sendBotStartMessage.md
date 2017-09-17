Invites bot to a chat (if it is not in the chat) and send /start to it.  
Bot can't be invited to a private chat other than chat with the bot.  
Bots can't be invited to broadcast channel chats and secret chats.  
Returns sent message.  

```lua
sendBotStartMessage(botuser_id, chat_id, parameter)
```

Field|Type|Description  
-----|----|-----------  
`bot_user_id` | int32 | Identifier of the bot  
`chat_id` | int53 | Identifier of the chat  
`parameter` | string | Hidden parameter sent to bot for deep linking (https://api.telegram.org/bots#deep-linking)    
