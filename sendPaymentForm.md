Sends filled payment form to the bot for the final verification  

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Chat identifier of the Invoice message   
`message_id` | int53 | Message identifier   
`order_info_id` | string | Identifier returned by ValidateOrderInfo or empty string   
`shipping_option_id` | string | Identifier of a chosen shipping option, if applicable   
`credentials` | InputCredentials | Credentials choosed by user for payment 
