Message with information about venue.

```lua
sendVenue(chat_id, reply_to_message_id, latitude, longitude, title, address, provider, id, disable_notification, from_background, reply_markup, callback, data)
```

Field|Type|Description  
-----|----|----------- 
`latitude` | double | Latitude of location in degrees as defined by sender
`longitude` | double | Longitude of location in degrees as defined by sender
`title` | string | Venue name as defined by sender
`address` | string | Venue address as defined by sender
`provider` | string | Provider of venue database as defined by sender. Only 'foursquare' need to be supported currently
`id` | string | Identifier of the venue in provider database as defined by sender
`chat_id` | int53 | Chat to send message
`reply_to_message_id` | int53 | Identifier of a message to reply to or 0
`disable_notification` | Bool | Pass true, to disable notification about the message, doesn't works in secret chats 
`from_background` | Bool | Pass true, if the message is sent from background
`reply_markup` | ReplyMarkup | Bots only. Markup for replying to message

## Example

```lua
```

Response:

```js
```
