<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### The PUSH Instruction
The PUSH instruction causes a component (or handler address) to be pushed onto the component
(or handler) stack.  The source of the component (or handler address) depends on one of the
following modifiers:
 * [HANDLER](#HANDLER) - Push the exception handler address contained in the operand.
 * [LITERAL](#LITERAL) - Push the literal value specified by the index contained in the operand.
 * [CONSTANT](#CONSTANT) - Push the constant value specified by the index contained in the operand.
 * [ARGUMENT](#ARGUMENT) - Push the argument value specified by the index contained in the operand.

The operand either contains a handler address in the range `0x001..0x7FF`, or an index value in the
range `1..2047`.

### PUSH

#### PUSH HANDLER label
The `PUSH` instruction with a `HANDLER` modifier pushes the exception handler at the address of
the label operand onto the handler stack.  The bytecode for this instruction has
the form:
```
  [00100aaa][aaaaaaaa] where aaaaaaaaaaa is the exception handler address of the label
```

#### Example Context Before Execution

![PUSH HANDLER - Before](docs/images/PUSH-HANDLER-Before.jpg)

#### Example Context After Execution

![PUSH HANDLER - After](docs/images/PUSH-HANDLER-After.jpg)

#### PUSH LITERAL literal
The `PUSH` instruction with a `LITERAL` modifier pushes the literal operand onto the
component stack.  The bytecode for this instruction has the form:
```
  [00101xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the literal value
```

#### Example Context Before Execution

![PUSH LITERAL - Before](docs/images/PUSH-LITERAL-Before.jpg)

#### Example Context After Execution

![PUSH LITERAL - After](docs/images/PUSH-LITERAL-After.jpg)

#### PUSH CONSTANT symbol
The `PUSH` instruction with a `CONSTANT` modifier pushes the value of the constant
operand onto the component stack.  The bytecode for this instruction has the form:
```
  [00110xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the constant value
```

#### Example Context Before Execution

![PUSH CONSTANT - Before](docs/images/PUSH-CONSTANT-Before.jpg)

#### Example Context After Execution

![PUSH CONSTANT - After](docs/images/PUSH-CONSTANT-After.jpg)

#### PUSH ARGUMENT symbol
The `PUSH` instruction with an `ARGUMENT` modifier pushes the argument value of the argument
operand onto the component stack.  The bytecode for this instruction has the form:
```
  [00111xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the argument value
```

#### Example Context Before Execution

![PUSH ARGUMENT - Before](docs/images/PUSH-ARGUMENT-Before.jpg)

#### Example Context After Execution

![PUSH ARGUMENT - After](docs/images/PUSH-ARGUMENT-After.jpg)

