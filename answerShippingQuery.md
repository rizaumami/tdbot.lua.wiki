Bots only.  
Sets result of a shipping query.

```lua
answerShippingQuery(shipping_query_id, shipping_options, error_message)
```  

Field|Type|Description  
-----|----|-----------  
`shipping_query_id` | int64 | Identifier of the shipping query     
`shipping_options` | vector<shippingOption> | Available shipping options     
`error_message` | string | Error message, empty on success    
