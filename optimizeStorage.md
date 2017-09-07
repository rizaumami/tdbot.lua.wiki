Optimizes storage usage, i.e. deletes some files and return new storage usage statistics.  
Secret thumbnails can't be deleted  
@size Limit on total size of files after deletion.  
Pass -1 to use default limit  
@ttl Limit on time passed since last access time (or creation time on some filesystems) to a file.  
Pass -1 to use default limit  
@count Limit on total count of files after deletion.  
Pass -1 to use default limit  
@immunity_delay Number of seconds after creation of a file, it can't be delited.  
Pass -1 to use default value  
@file_types If not empty, only files with given types are considered.  
By default, all types except thumbnails, profile photos, stickers and wallpapers are deleted  
@chat_ids If not empty, only files from the given chats are considered.  
Use 0 as chat identifier to delete files not belonging to any chat, for example profile photos  
@exclude_chat_ids If not empty, files from the given chats are exluded.  
Use 0 as chat identifier to exclude all files not belonging to any chat, for example profile photos  
@chat_limit Same as in getStorageStatistics.  
Affects only returned statistics  
Field|Type|Description  
-----|----|-----------  
`size` | int53 |   
`ttl` | int32 |   
`count` | int32 |   
`immunity_delay` | int32 |   
`file_types` | vector<FileType> |   
`chat_ids` | vector<int53> |   
`exclude_chat_ids` | vector<int53> |   
`chat_limit` | int32|  
