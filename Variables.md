Variables are used to store a value and to later retrieve the stored value. In Visual Bukkit there are several different types of variables:
* Local
* Global
  * Non-persistent
  * Persistent

### Local Variables
Local variables are simple variables that are identified with a name.

![](https://i.imgur.com/Fl3YBA2.png)

This code sets the value of the variable `my cool variable` to 12345. Broadcasting the variable will display 12345 since that is its current value. The value could later be changed by setting the variable to something else, adding to it, removing from it, or deleting it entirely.

The scope of a local variable is the event/command in which it is used, meaning the variable will be deleted when the event/command has completed.

### Global Variables (non-persistent and persistent)
Unlike local variables, the scope of global variables is the entire plugin. Non-persistent variables will store their value while the server is running but they are deleted when the server stops. Persistent variables are the same as non-persistent variables but their value will be saved in the data.yml file when the server stops.

Global variables are also different than local variables because they are identified by any number of objects, not just a simple name.

![](https://i.imgur.com/VJO0SXO.png)

This code sets and broadcasts a persistent variable identified by 2 arguments: the string "money" and the event player.