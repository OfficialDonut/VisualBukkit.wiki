Loops are a programming construct used for iteration. In Visual Bukkit there are three types of loops:
* For Loop
* List Loop
* While Loop

### For Loop
A for loop is used to iterate a certain number of times. Use the `Loop Value` expression to get the loop number.

![](https://i.imgur.com/zQKks8J.png)

This code broadcasts "hello world" 5 times.

### List Loop
A list loop is used to loop through each value in a list. Use the `Loop Value` expression to get the current value of the loop.

![](https://i.imgur.com/nVh8bHX.png)

This code loops through all online players and messages "hello" to them.

### While Loop
A while loop will continuously loop while the value of the expression in the \<boolean\> slot is true. Be careful not to create an infinite loop i.e. a loop that never stops (it will freeze your server).

![](https://i.imgur.com/8VEwdEr.png)

This code loops while the value of the `number` variable is greater than 0. Once the variable reaches 0, the loop stops.

### Other Loop Statements
`Break Loop`  
Immediately stops the loop.

`Continue Loop`  
Advances the loop to the next iteration.