List of events present in BEE Manipulator
-

This is the list of events you can connect to using the `wx.py.dispatcher.connect(event, callback)` function.
<!-- how events should be formatted in this page:
#### eventname
parameter:<br>
para0: description
para1: description
...
describe when is called
-->

#### RegisterMenus
parameters:

  1) MenuBar, a wx.MenuBar object that is pointing to the main BM menu bar

called when the BM part of the menu bar finished costructing

#### LogWindow
parameters:

  1) window, the logWindow object pointing

called when the log window finished costructing