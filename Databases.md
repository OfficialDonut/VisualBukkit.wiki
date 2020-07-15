Note: This tutorial assumes that you are familiar with [SQL](https://www.w3schools.com/sql/).

To begin interacting with a database, you must first initialize the connections to it (this is typically done when the plugin enables).

![](https://i.imgur.com/r3EvkpF.png)

After initializing the database connections, the `Open Database Connection` statement can be used to open a connection and start executing SQL statements.

![](https://i.imgur.com/N1O0IbZ.png)

To get the result of query use the 'SQL Query Result Set' expression.

![](https://i.imgur.com/4wHarEs.png)

When creating SQL statements, `?` can be used as a placeholder and its value can be set with the `Set SQL Parameter` statement. Placeholders are especially important to use when dealing with player input in order to prevent SQL injection. Note that the parameter indices start at 1.

![](https://i.imgur.com/31btRy1.png)