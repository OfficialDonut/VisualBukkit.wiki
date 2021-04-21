Variables are used to store a value and to later retrieve the stored value.

### Simple Variables
Simple variables are identified with a simple name. There are two types of simple variables: local and global. Simple local variables are "local" to the plugin component (command, event listener, etc.) in which they are used. For example, if you use a simple local variable in a command, the value will be reset each time the command runs. On the other hand, simple global variables will keep their value until the server stops.

![](https://i.imgur.com/u7URUkI.png)

### Complex Variables
Unlike simple local variables, complex variables are identified with a simple name along with an arbitrary list of objects. Furthermore, complex variables are global meaning their value will not be reset until the server stops. If you want the value of a complex variable to be saved across server restarts then change the variable's mode option to 'persistent'.

![](https://i.imgur.com/W95NfkL.png)