<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### CALL
This instruction causes the virtual processor to call the intrinsic function defined by
the modifier and operand. The result of the function is placed on top of the component
stack.

#### CALL symbol
The `CALL` instruction without a modifier calls the intrinsic function identified by
the symbol operand. The result of the function is placed on top of the component stack.
The bytecode for this instruction has the form:
```
  [11000xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the intrinsic function
```

#### Example Context Before Execution

![CALL WITH NO ARGUMENTS - Before](docs/images/CALL-WITH-NO-ARGUMENTS-Before.jpg)

#### Example Context After Execution

![CALL WITH NO ARGUMENTS - After](docs/images/CALL-WITH-NO-ARGUMENTS-After.jpg)

#### CALL symbol WITH 1 ARGUMENT
The `CALL` instruction with the `WITH 1 ARGUMENT` modifier calls the intrinsic function
identified by the symbol operand passing the top component on the component stack as the
argument to the function. The result of the function replaces the argument on top of the
component stack.  The bytecode for this instruction has the form:
```
  [11001xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the intrinsic function
```

#### Example Context Before Execution

![CALL WITH 1 ARGUMENT - Before](docs/images/CALL-WITH-1-ARGUMENT-Before.jpg)

#### Example Context After Execution

![CALL WITH 1 ARGUMENT - After](docs/images/CALL-WITH-1-ARGUMENT-After.jpg)

#### CALL symbol WITH 2 ARGUMENTS
The `CALL` instruction with the `WITH 2 ARGUMENTS` modifier calls the intrinsic function
identified by the symbol operand passing the top two components on the component stack as the
arguments to the function. The result of the function replaces the arguments on top of the
component stack.  The bytecode for this instruction has the form:
```
  [11010xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the intrinsic function
```

#### Example Context Before Execution

![CALL WITH 2 ARGUMENTS - Before](docs/images/CALL-WITH-2-ARGUMENTS-Before.jpg)

#### Example Context After Execution

![CALL WITH 2 ARGUMENTS - After](docs/images/CALL-WITH-2-ARGUMENTS-After.jpg)

#### CALL symbol WITH 3 ARGUMENTS
The `CALL` instruction with the `WITH 3 ARGUMENTS` modifier calls the intrinsic function
identified by the symbol operand passing the top three components on the component stack as
the arguments to the function. The result of the function replaces the arguments on top of
the component stack.  The bytecode for this instruction has the form:
```
  [11011xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the intrinsic function
```

#### Example Context Before Execution

![CALL WITH 3 ARGUMENTS - Before](docs/images/CALL-WITH-3-ARGUMENTS-Before.jpg)

#### Example Context After Execution

![CALL WITH 3 ARGUMENTS - After](docs/images/CALL-WITH-3-ARGUMENTS-After.jpg)

