<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### DROP
This instruction causes a component that is defined by the modifier and operand to be
dropped from the environment.

#### DROP VARIABLE symbol
The `DROP` instruction with a `VARIABLE` modifier drops the value currently saved in the
variable identified by the symbol operand.  The bytecode for this instruction has the form:
```
  [10100xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the variable
```

#### Example Context Before Execution

![DROP VARIABLE - Before](docs/images/DROP-VARIABLE-Before.jpg)

#### Example Context After Execution

![DROP VARIABLE - After](docs/images/DROP-VARIABLE-After.jpg)

#### DROP DOCUMENT symbol
The `DROP` instruction with a `DOCUMENT` modifier drops the document whose citation is saved in
the variable identified by the symbol operand.  The bytecode for this instruction has the form:
```
  [10101xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the variable
```

#### Example Context Before Execution

![DROP DOCUMENT - Before](docs/images/DROP-DOCUMENT-Before.jpg)

#### Example Context After Execution

![DROP DOCUMENT - After](docs/images/DROP-DOCUMENT-After.jpg)

#### DROP CONTRACT symbol
The `DROP` instruction with a `CONTRACT` modifier drops the contract whose name is saved in
the variable identified by the symbol operand.  The bytecode for this instruction has the form:
```
  [10110xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the variable
```

#### Example Context Before Execution

![DROP CONTRACT - Before](docs/images/DROP-CONTRACT-Before.jpg)

#### Example Context After Execution

![DROP CONTRACT - After](docs/images/DROP-CONTRACT-After.jpg)

#### DROP MESSAGE symbol
The `DROP` instruction with a `MESSAGE` modifier drops, from its message bag, the message
that is saved in the variable identified by the symbol operand.  The bytecode for this
instruction has the form:
```
  [10111xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the variable
```

#### Example Context Before Execution

![DROP MESSAGE - Before](docs/images/DROP-MESSAGE-Before.jpg)

#### Example Context After Execution

![DROP MESSAGE - After](docs/images/DROP-MESSAGE-After.jpg)

