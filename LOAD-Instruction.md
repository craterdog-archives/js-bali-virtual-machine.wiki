<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### The LOAD Instruction
The `LOAD` instruction causes a component to be retrieved from the cloud environment and loaded
onto the component stack.  The source of the component depends on the specified modifier:
 * [VARIABLE](#LOAD-VARIABLE-variable)
 * [DOCUMENT](#LOAD-DOCUMENT-citation)
 * [CONTRACT](#LOAD-CONTRACT-name)
 * [MESSAGE](#LOAD-MESSAGE-bag)

The operand contains an index value in the range `1..2047` of the variable that specifies the
source of the component.

#### LOAD VARIABLE variable
The `LOAD` instruction with a `VARIABLE` modifier loads, onto the component stack, the
value that is currently saved in the variable identified by the _variable_ operand.  The
bytecode for this instruction has the form:
```
  [01100xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the variable containing the component
```

#### Example Context Before Execution

![LOAD VARIABLE - Before](docs/images/LOAD-VARIABLE-Before.jpg)

#### Example Context After Execution

![LOAD VARIABLE - After](docs/images/LOAD-VARIABLE-After.jpg)

#### LOAD DOCUMENT citation
The `LOAD` instruction with a `DOCUMENT` modifier loads, onto the component stack, the
document whose citation is saved in the variable identified by the _citation_ operand.
The bytecode for this instruction has the form:
```
  [01101xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the variable containing the citation to the document
```

#### Example Context Before Execution

![LOAD DOCUMENT - Before](docs/images/LOAD-DOCUMENT-Before.jpg)

#### Example Context After Execution

![LOAD DOCUMENT - After](docs/images/LOAD-DOCUMENT-After.jpg)

#### LOAD CONTRACT name
The `LOAD` instruction with a `CONTRACT` modifier loads, onto the component stack, the
contract whose name is saved in the variable identified by the _name_ operand.  The bytecode
for this instruction has the form:
```
  [01110xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the variable containing the name of the contract
```

#### Example Context Before Execution

![LOAD CONTRACT - Before](docs/images/LOAD-CONTRACT-Before.jpg)

#### Example Context After Execution

![LOAD CONTRACT - After](docs/images/LOAD-CONTRACT-After.jpg)

#### LOAD MESSAGE bag
The `LOAD` instruction with a `MESSAGE` modifier loads, onto the component stack, a message
randomly chosen from the message bag whose name is saved in the variable identified by the
_bag_ operand.  The bytecode for this instruction has the form:
```
  [01111xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the variable containing the name of the bag
```

#### Example Context Before Execution

![LOAD MESSAGE - Before](docs/images/LOAD-MESSAGE-Before.jpg)

#### Example Context After Execution

![LOAD MESSAGE - After](docs/images/LOAD-MESSAGE-After.jpg)

