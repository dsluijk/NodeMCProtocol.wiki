Welcome to the NodeMCProtocol wiki!

This wiki covers everything to mod the module.

*Important:* Any variable function, or something else starting with an underscore are lower level, and are not recommenced to use if you can use normal variables.

#Object structure

The server variable returned by the setup is an object which gives access to every single function and variable of the server. This is a overview of these variables.

| Variable      | Use |
| ------------- |---------------|
| [mc.config](https://github.com/AtlasDev/NodeMCProtocol/wiki/Config) | Object holding config variables |
| **System variables** | *Do not use unless knowing what you are doing!* |
| [mc._net](https://github.com/AtlasDev/NodeMCProtocol/wiki/Net) | Manager of `mc._net.server` |
| [mc._net.server](https://nodejs.org/api/net.html#net_class_net_server) | Raw TCP `net` server |
| [mc._clients](https://github.com/AtlasDev/NodeMCProtocol/wiki/Clients) | Array of clients, NOT the same as players! |