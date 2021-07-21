<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### SEND
This instruction causes the virtual processor to send a message with optional arguments to
the component or document defined by the modifier and operand. If the target is a component
a new execution context is pushed onto the context stack and used for the next instruction.
If the target is a document, a new task is created that causes the message to be processed
by a different processor asynchronously.

#### SEND symbol TO COMPONENT
The `SEND` instruction with the `TO COMPONENT` modifier sends the message identified by
the symbol operand to the component that is currently on top of the component stack.
The bytecode for this instruction has the form:
```
  [11100xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the message
```

#### Example Context Before Execution

![SEND TO COMPONENT - Before](docs/images/SEND-TO-COMPONENT-Before.jpg)

#### Example Context After Execution

![SEND TO COMPONENT - After](docs/images/SEND-TO-COMPONENT-After.jpg)

#### SEND symbol TO COMPONENT WITH ARGUMENTS
The `SEND` instruction with the `TO COMPONENT WITH ARGUMENTS` modifier sends the message
identified by the symbol operand to the component that is currently on top of the component
passing the list of arguments that is the next component on the component stack.
The bytecode for this instruction has the form:
```
  [11101xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the message
```

#### Example Context Before Execution

![SEND TO COMPONENT WITH ARGUMENTS- Before](docs/images/SEND-TO-COMPONENT-WITH-ARGUMENTS-Before.jpg)

#### Example Context After Execution

![SEND TO COMPONENT WITH ARGUMENTS- After](docs/images/SEND-TO-COMPONENT-WITH-ARGUMENTS-After.jpg)

#### SEND symbol TO DOCUMENT
The `SEND` instruction with the `TO DOCUMENT` modifier sends the message identified by
the symbol operand to the commited document that is named by the component that is
currently on top of the component stack.  The message will be processed by a different
virtual processor.  The bytecode for this instruction has the form:
```
  [11110xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the message
```

#### Example Context Before Execution

![SEND TO DOCUMENT - Before](docs/images/SEND-TO-DOCUMENT-Before.jpg)

#### Example Context After Execution

![SEND TO DOCUMENT - After](docs/images/SEND-TO-DOCUMENT-After.jpg)

#### SEND symbol TO DOCUMENT WITH ARGUMENTS
The `SEND` instruction with the `TO DOCUMENT WITH ARGUMENTS` modifier sends the message
identified by the symbol operand to the committed document that is named by the component
that is currently on top of the component passing the list of arguments that is the next
component on the component stack.  The message will be processed by a different virtual
processor.  The bytecode for this instruction has the form:
```
  [11111xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the message
```

#### Example Context Before Execution

![SEND TO DOCUMENT WITH ARGUMENTS - Before](docs/images/SEND-TO-DOCUMENT-WITH-ARGUMENTS-Before.jpg)

#### Example Context After Execution

![SEND TO DOCUMENT WITH ARGUMENTS - After](docs/images/SEND-TO-DOCUMENT-WITH-ARGUMENTS-After.jpg)

