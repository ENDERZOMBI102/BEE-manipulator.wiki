**Note** *this tutorial assume that you know at least the basics of python and a bit of async programming, its not a python tutorial.*<br>
In this tutorial i'll cover how to make a basic BM plugin that logs `hello, bee!` to the log window on load and `bye,bee!` on unload.

so here's the finished plugin:

```python
from pluginsystem import Plugin

@Plugin(pluginid='myplugin', name='MyPlugin', version='0', getLogger=True)
class MyPlugin(PluginBase):
    async def load(self):
        self.logger.info('hello, bee!')
    async def unload(self):
        self.logger.info('bye, bee!')
```

lets break it down:

the first line imports the @Plugin decorator from the pluginsystem module, it is needed for BM to know that the class MyPlugin is actually a plugin.

the @Plugin decorator has some parameters, lets see them;<br>
- pluginid is the identifier of the plugin, it should be unique for every plugin and all lowercase.<br>
- name is the name of the plugin, it may be duplicate znd may contain uppercase and lowercase characters.<br>
- version is the version of the plugin, reserved for the future.<br>
- getLogger is a bit special, as its not a needed parameter, its optional, by default its set to `False`, it creates a logger object that we can use for logging, the logger object is saved under `self.logger`<br>

the class MyPlugin has two async methods, `load` and `unload`, lets check `load` first;<br>
the coroutine `load` is called after the plugin object has been created, it should be used to start the plugin.<br>
`unload` on the other hand, instead of being called on plugin load is called un plugin _un_ load, so, for example, when BM is exited or the plugin is being reloaded, it should be used to save data and do finalizations.

there's two more methods that BM calls, or at least try to, as they're not really needed, and those are:

- reload
- getEventHandler


reload its called before a plugin is reloaded from disk, before unload is called.<br>
getEventHandler is called with a parameter, an [[eventHandler]] class object,it is shared for all plugins, its used to trigger and respond to events that BM has or that plugins may create.