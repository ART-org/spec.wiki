# ART spec

Definition of the ART spec

## ideas to expand
- [ ] https://www.sweetjs.org/
- [ ] Versioning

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

### Paradigms

This part dives more into specific coding styles and paradigms, but I believe even this can be consolidated using a good enough abstraction over all coding paradigms (at least the ones that I know of). When it comes to programming paradigms, there are two major ones that I'm aware of _Functional Programming_ and _Object Oriented Programming_. Of course there also other paradigms like _Aspect Oriented Programming_ etc. By having a single abstract form of the code, and only different ways to show it (possibly using some metadata that is relevant to design time and not run time), we can still keep the different paradigms, all existing on the same basic concepts. By having that, we can still program using different paradigms but reuse same pieces of code in other paradigms (that could just ignore the metadata relevant for other paradigms).

### Metadata

The last section touches on a subject that makes this idea extendible in many ways. In order to achieve certain features in design-time we may need to add more data on our abstract form of the code. This creates a basic separation between the data that is persisted and used by the runtime (which should be as clean as possible) to the data that is used by the development environment used by the developer. Compilers today already do that for us in some way. They remove comments (the most apparent form of metadata), optimize our code, remove syntactic sugar and more. We still have metadata spread in our code, and it is often removed by tools that we use to `make` our code (reference intended). By standardizing the way metadata is saved and accesses, tools (from IDEs to CLI tools) can access the metadata to perform complex design-time operations. Ecosystems can grow around a certain type of metadata without interfering with other metadata on the same piece of code, and of course all that wouldn't matter at all of the runtime, which has no need for the metadata (the metadata is defined as design-time data, if there is need for something from the metadata into the runtime, that could be created by relevant tools).

### Packaging and Modularity

_add section about not using files as a way to package symbols_


### Version Control

_add section about version control meant for code and not for files_