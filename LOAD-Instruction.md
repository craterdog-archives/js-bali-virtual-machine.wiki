### LOAD
This instruction causes a component that is defined by the modifier and operand to be
retrieved and loaded onto the component stack.

#### LOAD VARIABLE symbol
The `LOAD` instruction with a `VARIABLE` modifier loads, onto the component stack, the
value currently saved in the variable identified by the symbol operand.  The bytecode for
this instruction has the form:
```
  [01100xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the variable
```

#### Example Context Before Execution

![LOAD VARIABLE - Before](docs/images/LOAD-VARIABLE-Before.jpg)

#### Example Context After Execution

![LOAD VARIABLE - After](docs/images/LOAD-VARIABLE-After.jpg)

#### LOAD DOCUMENT symbol
The `LOAD` instruction with a `DOCUMENT` modifier loads, onto the component stack, the
document whose name or citation is saved in the variable identified by the symbol operand.
The bytecode for this instruction has the form:
```
  [01101xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the variable
```

#### Example Context Before Execution

![LOAD DOCUMENT - Before](docs/images/LOAD-DOCUMENT-Before.jpg)

#### Example Context After Execution

![LOAD DOCUMENT - After](docs/images/LOAD-DOCUMENT-After.jpg)

#### LOAD CONTRACT symbol
The `LOAD` instruction with a `CONTRACT` modifier loads, onto the component stack, the
contract whose name is saved in the variable identified by the symbol operand.  The bytecode
for this instruction has the form:
```
  [01110xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the variable
```

#### Example Context Before Execution

![LOAD CONTRACT - Before](docs/images/LOAD-CONTRACT-Before.jpg)

#### Example Context After Execution

![LOAD CONTRACT - After](docs/images/LOAD-CONTRACT-After.jpg)

#### LOAD MESSAGE symbol
The `LOAD` instruction with a `MESSAGE` modifier loads, onto the component stack, a message
randomly chosen from the message bag whose name is saved in the variable identified by the
symbol operand.  The bytecode for this instruction has the form:
```
  [01111xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the variable
```

#### Example Context Before Execution

![LOAD MESSAGE - Before](docs/images/LOAD-MESSAGE-Before.jpg)

#### Example Context After Execution

![LOAD MESSAGE - After](docs/images/LOAD-MESSAGE-After.jpg)

