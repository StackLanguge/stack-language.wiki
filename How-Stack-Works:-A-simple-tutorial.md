**Stack**, being a stack oriented programming language, is quite different from most other languages.

Unlike in most languages, in Stack there are two main components.

1. Data

and

2. Words

**Data** is what in most other languages is called value. For example, numbers, strings, bools, and lists are all data. You write data in a Stack program the same way you do in most other programming languages. Strings are enclosed in double quotes `"this is a string`, numbers are written just like normal `3.14159` `123456789`, bools are written as lowercase `true` and `false`, and an empty list is written like `[]` (Currently, there are no list literals, but they are planned to come soon.) When Stack comes across data, it just adds it to the data stack to be used by a word.

The closest analogue to **Words** in traditional languages are functions, although there are some key differences. Functions have explicit inputs and outputs, while in Stack a words input and output is implicit. For example, in Python one could call a function like this: `eggs, ham = spam(1,"spam",3)` 

In Stack one would write the previous as `1 'spam' 3 spam` Note that there is no syntax for specifying the inputs or outputs of the word - the word pops off whatever input it needs from the stack, and pushes whatever output it produces back onto the stack. In this case, whatever output was stored in the eggs and ham variables in the Python version would have been pushed onto the stack in the Stack version.

**Hello, World!**

Here is a simple hello world program in Stack:

`'Hello, World!' print`

When run, this program prints the message "Hello, World!"

Let's trace through this example.

1. Stack finds the string 'Hello, World!'. Since a string is data, Stack pushes it onto the data stack.
2. Stack finds the print word. Since this is a word, Stack runs it. The print word takes one input off of the data stack, displays it, and pushes nothing onto the data stack for output.
3. This is the end of the program, so Stack is done.

**A Math Example**

Let's go through another example. This time, we will trace the program ` 1 2 + 4 * print`

1. Stack finds the number `1`. Since numbers are data, Stack pushes it onto the data stack.
2. Stack finds the number `2`. Since numbers are data, Stack again pushes it onto the data stack, which now looks like `1 2`
3. Stack finds the `+` word. Since this is a word, Stack executes it. The `+` word takes to numbers off of the stack, and pushes those two numbers added onto the stack. In this case, the inputs are `1` and `2`, and the output is `3`, which gets put onto the stack. The following diagram shows what happened to the stack:
**_Before + got run_**:
`1 2`
**_After + got run_**:
`3`
4. Stack finds the number `4`. Since numbers are data, Stack pushes it onto the data stack, which now looks like `3 4`
5. Stack finds the `*` word. Since this is a word, Stack executes it. The `*` word takes to numbers off of the stack, and pushes those two numbers added onto the stack. In this case, the inputs are `3` and `4`, and the output is `12`, which gets put onto the stack.
6. Stack finds the `print` word, which pops `12` from the stack and prints it.
7. The end of the program has been reached, and Stack is done.