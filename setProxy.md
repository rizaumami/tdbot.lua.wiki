Sets the proxy server for network requests.  
Can be called before authorization.

```lua
setProxy(proxy, server, port, username, password, callback, data)
```  
  
Field|Type|Description  
-----|----|-----------  
`proxy` | string | Proxy server to use: `Empty` or `Socks5`. Specify null to remove the proxy server.
`server` | string | Proxy server IP address.
`port` | int32 | Server port.
`username` | string | Username for logging in.
`password` | string | Password for logging in.

## Example

* Sets a SOCKS5 proxy server for network requests. 

  ```lua
  setProxy('Socks5', 148.251.238.35, 1080)
  ```

  Response:

  ```js
  {
    ["@type"] = "ok"
  }
  ```
