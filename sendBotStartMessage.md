Invites bot to a chat (if it is not in the chat) and send /start to it.  
Bot can't be invited to a private chat other than chat with the bot.  
Bots can't be invited to broadcast channel chats and secret chats.  
Returns sent message  
@bot_user_id Identifier of the bot  
@chat_id Identifier of the chat  
@parameter Hidden parameter sent to bot for deep linking (https://api.telegram.org/bots#deep-linking)  
Field|Type|Description  
-----|----|-----------  
`bot_user_id` | int32 |   
`chat_id` | int53 |   
`parameter` | string|  
