##mc._clients
**This is a low level object!**

This is an array of clients, as defined below. Clients are NOT the same as a player. Please use players if possible!

####Client definition
A client is a native net [socket](https://nodejs.org/api/net.html#net_class_net_socket) object (with all the functions). with some extended functions.

**All of the variables should be treated like they are read-only!** You can really mess with the server if you change any variable.

| Variable      | Type | Use |
| ------------- | ------------- |---------------|
| client.state | String | Client state, the following are available: `handshake`, `status`, `login`, `play`.<br />This does not include `closed` , because the client will be deleted immediately after closing the connection. |
| client.uuid | String | [V4 uuid](https://en.wikipedia.org/wiki/Universally_unique_identifier#Version_4_.28random.29) to identify the client. |
| client.buff | Buffer | Buffer containing temporally stored raw TCP messages. |
| client.compressed | Boolean | Contains if the connection is compressed with [zlib](https://nodejs.org/api/zlib.html). |
| client.encrypted | Boolean | Contains if the connection is encrypted |
| client.encryptData | Object | Contains information for the encryption, only set if `encrypted` is `true`. This is sensitive information, but changes every session. |
| client.protocolVersion | Int | The protocol version used by the client |
| client.joiningHost | String | The host the client joined with (e.g. `localhost`) |
| client.joiningPort | Int | The port the client joined with (e.g. `25565`) |