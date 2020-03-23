<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### Welcome
You have arrived at version 2 of the _Bali Virtual Machine™_ project.  This project provides an API
into a scalable set of virtual processors that run the compiled type bytecode associated with a
procedure on a document that is an instance of the compiled type.  The virtual machine is built using the
[_Bali Component Framework™_](https://github.com/craterdog-bali/js-bali-component-framework/wiki). _Note:
This project is currently being upgraded to version 2 of the component framework and is not yet ready for
prime-time._

![Pyramid](docs/images/BaliPyramid.png)

Whereas [notarized documents](https://github.com/craterdog-bali/js-bali-digital-notary/wiki/Notarized-Documents)
provide the _structural_ aspects of the
[_Bali Nebula™_](https://github.com/craterdog-bali/js-bali-nebula-api), the virtual machine provides the
_procedural_ aspects.
[Bali Document Notation™](https://github.com/craterdog-bali/js-bali-component-framework/wiki/Document-Notation)
allows a user to capture both in a formal programming language that can then be compiled into specific
document _types_ that are capable of reacting to specific types of _messages_.

Version 2 will be the first stable version of the virtual machine. There will likely be some bugs remaining
in the code so watch for _minor releases_ which fix bugs and add functionality, and for _emergency bug patches_.
Minor releases (e.g. v2.x) and emergency bug patches (e.g. v2.x.y) should **never break** the public interface
for the virtual machine.

### An Example Type Document
To whet your appetite, here is a short example of a type document that implements the
[Tower of Hanoi](https://en.wikipedia.org/wiki/Tower_of_Hanoi) game.
```
[
    $description: "
        This class encapsulates a /Tower of Hanoi/ game with three pegs (A, B, and C) and a
        parameterized number of disks. To play the game do the following:
         # Initialize a game with 3 disks.
        `
        $game := [:](
            $type: /bali/examples/TowerOfHanoi/v1
            $numberOfDisks: 3
        )
        `
         # Play the game.
        `game.play()`
        
        The output should be:
        `
         1. Move top disk on peg A to peg C
         2. Move top disk on peg A to peg B
         3. Move top disk on peg C to peg B
         4. Move top disk on peg A to peg C
         5. Move top disk on peg B to peg A
         6. Move top disk on peg B to peg C
         7. Move top disk on peg A to peg C
        `
    "(
        $mediatype: "application/bsmd"
    )
    $parameters: [
        $numberOfDisks: [
            $description: "The number of disks."
            $type: /bali/elements/Number/v1($range: [1..infinity])
            $default: 5
        ]
    ]
    $attributes: [
        $pegs: [
            $description: "The three pegs (A, B and C) that are used to hold the disks."
            $type: /bali/collections/Catalog/v1(
                $keyType: /bali/elements/Symbol/v1
                $valueType: /bali/collections/Stack/v1(
                    $itemType: /bali/elements/Number/v1($range: [1..infinity])
                )
            )
        ]
        $steps: [
            $description: "The steps needed to move the disks."
            $type: /bali/collections/List/v1(
                $itemType: /bali/elements/Text/v1
            )
        ]
    ]
    $procedures: [
        $play: [
            $description: "This procedure causes the game to (re)initialize itself and play the game."
            $result: /bali/collections/Catalog/v1(
                $keyType: /bali/elements/Number/v1($range: [1..infinity])
                $valueType: /bali/elements/Text/v1
            )
            $source: {
                target[$pegs] := [
                    "peg A": [](
                        $type: /bali/collections/Stack/v1(
                            $itemType: /bali/elements/Number/v1($range: [1..infinity])
                        )
                    )
                    "peg B": [](
                        $type: /bali/collections/Stack/v1(
                            $itemType: /bali/elements/Number/v1($range: [1..infinity])
                        )
                    )
                    "peg C": [](
                        $type: /bali/collections/Stack/v1(
                            $itemType: /bali/elements/Number/v1($range: [1..infinity])
                        )
                    )
                ]
                target[$steps] := []
                with each $n in [numberOfDisks..1] do {
                    target[$pegs, "peg A"].push(n)
                }
                target.moveTower(
                    numberOfDisks
                    "peg A"
                    "peg C"
                    "peg B"
                )
                return target[$steps].asCatalog()
            }
        ]
        $moveTower: [
            $description: "This procedure causes the game to move a tower of disks of a certain height from one peg to another peg using a third peg as a buffer."
            $parameters: [
                $height: [
                    $description: "The height of the tower to be moved."
                    $type: /bali/elements/Number/v1($range: [1..infinity])
                ]
                $fromPeg: [
                    $description: "The peg from which the disks originate."
                    $type: /bali/elements/Text/v1
                ]
                $toPeg: [
                    $description: "The peg to which the disks should be moved."
                    $type: /bali/elements/Text/v1
                ]
                $withPeg: [
                    $description: "The peg to use to buffer the disks during the move."
                    $type: /bali/elements/Text/v1
                ]
            ]
            $source: {
                if height then {
                    target.moveTower(height - 1, fromPeg, withPeg, toPeg)
                    target.moveDisk(fromPeg, toPeg)
                    target.moveTower(height - 1, withPeg, toPeg, fromPeg)
                }
            }(
                $height: /bali/elements/Number
                $fromPeg: /bali/elements/Symbol
                $toPeg: /bali/elements/Symbol
                $withPeg: /bali/elements/Symbol
            )
        ]($access: $private)
        $moveDisk: [
            $description: "This procedure causes the game to move the top disk from one peg to another."
            $parameters: [
                $fromPeg: [
                    $description: "The peg from which the disk originates."
                    $type: /bali/elements/Text/v1
                ]
                $toPeg: [
                    $description: "The peg to which the disk should be moved."
                    $type: /bali/elements/Text/v1
                ]
            ]
            $source: {
                $disk := target[$pegs, fromPeg].pop()
                target[$pegs, toPeg].push(disk)
                target[$steps].append(
                    "Move disk {disk} from {fromPeg} to {toPeg}."
                )
            }(
                $fromPeg: /bali/elements/Symbol
                $toPeg: /bali/elements/Symbol
            )
        ]($access: $private)
    ]
](
    $type: /bali/abstractions/Class/v1
    $name: /bali/examples/TowerOfHanoi/v1
    $tag: #1M9WB8VXAWP8A0T1K3MHWD4ZFBM3MG7T
    $version: v1
    $permissions: /bali/permissions/public/v1
    $previous: none
)
```

The document itself is a simple financial transaction between a consumer and a merchant.  Towards
the end of the notarized document is a citation to the notary certificate that may be used to
validate this particular document.  There is also the digital signature that was generated by
notary key when digitally signing this document.  The certificate citation and digital signature
make up the key parts of the _notary seal_ that certifies the validity of the document.

### In Summary
The Bali Virtual Machine™ processes messages that are targeted for specific documents stored in the
[Bali Document Repository™](https://github.com/craterdog-bali/js-bali-document-repository/wiki)
by running the bytecode associated with each procedure that is defined for each message in the type
document for the message target.

To dive in deeper on the parts of the virtual machine that interest you most, click on links listed in
the side bar in the upper right corner [↗️](Home) of this page.
