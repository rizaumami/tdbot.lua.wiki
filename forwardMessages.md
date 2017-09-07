Forwards previously sent messages.  
Returns forwarded messages in the same order as message identifiers passed in message_ids.  
If message can't be forwarded, null will be returned instead of the message  

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Identifier of a chat to forward messages     
`from_chat_id` | int53 | Identifier of a chat to forward from  
`message_ids` | vector<int53> | Identifiers of messages to forward  
`disable_notification` | Bool | Pass true, to disable notification about the message, doesn't works if messages are forwarded to secret chat     
`from_background` | Bool | Pass true, if the message is sent from background  
