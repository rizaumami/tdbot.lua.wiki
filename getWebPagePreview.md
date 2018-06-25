Returns a web page preview by the text of the message.  
Do not call this function too often.  
Returns a 404 error if the web page has no preview.

```lua
getWebPagePreview(text, callback, data)
```  

Field|Type|Description  
-----|----|-----------  
`message_text` | string | Message text with formatting.

## Example
  
* Get web page preview by text of the message.  
  
  ```lua
  getWebPagePreview('http://m.gsmarena.com/xiaomi_google_android_one-news-26847.php')
  ```
  
  Response:
  
  ```js
  {
    _ = "webPage",
    author = "",
    description = "The Xiaomi Mi 5X might arrive in Indonesia with stock Android and an even lower price.",
    display_url = "gsmarena.com/xiaomi_google_android_one-news-26847.php",
    duration = 0,
    embed_height = 0,
    embed_type = "",
    embed_url = "",
    embed_width = 0,
    has_instant_view = false,
    photo = {
      _ = "photo",
      has_stickers = false,
      id = "532578423356850363",
      sizes = {
        {
          _ = "photoSize",
          height = 138,
          photo = {
            _ = "file",
            id = 23,
            is_being_downloaded = false,
            is_being_uploaded = false,
            local_size = 0,
            path = "",
            persistent_id = "AgADBAADuwABORtBGWQH9-dDCwWpSZGnQmMwAARvg5okahhtwza3AAIC",
            remote_size = 10941,
            size = 10941
          },
          type = "m",
          width = 320
        },
        {
          _ = "photoSize",
          height = 314,
          photo = {
            _ = "file",
            id = 24,
            is_being_downloaded = false,
            is_being_uploaded = false,
            local_size = 0,
            path = "",
            persistent_id = "AgADBAADuwABORtBGWQH9-dDCwWpSZGnQmMwAAQfxj5nYRuW7Te3AAIC",
            remote_size = 52926,
            size = 52926
          },
          type = "x",
          width = 728
        },
        [0] = {
          _ = "photoSize",
          height = 39,
          photo = {
            _ = "file",
            id = 22,
            is_being_downloaded = false,
            is_being_uploaded = false,
            local_size = 0,
            path = "",
            persistent_id = "AgADBAADuwABORtBGWQH9-dDCwWpSZGnQmMwAASpmNv3MtzPUDW3AAIC",
            remote_size = 985,
            size = 985
          },
          type = "s",
          width = 90
        }
      }
    },
    site_name = "GSMArena.com",
    title = "Xiaomi working with Google on next Android One smartphone",
    type = "article",
    url = "http://m.gsmarena.com/xiaomi_google_android_one-news-26847.php"
  }
  ```
  
