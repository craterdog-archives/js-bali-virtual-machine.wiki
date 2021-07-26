<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### The DROP Instruction
The `DROP` instruction causes a component to be dropped from the cloud environment.
The type of component depends on the specified modifier:
 * [VARIABLE](#DROP-VARIABLE-variable)
 * [DOCUMENT](#DROP-DOCUMENT-citation)
 * [CONTRACT](#DROP-CONTRACT-name)
 * [MESSAGE](#DROP-MESSAGE-bag)

The operand contains an index value in the range `1..2047` of the variable that specifies the
location of the component.

#### DROP VARIABLE variable
The `DROP` instruction with a `VARIABLE` modifier drops the value currently saved in the
variable identified by the _variable_ operand and replaces it with the value `none`.  The bytecode
for this instruction has the form:
```
[10100xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the variable
```

The following pseudo-code defines this instruction:
```
context.variables.set(context.operand, none)
context.address = context.address + 1
```

#### Example Context Before Execution

![DROP VARIABLE - Before](docs/images/DROP-VARIABLE-Before.jpg)

#### Example Context After Execution

![DROP VARIABLE - After](docs/images/DROP-VARIABLE-After.jpg)

#### DROP DOCUMENT citation
The `DROP` instruction with a `DOCUMENT` modifier drops from the repository the document
whose citation is saved in the variable identified by the _citation_ operand.  The bytecode
for this instruction has the form:
```
[10101xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the variable
```

The following pseudo-code defines this instruction:
```
citation = context.variables.get(context.operand)
repository.discardDocument(citation)
context.address = context.address + 1
```

#### Example Context Before Execution

![DROP DOCUMENT - Before](docs/images/DROP-DOCUMENT-Before.jpg)

#### Example Context After Execution

![DROP DOCUMENT - After](docs/images/DROP-DOCUMENT-After.jpg)

#### DROP CONTRACT name
The `DROP` instruction with a `CONTRACT` modifier drops from the repository the contract
whose name is saved in the variable identified by the _name_ operand.  The bytecode for this
instruction has the form:
```
[10110xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the variable
```

The following pseudo-code defines this instruction:
```
name = context.variables.get(context.operand)
repository.deleteContract(name)
context.address = context.address + 1
```

#### Example Context Before Execution

![DROP CONTRACT - Before](docs/images/DROP-CONTRACT-Before.jpg)

#### Example Context After Execution

![DROP CONTRACT - After](docs/images/DROP-CONTRACT-After.jpg)

#### DROP MESSAGE bag
The `DROP` instruction with a `MESSAGE` modifier drops from its message bag the message
that is saved in the variable identified by the _bag_ operand.  The bytecode for this
instruction has the form:
```
[10111xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the variable
```

The following pseudo-code defines this instruction:
```
message = context.variables.get(context.operand)
repository.acceptMessage(message)
context.address = context.address + 1
```

#### Example Context Before Execution

![DROP MESSAGE - Before](docs/images/DROP-MESSAGE-Before.jpg)

#### Example Context After Execution

![DROP MESSAGE - After](docs/images/DROP-MESSAGE-After.jpg)

