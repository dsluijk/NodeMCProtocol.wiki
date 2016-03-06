Welcome to the NodeMCProtocol wiki!

This wiki covers everything to mod the module.

#Object structure

The server variable returned by the setup is an object which gives access to every single function and variable of the server. This is a overview of these variables.

System variables are variables used on lower level. We do not want to hide them, but these are dangerous if you don't know what you are doing. There are no docs for them, but they are documented in the source. These variables are prefixed with an underscore ( _ ).

| Variable      | Use |
| ------------- |---------------|
| [mc.config](https://github.com/AtlasDev/NodeMCProtocol/wiki/Config) | Object holding config variables |
|  |  |
| **System variables** | *Do not use unless knowing what you are doing!* |
| mc._net | Raw TCP connection manager |
| mc._net.server | Net server |