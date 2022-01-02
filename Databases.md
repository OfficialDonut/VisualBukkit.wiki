To begin interacting with a database, you must first initialize it with `[SQL] Initialize Database`. This is typically done when the plugin enables.

![](https://i.imgur.com/eNYeFD3.png)

After initializing the database, use `[SQL] Open Database Connection` to open a connection and start executing SQL statements.

![](https://i.imgur.com/xZFe6g8.png)

To get the result of query use the `[SQL] Query Result Set` expression.

![](https://i.imgur.com/VOXU9RX.png)

When creating SQL statements, `?` can be used as a placeholder and its value can be set with `[SQL] Set Statement Parameter`. Placeholders are especially important to use when dealing with player input in order to prevent SQL injection. Note that the parameter indices start at 1 not 0.

![](https://i.imgur.com/OtOfD10.png)