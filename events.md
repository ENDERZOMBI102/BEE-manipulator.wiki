<!-- how events should be formatted in this page:
#### eventname
parameter:<br>
para0: description
para1: description
...
describe when is called
-->
This is the list of events you can connect to using the `wx.py.dispatcher.connect(event, callback)` function.

an event in this list is setted up like this:
#### eventname

  - obj0: obj0 description

called on: when this event is triggered

List of events present in BEE Manipulator
-
#### RegisterEvent

  - RegisterHandler: a pluginSystem.Registerhandler object that can be used to register things

called on: main winodow finished costructing


#### LogWindow

  - window: the logWindow object pointing

called on: log window finished costructing

#### UnregisterMenu

  - menu: a string with the title of the menu to unregister

called on: called eventually by plugins