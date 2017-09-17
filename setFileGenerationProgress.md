Next part of a file was generated.  

```lua
setFileGenerationProgress(generation_id, size, local_size)
```

Field|Type|Description  
-----|----|-----------  
`generation_id` | int64 | Identifier of the generation process     
`size` | int32 | Full size of file in bytes, 0 if unknown.  
`local_size` | int32 | Number of bytes already generated. Negative number means that generation has failed and should be terminated   
