<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### Musings

![Soldier](docs/images/Soldier.jpg)
> "Eight kinds of soldiers marching in a line, when they work together everything's devine." —the craterdog

### The Instruction Set
The Bali Virtual Machine™ was designed to be as simple as possible while still providing
powerful instructions that integrate seamlessly with modern cloud architectures.  It supports
an instruction set consisting of only eight instructions, each with four possible modifiers
and an optional operand.

The bytecode for each instruction is two bytes (16 bits) long with the bits interpreted as
follows:
```
  | opcode (3 bits) | modifier (2 bits) | operand (11 bits) |
```

The _opcode_ is in the range `0..7` and defines which instruction is to be executed:
 * [JUMP](JUMP-Instruction) (un)conditionally to a new instruction address.
 * [PUSH](PUSH-Instruction) onto a stack a component from the local context.
 * [PULL](PULL-Instruction) from a stack a component to be used by the local context.
 * [LOAD](LOAD-Instruction) onto a stack a component from the cloud environment.
 * [SAVE](SAVE-Instruction) to the cloud environment the component currently on top of a stack.
 * [DROP](DROP-Instruction) a component from the cloud environment.
 * [CALL](CALL-Instruction) an intrinsic function with zero to three arguments.
 * [SEND](SEND-Instruction) with optional arguments a message to a local component or cloud-based document.

The _modifier_ for each instruction is in the range `0..3` and has different meanings for
each instruction type.  Click on the name of each instruction above to see detailed
documentation and examples for them.

The _operand_ represents one of the following:
 * unused with a value of `0`
 * an index in the range `1..2047` (_unit_ based indexing)
 * an address in the range `0x001..0x7FF` (_unit_ based addressing)

