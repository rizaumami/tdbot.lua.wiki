Optimizes storage usage, i.e. deletes some files and return new storage usage statistics.  
Secret thumbnails can't be deleted.

```lua
optimizeStorage(size, ttl, count, immunity_delay, file_types, chat_ids, exclude_chat_ids, chat_limit)
```  

Field|Type|Description  
-----|----|-----------  
`size` | int53 | Limit on total size of files after deletion. Pass -1 to use default limit  
`ttl` | int32 | Limit on time passed since last access time (or creation time on some filesystems) to a file. Pass -1 to use default limit  
`count` | int32 | Limit on total count of files after deletion. Pass -1 to use default limit  
`immunity_delay` | int32 | Number of seconds after creation of a file, it can't be delited. Pass -1 to use default value  
`file_types` | vector<FileType> | If not empty, only files with given types are considered. By default, all types except thumbnails, profile photos, stickers and wallpapers are deleted  
`chat_ids` | vector<int53> | If not empty, only files from the given chats are considered. Use 0 as chat identifier to delete files not belonging to any chat, for example profile photos  
`exclude_chat_ids` | vector<int53> | If not empty, files from the given chats are exluded. Use 0 as chat identifier to exclude all files not belonging to any chat, for example profile photos  
`chat_limit` | int32 | Same as in getStorageStatistics. Affects only returned statistics    
