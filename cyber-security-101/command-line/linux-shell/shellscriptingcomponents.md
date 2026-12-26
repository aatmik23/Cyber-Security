# Shell Scripting Components

## Overview

A shell script is a file of commands that the shell runs in order. Its main components are the shebang, variables, loops, conditional statements, and comments.

## Key Concepts

### The Shebang

The first line of the script is the shebang. It names the interpreter that should run the script. For Bash, it is:

```shell
#!/bin/bash
```

![Shebang line in GNU nano](../../assets/Pasted%20image%2020260802181846.png)

*Figure: The shebang `#!/bin/bash` at the top of the script in GNU nano.*

### Variables

Variables store values. The `read` command takes input from the user and stores it in a variable. In this example, `name` is the variable, and `$name` uses its value:

```shell
echo "hey,what's your name?"
read name
echo "welcome, $name"
```

![Script asking for a name and storing it in a variable](../../assets/Pasted%20image%2020260802182107.png)

*Figure: The script asks for a name, stores it with `read name`, and prints `welcome, $name`.*

Before running a script, make it executable with `chmod +x`:

```shell
chmod +x firsh_script.sh
```

![chmod +x firsh_script.sh command](../../assets/Pasted%20image%2020260802182205.png)

*Figure: `chmod +x firsh_script.sh` makes the script executable.*

Run the script with `./` before the script name. Without `./`, the shell searches for the script in the PATH environment variable, which contains directories other than the current one.

![Running firsh_script.sh and entering the name alex](../../assets/Pasted%20image%2020260802182236.png)

*Figure: Running `./firsh_script.sh`, entering `alex`, and getting `welcome, alex`.*

### Loops

A `for` loop repeats commands. This loop prints the numbers 1 to 10. `do` indicates the start of the loop code, and `done` indicates the end:

```shell
for i in {1..10};
do
echo $i
done
```

![For loop script printing numbers 1 to 10](../../assets/Pasted%20image%2020260802182634.png)

*Figure: A `for` loop over `{1..10}` that echoes each value of `$i`.*

![Loop script output showing numbers 1 to 10](../../assets/Pasted%20image%2020260802182709.png)

*Figure: Running `./loop_script.sh` prints the numbers 1 to 10.*

### Conditional Statements

An `if` statement starts a condition. `fi` is used to end the condition. This script welcomes the user only if the name is `stewart`:

```shell
echo "what is your name"
read name
if [ "$name" = "stewart" ]; then
        echo "welcome stewart"
else
        echo "sorry :("
fi
```

![Conditional script checking if the name is stewart](../../assets/Pasted%20image%2020260802183251.png)

*Figure: An `if`/`else` condition that checks whether `$name` equals `stewart`.*

![Condition script accepting stewart and rejecting aleex](../../assets/Pasted%20image%2020260802183331.png)

*Figure: The script prints `welcome stewart` for the correct name and `sorry :(` for `aleex`.*

### Comments

Comments start with `#`. They explain the code and are not executed:

```shell
# Defining the Interpreter
#!/bin/bash

# Asking the user to enter a value.
echo "Please enter your name first:"

# Storing the user input value in a variable.
read name
```

## Practical Steps / Commands

1. Write the script in an editor such as nano, starting with `#!/bin/bash`.
2. Make it executable: `chmod +x script.sh`
3. Run it from the current directory: `./script.sh`

## Key Takeaways

- The shebang names the interpreter for the script.
- `read` stores user input in a variable, and `$variable` uses the value.
- `for` loops run between `do` and `done`; conditions run between `if` and `fi`.
- Comments start with `#` and explain the code.
