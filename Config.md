##mc.config
The config is where the settings for opperating the server are defined. these are the same format as [server.properties](http://minecraft.gamepedia.com/Server.properties), but in JSON format. The default one is found [here](https://github.com/AtlasDev/NodeMCProtocol/blob/master/lib/config.default.json).

The config is accable with `mc.config`. This includes changes given at startup.

Please do **not** modify the config at runtime, this will desync the settings.