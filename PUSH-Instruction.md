<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### The PUSH Instruction
The `PUSH` instruction causes a component (or an exception handler address) to be pushed onto the
component (or the exception handler) stack.  The type of component or address depends on the
specified modifier:
 * [HANDLER](#PUSH-HANDLER-label)
 * [LITERAL](#PUSH-LITERAL-literal)
 * [CONSTANT](#PUSH-CONSTANT-constant)
 * [ARGUMENT](#PUSH-ARGUMENT-argument)

The operand either contains an exception handler address in the range `0x001..0x7FF`, or an
index value in the range `1..2047`.

### PUSH HANDLER label
The `PUSH` instruction with a `HANDLER` modifier pushes the exception handler at the address of
the _label_ operand onto the exception handler stack.  The bytecode for this instruction has
the form:
```
[00100aaa][aaaaaaaa] where aaaaaaaaaaa is the exception handler address of the label
```

The following pseudo-code defines this instruction:
```
context.handlers.push(context.operand)
context.address = context.address + 1
```

#### Example Context Before Execution

![PUSH HANDLER - Before](docs/images/PUSH-HANDLER-Before.jpg)

#### Example Context After Execution

![PUSH HANDLER - After](docs/images/PUSH-HANDLER-After.jpg)

### PUSH LITERAL literal
The `PUSH` instruction with a `LITERAL` modifier pushes the _literal_ operand onto the
component stack.  The bytecode for this instruction has the form:
```
[00101xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the literal value
```

The following pseudo-code defines this instruction:
```
literal = context.literals.get(context.operand)
task.components.push(literal)
context.address = context.address + 1
```

#### Example Context Before Execution

![PUSH LITERAL - Before](docs/images/PUSH-LITERAL-Before.jpg)

#### Example Context After Execution

![PUSH LITERAL - After](docs/images/PUSH-LITERAL-After.jpg)

### PUSH CONSTANT constant
The `PUSH` instruction with a `CONSTANT` modifier pushes the value of the _constant_
operand onto the component stack.  The bytecode for this instruction has the form:
```
[00110xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the constant value
```

The following pseudo-code defines this instruction:
```
constant = context.constants.get(context.operand)
task.components.push(constant)
context.address = context.address + 1
```

#### Example Context Before Execution

![PUSH CONSTANT - Before](docs/images/PUSH-CONSTANT-Before.jpg)

#### Example Context After Execution

![PUSH CONSTANT - After](docs/images/PUSH-CONSTANT-After.jpg)

### PUSH ARGUMENT argument
The `PUSH` instruction with an `ARGUMENT` modifier pushes the argument value of the _argument_
operand onto the component stack.  The bytecode for this instruction has the form:
```
[00111xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the argument value
```

The following pseudo-code defines this instruction:
```
argument = context.arguments.get(context.operand)
task.components.push(argument)
context.address = context.address + 1
```

#### Example Context Before Execution

![PUSH ARGUMENT - Before](docs/images/PUSH-ARGUMENT-Before.jpg)

#### Example Context After Execution

![PUSH ARGUMENT - After](docs/images/PUSH-ARGUMENT-After.jpg)

