In this page you may find plugin documentation and examples

| docs |
| ------- |
|[[eventHandler]]|
|




TODO: finish this page

this is how a basic plugin looks:

```python
from pluginsystem import PluginBase

class Plugin(PluginBase):
    async def load(self):
        self.logger.info('load!')
    async def unload(self):
        self.logger.info('unload!')
```

there's a list of coroutines that BM calls on a plugin and that you may implement;

|methods|
|-------|
|[load](https://github.com/ENDERZOMBI102/BEE-manipulator/wiki/Plugins-docs#load)|
|[unload](https://github.com/ENDERZOMBI102/BEE-manipulator/wiki/Plugins-docs#unload)|
|[reload](https://github.com/ENDERZOMBI102/BEE-manipulator/wiki/Plugins-docs#reload)|
|[getEventHandler](https://github.com/ENDERZOMBI102/BEE-manipulator/wiki/Plugins-docs#getEventHandler)|


#### load
Called after the plugin has been instantiated, to finish up loading.
```
async def load():pass
```

#### unload
Called before the plugin is stopped and on unload.
```
async def unload():pass
```

#### reload
Called before the plugin is stopped on reload (and before unload).
```
async def reload():pass
```

#### getEventHandler
Called before load(), used to get the eventHandler.
```
async def geteventHandler():pass
```



<br>

##### `wx.GetTopLevelWindows()[0]`
returns the main UI window object