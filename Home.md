#Welcome to the NodeMCProtocol wiki.

This wiki covers everything to mod the module.

*Important:* Any variable function, or something else starting with an underscore are lower level, and are not recommenced to use if you can use normal variables.

##Releasing
NodeMCprotocol uses a specific releasing protocol, with different stages.

#####Coding
A new feature is being coded by one or more coders in a branch. This could be any coder with interested, and does not need to be a recognized coder. This coder can open a pull request en the code has been written in the structure following the code rules **and** tests have been written for every single piece of code.

The automated tests will test the code immediately after the PR has been created. The PR will be closed without comments if the tests fail of if test coverage is not 100%. A recognized coder will check the code by hand when the tests have succeed. He will then merge the code into the `dev` branch.

######Branch naming
There is a standard format for branch naming to improve recognizing. this is the following:

##Recognized coders
Recognized coders are people with proven coding experience who keep the project organized. These are the people which can push a feature a branch up the line.

The current list of recognized coders is:
 * AtlasDev

##Object structure
The server variable returned by the setup is an object which gives access to every single function and variable of the server. This is a overview of these variables.

| Variable      | Use |
| ------------- |---------------|
| [mc.config](https://github.com/AtlasDev/NodeMCProtocol/wiki/Config) | Object holding config variables |
| **System variables** | *Do not use unless knowing what you are doing!* |
| [mc._net](https://github.com/AtlasDev/NodeMCProtocol/wiki/Net) | Manager of `mc._net.server` |
| [mc._net.server](https://nodejs.org/api/net.html#net_class_net_server) | Raw TCP `net` server |
| [mc._clients](https://github.com/AtlasDev/NodeMCProtocol/wiki/Clients) | Array of clients, NOT the same as players! |