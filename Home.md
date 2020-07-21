# Nan0 v2 Wiki
### Builder Options
#### What are they?
Builder options help to compose the nan0 service as well as the nan0
clients. They are used to enable features for either the service or the
client. Some features only work when paired between service and client
(such as Secure, which enables security).

Lets see some options in action:
```go
server, err := builder.BuildNanoServer(
    // option 1: enable a write deadline, don't block on writes forever
    nan0.ToggleWriteDeadline(true),
    // option 2: the server will only understand the following messages
    nan0.AddMessageIdentities(
        new(nan0.Service),
        new(any.Any),
    ),
)
```

What if I want a secure server AND client connection?
```go
server, err := builder.BuildNanoServer(
    // option 1: add the messages it will understand (sending or receiving)
    nan0.AddMessageIdentity(new(some.ComplexResponseMsg)),
    // option 2: configure everything needed to secure ALL connections to me
    nan0.Secure,
)

//...

client, err := builder.BuildNanoClient(
    // option 1 & 2: add the messages it will understand (sending or receiving)
    nan0.AddMessageIdentity(new(some.SimpleMessage)),
    nan0.AddMessageIdentity(new(some.ComplexResponseMsg)),
    // option 3: configure security, without it, we can't talk to server
    nan0.Secure,
)
```

It's important to note that the options can occur in any order inside
the finalizer for our builder, no matter which finalizer you use. There
are at this time six finalizers:
#### TCP-based Finalizers
- **BuildNanoClient** (builds tcp clients)
- **BuildNanoDNS** (create auto-discovering tcp clients)
- **BuildNanoServer** (builds tcp servers)
#### Websocket-based Finalizers
- **BuildWebsocketClient** (builds websocket clients)
- **BuildWebsocketDNS** (create auto-discovering websocket clients)
- **BuildWebsocketServer** (builds websocket servers)

Each of these finalizers can take the following set of base options:
- **nan0.ServiceDiscovery** (flag, enables the service discovery protocols
  *\[servers\]*)
- **nan0.Insecure** (flag, disables security, unless followed by nan0.Secure
  *\[clients, servers, auto-clients\]*)
- **nan0.Secure** (flag, enables security *\[clients, servers,
  auto-clients\]*)
- **nan0.ToggleWriteDeadline(bool)** (func, enables or disables waiting
  indefinitely until we get a connection that writes *\[clients, servers,
  auto-clients\]*)
- **nan0.AddMessageIdentities(...proto.Message)** (func, provides the
  connection with a dictionary of protocol buffers that it understands
  for sending and receiving *\[clients, servers, auto-clients\]*)
- **nan0.AddMessageIdentity(proto.Message)** (func, singular version of the
  previous option *\[clients, servers, auto-clients\]*)
- **nan0.SendBuffer(int)** (func, sets the number of messages that can be
  sent simultaneously *\[clients, servers, auto-clients\]*)
- **nan0.ReceiveBuffer(int)** (func, sets the number of messages that can be
  read simultaneously *\[clients, servers, auto-clients\]*)

The DNS finalizers take one of two special options:
- **nan0.Default** (flag, default auto-client behavior which will block
  thread until a server broadcasts with *nan0.ServiceDiscovery*)
- **nan0.WithTimeout(time.Duration)** (method, enables a timeout that
  will expire the client's search for a server)

Finally special options are exclusive to websocket finalizers. These
options are not allowed to be used in the TCP finalizers:
- **nan0.SecureWs(TLSConfig)** (func, enable tls security; use
  "CertFile" and "KeyFile" to identify path of certificate and key pem
  files *\[server\]*; clients configure the tls.Config embedded struct
  *\[client, auto-client\]*)
- **nan0.AddOrigins(...string)** (func, add origin checks to websocket
  handler, strings parsed to urls *\[server\]*)
- **nan0.AppendOrigins(...\*url.URL)** (func, add origin checks to
  websocket, urls only *\[server\]*)
