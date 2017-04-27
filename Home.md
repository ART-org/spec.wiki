# ART spec

Definition of the ART spec

## Points

### Separating code UI from representation

Syntax of programming languages, is a UI over the abstract form of the code (the definitions themselves that define what the code does and how it operates).

#### Formatting
A good example of this is code formatting. Because when we write code, we use strings to represent the code, we can write the same code in different string representation of the same abstract form. And to solve that we create formatting rules, linters, formatters and more. Instead we could separate the code UI from it's abstract form, and have the abstract be displayed in any UI form we want, by some definition. There are tools today that help us in that area, like [Prettier](https://github.com/prettier/prettier), which produce the same formatting (UI) for the same abstract form the code. But if we just save the abstract form in our code repositories we can have tools like Prettier that will just show us the code in different configurations, and when we want to make a style change, we will only see a change in the style configuration and not in the code itself (preventing issues like styling commits that change nothing in how a piece of code works but still appear in our change logs and can create confusion).