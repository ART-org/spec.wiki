# ART spec

Definition of the ART spec

## Points

### Separating code UI from representation

Syntax of programming languages, is a UI over the abstract form of the code (the definitions themselves that define what the code does and how it operates).

#### Formatting
A good example of this is code formatting. Because when we write code, we use strings to represent the code, we can write the same code in different string representation of the same abstract form. And to solve that we create formatting rules, linters, formatters and more. Instead we could separate the code UI from it's abstract form, and have the abstract be displayed in any UI form we want, by some definition. There are tools today that help us in that area, like [Prettier](https://github.com/prettier/prettier), which produce the same formatting (UI) for the same abstract form the code. But if we just save the abstract form in our code repositories we can have tools like Prettier that will just show us the code in different configurations, and when we want to make a style change, we will only see a change in the style configuration and not in the code itself (preventing issues like styling commits that change nothing in how a piece of code works but still appear in our change logs and can create confusion).

### Single representation, many runtimes

An advantage of separating the syntax from the abstract representation of the code means we will no longer have fragmentation in the programming world because of programming language. This will lead us to focus on concepts instead of syntax. The amount of rewritw of the same logic in different programming languages is huge, and a lot of times the difference in the labgyages is syntax and not concepts. 

With a single representation of the code, we can have different runtimes that run the code in thier own unique way with the value that they provide. But if the representation stays declerative and not imperative at the runtime level, the same code could be run on different runtime to produce different results in performance, swcurity and other cross cutting concerna but not in logic. 

### Code sharing

Apart from the amount of rewrite we have between programming languages, they is also an enormous amount of rewrite within the same language and runtime. There could be a lot of reasons why that hapoens, including cloaed networks, human tendencies, the complexity of creqting a shareable lubrary, maintanence and more. But we can help solve those issues with corrent building blocks which are modular to the smallest of pieces withouts incurring any unnecessary dependencjes that might prevent us from using a piece of existing code. That would mean the abstract form of the code shoyld separate the dependencies from the logic of the code (even to the extreme) so that a piece of code woyld be reuseable in different scenarios without hacking or extreme effort from the consuming side. 

