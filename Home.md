<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### Musings

![Robin's Egg](docs/images/RobinEgg.jpg)
> "From gentle stirrings 'neath turquoise shell, springs complexity beyond Imagination" —Derk

### Welcome
You have arrived at version 2 of the _Bali Virtual Machine™_ project.  This project provides an API
into a scalable set of virtual processors that run the
[compiled](https://github.com/craterdog-bali/js-bali-type-compiler/wiki) type bytecode associated with a
procedure on a document that is an instance of the compiled type.  The virtual machine is built using the
[_Bali Component Framework™_](https://github.com/craterdog-bali/js-bali-component-framework/wiki) which
supports all of the elemental and composite component types.

![Pyramid](docs/images/BaliPyramid.png)

Whereas [notarized documents](https://github.com/craterdog-bali/js-bali-digital-notary/wiki/Notarized-Documents)
provide the _structural_ aspects of the
[_Bali Nebula™_](https://github.com/craterdog-bali/js-bali-nebula-api), the virtual machine provides the
_procedural_ aspects.
[Bali Document Notation™](https://github.com/craterdog-bali/js-bali-component-framework/wiki/Document-Notation)
allows us to capture both concepts in a formal programming language that can then be compiled into specific
document _types_ that define what the virtual machine should do when specific types of _messages_ are received
by components that are _instances_ of that document type.

### Requisite "Hello World!" Example
Even though we will never be writing assembly language for the Bali Virtual Machine™ directly, the following
example shows the machine instructions that implement a "Hello World!" example.
```
1.PublishStatement:
NOTE --Save the name of the global event bag.
PUSH LITERAL `/bali/vm/events/v1`
SAVE VARIABLE $bag-1
NOTE --Publish an event to the global event bag.
PUSH LITERAL `"Hello World!"`
SAVE MESSAGE $bag-1
```

### Instruction Set
There are only eight types of instructions in the Bali Virtual Machine™ instruction set. It was designed
to be simple and operates at a higher level of abstraction than most virtual machine instruction sets.
 * `JUMP` - move the address pointer to the specified address either conditionally or unconditionally.
 * `PUSH` - pushes an item (handler, literal, constant, or argument) onto the stack.
 * `PULL` - pulls the top item (handler, component, result, or exception) off of the stack.
 * `LOAD` - loads onto the stack an item from the environment (variable, document, contract, or message).
 * `SAVE` - saves the top item from the stack into the environment as a (variable, document, contract, or message).
 * `DROP` - drops from the environment an item (variable, document, contract, or message).
 * `CALL` - calls an intrisic function with zero to three arguments.
 * `SEND` - sends a message to a target component or document with optional arguments.

An additional `NOTE` instruction is used to comment the code.  And finally, any instruction may be prefixed
by a label that is referenced in one or more `JUMP` instructions.  That is all there is to the instruction
set!

### In Summary
The Bali Virtual Machine™ processes messages that are targeted for specific documents stored in the
[Bali Document Repository™](https://github.com/craterdog-bali/js-bali-document-repository/wiki)
by running the bytecode associated with each procedure that is defined for each message in the type
document for the message target.

Version 2 is the first stable version of the virtual machine. There are likely be some bugs remaining
in the code so watch for _minor releases_ which fix bugs and add functionality, and for _emergency bug patches_.
Minor releases (e.g. v2.x) and emergency bug patches (e.g. v2.x.y) should **never break** the public interface
for the virtual machine.

To dive in deeper on the parts of the virtual machine that interest you most, click on links listed in
the side bar in the upper right corner [↗️](Home) of this page.
