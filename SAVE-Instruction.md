<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### SAVE
This instruction causes the component that is on top of the component stack to be saved in
the location defined by the modifier and operand.

#### SAVE VARIABLE symbol
The `SAVE` instruction with a `VARIABLE` modifier removes the component that is currently
on top of the component stack and saves it in the variable identified by the symbol operand.
The bytecode for this instruction has the form:
```
  [10000xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the variable
```

#### Example Context Before Execution

![SAVE VARIABLE - Before](docs/images/SAVE-VARIABLE-Before.jpg)

#### Example Context After Execution

![SAVE VARIABLE - After](docs/images/SAVE-VARIABLE-After.jpg)

#### SAVE DOCUMENT symbol
The `SAVE` instruction with a `DOCUMENT` modifier removes the component that is currently
on top of the component stack and saves it in the document repository as a document whose
name or citation is saved in the variable identified by the symbol operand.  The bytecode
for this instruction has the form:
```
  [10001xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the variable
```

#### Example Context Before Execution

![SAVE DOCUMENT - Before](docs/images/SAVE-DOCUMENT-Before.jpg)

#### Example Context After Execution

![SAVE DOCUMENT - After](docs/images/SAVE-DOCUMENT-After.jpg)

#### SAVE CONTRACT symbol
The `SAVE` instruction with a `CONTRACT` modifier removes the component that is currently
on top of the component stack and saves it in the document repository as a contract whose
name is saved in the variable identified by the symbol operand.  The bytecode for this
instruction has the form:
```
  [10010xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the variable
```

#### Example Context Before Execution

![SAVE CONTRACT - Before](docs/images/SAVE-CONTRACT-Before.jpg)

#### Example Context After Execution

![SAVE CONTRACT - After](docs/images/SAVE-CONTRACT-After.jpg)

#### SAVE MESSAGE symbol
The `SAVE` instruction with a `MESSAGE` modifier removes the message that is currently
on top of the component stack and adds it to the message bag whose name is saved in the
variable identified by the symbol operand.  The bytecode for this instruction has the form:
```
  [10011xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the variable
```

#### Example Context Before Execution

![SAVE MESSAGE - Before](docs/images/SAVE-MESSAGE-Before.jpg)

#### Example Context After Execution

![SAVE MESSAGE - After](docs/images/SAVE-MESSAGE-After.jpg)

