Changes status of the chat member, need appropriate privileges.  
This function is currently not suitable for adding new members to the chat, use addChatMember instead.  
Status will not be changed until chat state will be synchronized with the server.  
Status will not be changed if application is killed before it can send request to the server.

```lua
changeChatMemberStatus(chat_id, user_id, status, right, callback, data)
```  

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Chat identifier  
`user_id` | int32 | Identifier of the user to edit status  
`status` | ChatMemberStatus | New status of the member in the chat. `Creator`, `Administrator`, `Member`, `Left`, `Restricted`, `Banned`   

# Status
Provides information about status of a member in the chat

Status | Description
-------|------------ 
`chatMemberStatusCreator` | User is creator of the chat which has all administrator priviledges
`chatMemberStatusAdministrator` | User is a chat member with some additional priviledges. In groups, administrators can edit and delete other messages, add new members and ban unpriviledged members
`chatMemberStatusMember` | User is a member of the chat, but have no any additional privileges or restrictions
`chatMemberStatusLeft` | User is not a chat member
`chatMemberStatusRestricted` | User has some additional restrictions in the chat. Unsupported in group chats and broadcast channels
`chatMemberStatusBanned` | User was banned (and obviously is not a chat member) and can't return to the chat or view messages

# Rank

## `chatMemberStatusAdministrator`

Right | Type | Description
------|------|------------
`can_be_edited` | Bool | True, if current user has rights to edit administrator privileges of that user
`can_change_info` | Bool | True, if the administrator can change chat title, photo and other settings
`can_post_messages` | Bool | True, if the administrator can create channel posts, broadcast channels only
`can_edit_messages` | Bool | True, if the administrator can edit messages of other users, broadcast channels only
`can_delete_messages` | Bool | True, if the administrator can delete messages of other users
`can_invite_users` | Bool | True, if the administrator can invite new users to the chat
`can_restrict_members` | Bool | True, if the administrator can restrict, ban or unban chat members
`can_pin_messages` | Bool | True, if the administrator can pin messages, supergroup channels only
`can_promote_members` | Bool | True, if the administrator can add new administrators with a subset of his own privileges or demote administrators directly or indirectly promoted by him

## `chatMemberStatusRestricted`

Right | Type | Description
------|------|------------
`is_member` | Bool | True, if user is chat member
`restricted_until_date` | int32 | Date when the user will be unrestricted, 0 if never. Unix time. If user is restricted for more than 366 days or less than 30 seconds from the current time it considered to be restricted forever.
`can_send_messages` | Bool | True, if the user can send text messages, contacts, locations and venues
`can_send_media_messages` | Bool | True, if the user can send audios, documents, photos, videos, video notes and voice notes, implies can_send_messages
`can_send_other_messages` | Bool | True, if the user can send animations, games, stickers and use inline bots, implies can_send_media_messages
`can_add_web_page_previews` | Bool | True, if user may add web page preview to his messages, implies can_send_messages

## `chatMemberStatusBanned`

Right | Type | Description
------|------|------------
`banned_until_date` | int32 | Date when the user will be unbanned, 0 if never. Unix time. If user is banned for more than 366 days or less than 30 seconds from the current time it considered to be banned forever

## Example

* Changes `133780085` status, a member of chat `1234567890` to an administrator, without a right to promote another member.

  ```lua
  changeChatMemberStatus(1234567890, 133780085, 'Administrator', {1, 1, 1, 1, 1, 1, 1, 1, 0})
  ```
  
  Response:

  ```js
  {
    _ = "ok"
  }
  ```
  
* Restrict user `133780085` from send media and other messages for the next 1 hour.

  ```lua
  changeChatMemberStatus(1234567890, 133780085, 'Restricted', {1, msg.date+3600, 1, 0, 0, 1})
  ```
  
  Response:

  ```js
  {
    _ = "ok"
  }
  ```

* Change user `133780085` status to a member of `1234567890` chat.

  ```lua
  changeChatMemberStatus(1234567890, 133780085, 'Member')
  ```
  
  Response:

  ```js
  {
    _ = "ok"
  }
  ```

* Remove user `133780085` from chat `1234567890`.

  ```lua
  changeChatMemberStatus(1234567890, 133780085, 'Left')
  ```
  
  Response:

  ```js
  {
    _ = "ok"
  }
  ```
  
* Ban user `133780085` from chat `1234567890` for 1 day.

  ```lua
  changeChatMemberStatus(1234567890, 133780085, 'Banned', {msg.date+86400})
  ```
  
  Response:

  ```js
  {
    _ = "ok"
  }
  ```
