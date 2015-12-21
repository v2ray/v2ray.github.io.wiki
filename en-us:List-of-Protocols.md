## Blackhole (Outbound)
Blackhole is an outbound protocol that blocks everything. Together with Routing, it can be used to limit access to some website.

**Name**：blackhole

**Configuration**：None

## Dokodemo-door (Inbound)
Dokodemo door is an inbound protocol that listen an local port and forward incoming connections to a certain port of given server, to achieve port forwarding.

**Name**：dokodemo-door

**Configuration**：
```javascript
{
  "address": "8.8.8.8",
  "port": 53,
  "network": "tcp",
  "timeout": 0
}
```
Where：
* address：the address of remote server; it may be IPv4, IPv6 or a domain name, with string type.
* port：the port of remote server, with numeric type
* network：the protocol type to forward; only TCP is supported for now.
* timeout：the timeout for incoming data in seconds; 0 means no limit.

## Freedom (Outbound)

Freedom is an outbound data protocol, and can be used to send regular TCP or UDP packets to arbitrary network destination.

**Name**：freedom

**Configuration**：None

## HTTP (Inbound)

(Not implemented yet)

## Socks (Inbound)
Socks is an inbound protocol, compatible with [Socks 4](http://ftp.icm.edu.pl/packages/socks/socks4/SOCKS4.protocol) 和 [Socks 5](http://ftp.icm.edu.pl/packages/socks/socks4/SOCKS4.protocol). Does not support Socks 4a yet.

**Name**：socks

**Configuration**：
```javascript
{
  "auth": "noauth",
  "accounts": [  // Valid wehn auth is "password"
    {"user": "my-username", "pass", "my-password"}
  ],
  "udp": false,
  "ip": "127.0.0.1",
  "timeout": 0
}
```
Where:
* auth: Authentication method for Socks protocol; supports "noauth" (anonymous) and "password" method.
* acounts: an array with each element as user account; username is designated by "user" while password is by "pass".
* udp: Whether to enable UDP support. true / false.
* ip: When enabling UDP, V2Ray need to know its own IP.
* timeout: the timeout for client to read data; 0 means unlimited.

## VMess (Inbound / Outbound)
[[VMess]] is an obfuscated transport protocol, with inbound and outbound component; usually used as a bridge between V2Ray server-side and client-side instance.

**Name**：vmess

**VMess Outbound Configuration**：
```javascript
{
  "vnext": [
    {
      "address": "127.0.0.1",
      "port": 37192,
      "users": [
        {"id": "27848739-7e62-4138-9fd3-098a63964b6b"}
      ]
    }
  ]
}
```

Where: 
* vnext: An array containing a series of server configuration. For each server:
  * address: Server address; supports IP address only
  * port: Server port
  * users: A set of users recognized by the remote server. For each user:
    * id: VMess user ID
    * level: User Level; may not have effect here.

**VMess Inbound Configuration**：
```javascript
{
  "clients": [
    {
      "id": "27848739-7e62-4138-9fd3-098a63964b6b",
      "level": 0
    },
    {
      "id": "3b129dec-72a3-4d28-aeee-028a0fe86e22",
      "level": 1
    }
  ],
}
```

Where:
* clients: A set of users recognized by this server. For each user:
  * id: VMess user ID
  * level: User Level
    * When level is `0`, the user is not trusted; V2Ray will impose strict limits to ensure safety.
    * When level is greater than `0`, the user is trusted. V2Ray will loosen the limits.
