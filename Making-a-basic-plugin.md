**Note** *this tutorial assume that you know at least the basics of python and a bit of async programming, its not a python tutorial.*<br>
In this tutorial i'll cover how to make a basic BM plugin that logs `hello, bee!` to the log window on load and `bye,bee!` on unload.

so here's the finished plugin:

```python
from pluginSystem import Plugin, getLogger
from semver import VersionInfo

@Plugin(pluginid='myplugin', name='MyPlugin', version=VersionInfo.parse('1.0.0') )
class MyPlugin(PluginBase):

    logger = getLogger()

    async def load(self):
        self.logger.info('hello, bee!')
    async def unload(self):
        self.logger.info('bye, bee!')
```

lets break it down:

the first line imports the @Plugin decorator from the pluginsystem module, it is needed for BM to know that the class MyPlugin is actually a plugin.

the `@Plugin` decorator has three parameters, lets see them;<br>
- pluginid is the identifier of the plugin, it should be unique for every plugin and completely lowercase.<br>
- name is the name of the plugin, it can contain both uppercase and lowercase characters.<br>
- version is the version of the plugin, reserved for the future when a update system is implemented, can be omitted.<br>
<br>

```python
logger = getLogger()
```
this creates a logger object associated with this plugin and return it, this can be called from everywhere to get a logger object

the class MyPlugin has two async methods, `load` and `unload`, lets check `load` first;<br>
the coroutine `load` is called after the plugin object has been created, it should be used to start the plugin.<br>
`unload` on the other hand, instead of being called on plugin load is called un plugin _un_ load, so, for example, when BM is exited or the plugin is being reloaded, it should be used to save data and do clean up tasks.

there's one more method that BM will try to call, as it's not really needed, and it is:

```python
async def reload()
```
this method is called before a plugin is reloaded from disk and before unload is called.