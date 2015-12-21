This article describes the client configuration under Windows and Mac OS X system. If you're using V2Ray in a Linux desktop environment, please refer to [[en-us:Server Configuration]].

## Modifying the configuration file
### File location
* If you downloaded an official distribution of V2Ray, you may find the default configuration file `config.json` in the compressed archive. You can modify that file using any text editor.
* If you cloned the git repository, you can extract a copy of default configuration in [vpoint_socks_vmess.json](https://github.com/v2ray/v2ray-core/blob/master/release/config/vpoint_socks_vmess.json) .
 
The configuration file has the following format:
```javascript
{
  "port": 1080, // Listening port
  "log" : {
    "access": "" // Access log; currently only valid for server, so leave it blank for now
  },
  "inbound": {
    "protocol": "socks",  // Inbound protocol
    "settings": {
      "auth": "noauth", // Authentication method; currently only anonymous is supported
      "udp": false, // Please change to true to enable UDP forwarding
      "ip": "127.0.0.1" // If server A is not running in localhost, please change to its address correspondingly; otherwise UDP forwarding may not work properly.
    }
  },
  "outbound": {
    "protocol": "vmess", // Tunneling protocol; only this one is available for now
    "settings": {
      "vnext": [
        {
          "address": "127.0.0.1", // The address of server B; IPv4 or IPv6. Domain name is not supported.
          "port": 27183, // The listening port of server B; please change to other value correspondingly.
          "users": [
            // User IDs; must be also included in the server configuration.
            // For safety, please replace with your own IDs. You may use https://www.uuidgenerator.net/ to generate new IDs.
            {"id": "ad937d9d-6e23-4a5a-ba23-bce5092a7c51"}
          ]
        }
      ]
    }
  }
}
```

### Note
* V2Ray utilizes system time for user authentication. Please ensure the system clocks of machine A and B are properly synced (within a minute).
* JSON format does not support comments (those after "//"). Please remove them before using, otherwise V2Ray won't launch successfully.

## Running

1. Please save the configuration as `config.json` and place in the same folder as V2Ray program.
2. In Windows, double-click `V2Ray.exe` to run.
3. In Mac OS X, right-click `v2ray` file, and choose “Open With” -> “Terminal.app”

## Test Server Availability

curl -v --socks5-hostname 127.0.0.1:1080 https://www.google.com/

## Debug
Should you encounter any problem, please refer to [[en-us:Common Error Message]].