##mc._net
**This is a low level object!**

This variable contains the raw [`net`](https://nodejs.org/api/net.html#net_class_net_server) server used to communicate with the Minecraft clients. [`mc._clients`](https://github.com/AtlasDev/NodeMCProtocol/wiki/Clients) contain the clients connected to this server. This object only contains the `net` server at `mc._net.server`.