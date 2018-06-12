Sends a notification about user activity in a chat.

```lua
sendChatAction(chat_id, action, progress)
```

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Chat identifier  
`action` | ChatAction | The action description: `Typing`, `RecordingVideo`, `UploadingVideo`, `RecordingVoiceNote`, `UploadingVoiceNote`, `UploadingPhoto`, `UploadingDocument`, `ChoosingLocation`, `ChoosingContact`, `StartPlayingGame`, `RecordingVideoNote`, `UploadingVideoNote`, `Cancel`  

## Example

* Send a typing notification into chat `1234567890`.

  ```lua
  sendChatAction(1234567890, 'Typing')
  ```

  Response:

  ```js
  {
    ["@type"] = "ok"
  }
  ```
