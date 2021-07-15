<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### $addItem($collection, $item)
This function attempts to add the specified item to the specified collection.  It returns the
updated collection.
 * $collection: [/bali/abstractions/Collection](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Collection.bali)
 * $item: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $result: [/bali/abstractions/Collection](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Collection.bali)

### $addItems($collection, $items)
This function attempts to add the specified collection of items to the specified collection.
It returns the updated collection.
 * $collection: [/bali/abstractions/Collection](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Collection.bali)
 * $items: [/bali/abstractions/Collection](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Collection.bali)
 * $result: [/bali/abstractions/Collection](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Collection.bali)

### $ancestry($component)
This function returns a list of names for the types that the specified component has in its
ancestry.
 * $component: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $result: [/bali/collections/List](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/List.bali)($itemType: [/bali/elements/Name](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Name.bali))

### $and($first, $second)
This function returns the logical conjunction (AND) of the specified logical components.
The logical components must be of the same type.
 * $first: [/bali/interfaces/Logical](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Logical.bali)
 * $second: [/bali/interfaces/Logical](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Logical.bali)
 * $result: [/bali/interfaces/Logical](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Logical.bali)

### $arccosine($ratio)
This function returns the angle that is the inverse cosine of the specified ratio of sides of
a triangle.
 * $ratio: [/bali/interfaces/Continuous](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Continuous.bali)
 * $result: [/bali/elements/Angle](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Angle.bali)

### $arcsine($ratio)
This function returns the angle that is the inverse sine of the specified ratio of sides of a
triangle.
 * $ratio: [/bali/interfaces/Continuous](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Continuous.bali)
 * $result: [/bali/elements/Angle](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Angle.bali)

### $arctangent($opposite, $adjacent)
This function returns the angle that is the inverse tangent of the ratio of the specified
sides of a triangle.
 * $opposite: [/bali/interfaces/Continuous](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Continuous.bali)
 * $adjacent: [/bali/interfaces/Continuous](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Continuous.bali)
 * $result: [/bali/elements/Angle](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Angle.bali)

### $areEqual($first, $second)
This function determines whether or not the specified components are equal to each other.
 * $first: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $component: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $result: [/bali/elements/Probability](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Probability.bali)($boolean: `true`)

### $areSame($first, $second)
This function determines whether or not the specified components are actually the same component.
 * $first: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $component: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $result: [/bali/elements/Probability](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Probability.bali)($boolean: `true`)

### $areValid($current, $next)
This function determines whether or not the specified next version string is a valid next version
string for the specified current version string.
 * $current: [/bali/elements/Version](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Version.bali)
 * $next: [/bali/elements/Version](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Version.bali)
 * $result: [/bali/elements/Probability](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Probability.bali)($boolean: `true`)

### $association($key, $value)
This function returns a new association between the specified key and value.
 * $key: [/bali/abstractions/Element](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Element.bali)
 * $value: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $result: [/bali/structures/Association](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/structures/Association.bali)

### $attribute($composite, $key)
This function returns the attribute value associated with the specified key from the specified composite.
 * $composite: [/bali/interfaces/Composite](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Composite.bali)
 * $key: [/bali/abstractions/Element](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Element.bali)
 * $result: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)

### $attributes($composite, $keys)
This function returns a list of the attribute values associated with the specified list of keys from the
specified composite.
 * $composite: [/bali/interfaces/Composite](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Composite.bali)
 * $keys: [/bali/collections/List](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/List.bali)($itemType: [/bali/abstractions/Element](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Element.bali))
 * $result: [/bali/collections/List](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/List.bali)

### $authority($reference)
This function returns as text the authority part of the specified reference.
 * $reference: [/bali/elements/Reference](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Reference.bali)
 * $result: [/bali/elements/Text](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Text.bali)

### $base2($binary, $indentation)
This function returns as text a base 2 encoding of the specified binary string prepending the
specified indentation to each line.
 * $binary: [/bali/elements/Binary](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Binary.bali)
 * $indentation: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)($range: `0..10`)
 * $result: [/bali/elements/Text](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Text.bali)

### $base16($binary, $indentation)
This function returns as text a base 16 encoding of the specified binary string prepending the
specified indentation to each line.
 * $binary: [/bali/elements/Binary](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Binary.bali)
 * $indentation: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)($range: `0..10`)
 * $result: [/bali/elements/Text](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Text.bali)

### $base32($binary, $indentation)
This function returns as text a base 32 encoding of the specified binary string prepending the
specified indentation to each line.
 * $binary: [/bali/elements/Binary](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Binary.bali)
 * $indentation: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)($range: `0..10`)
 * $result: [/bali/elements/Text](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Text.bali)

### $base64($binary, $indentation)
This function returns as text a base 64 encoding of the specified binary string prepending the
specified indentation to each line.
 * $binary: [/bali/elements/Binary](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Binary.bali)
 * $indentation: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)($range: `0..10`)
 * $result: [/bali/elements/Text](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Text.bali)

### $binary($size, [$parameters])
This function returns a new binary string composed of the specified number of random bytes and
parameterized using the specified parameters.
 * $size: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)($range: `1..1024`)
 * $parameters: [/bali/collections/Catalog](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Catalog.bali)
 * $result: [/bali/elements/Binary](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Binary.bali)

### $boolean($component)
This function determines whether or not the specified component has an _interesting_ value.  Values
that are not considered interesting include `none`, `""`, `''`, `[ ]`, `[:]`, `false`, `0`, and
probabilities that are less than `.5`.
 * $component: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $result: [/bali/elements/Probability](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Probability.bali)($boolean: `true`)

### $bytes($tag)
This function returns a binary string containing the bytes that make up the specified tag.
 * $tag: [/bali/elements/Tag](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Tag.bali)
 * $result: [/bali/elements/Binary](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Binary.bali)

### $catalog($items, [$parameters])
This function returns a new catalog containing the specified items and parameterized
using the specified parameters.
 * $items: [/bali/abstractions/Collection](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Collection.bali)
 * $parameters: [/bali/collections/Catalog](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Catalog.bali)
 * $result: [/bali/collections/Catalog](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Catalog.bali)

### $citation($document)
This function returns a citation to the specified document.
 * $document: [/bali/collections/Catalog](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Catalog.bali)
 * $result: [/bali/collections/Catalog](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Catalog.bali)($type: `/bali/notary/Citation`)

### $cleanType($type)
This function removes all compilation information from the specified type.
 * $type: [/bali/collections/Catalog](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Catalog.bali)
 * $result: [/bali/collections/Catalog](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Catalog.bali)

### $coinToss($weight)
This function returns the results of a random coin toss where the coin is weighted with the specified
probability.
 * $weight: [/bali/elements/Probability](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Probability.bali)
 * $result: [/bali/elements/Probability](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Probability.bali)($boolean: `true`)

### $comparison($first, $second)
This function returns an integer in the range `-1..1` describing whether the first specified
component is less than (`-1`), equal to (`0`), or greater than (`1`) the second specified component.
 * $first: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $second: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $result: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)($range: `-1..1`)

### $compileType($type)
This function compiles the specified type document and returns the updated document.
 * $type: [/bali/collections/Catalog](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Catalog.bali)
 * $result: [/bali/collections/Catalog](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Catalog.bali)

### $complement($angle)
This function returns an angle that is the complement of the specified angle. The complementary angle
adds to the specified angle to equal `π/2`.
 * $angle: [/bali/elements/Angle](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Angle.bali)
 * $result: [/bali/elements/Angle](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Angle.bali)

### $component($source)
This function returns the component defined by the specified source text.
 * $source: [/bali/elements/Text](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Text.bali)($mediaType: `"application/bali"`)
 * $result: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)

### $concatenation($first, $second)
This function returns a new chainable component that is the result of appending the second specified
chainable component to the first specified chainable component.  Both components must be of the same type.
 * $first: [/bali/interfaces/Chainable](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Chainable.bali)
 * $second: [/bali/interfaces/Chainable](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Chainable.bali)
 * $result: [/bali/interfaces/Chainable](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Chainable.bali)

### $conjugate($number)
This function returns the complex conjugate of the specified complex number.
 * $number: [/bali/elements/Number](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Number.bali)
 * $result: [/bali/elements/Number](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Number.bali)

### $containsAll($collection, $items)
This function determines whether or not *all* of the specified items are contained in the specified
collection.
 * $collection: [/bali/abstractions/Collection](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Collection.bali)
 * $items: [/bali/abstractions/Collection](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Collection.bali)
 * $result: [/bali/elements/Probability](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Probability.bali)($boolean: `true`)

### $containsAny($collection, $items)
This function determines whether or not *any* of the specified items are contained in the specified
collection.
 * $collection: [/bali/abstractions/Collection](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Collection.bali)
 * $items: [/bali/abstractions/Collection](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Collection.bali)
 * $result: [/bali/elements/Probability](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Probability.bali)($boolean: `true`)

### $containsItem($collection, $item)
This function determines whether or not the specified item is contained in the specified collection.
 * $collection: [/bali/abstractions/Collection](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Collection.bali)
 * $item: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $result: [/bali/elements/Probability](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Probability.bali)($boolean: `true`)

### $cosine($angle)
This function returns a number that is the ratio of the adjacent side to the hypotenuse of a right
triangle with the specified angle.
 * $angle: [/bali/elements/Angle](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Angle.bali)
 * $result: [/bali/interfaces/Continuous](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Continuous.bali)

### $day($moment)
This function returns a number representing the day part of the specified moment.
 * $moment: [/bali/elements/Moment](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Moment.bali)
 * $result: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)($range: `1..31`)

### $days($duration)
This function returns the number of days in the specified duration.
 * $duration: [/bali/elements/Duration](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Duration.bali)
 * $result: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)

### $default($component, $value)
This function returns the specified component if its boolean representation is `true` and
the specified (default) value if it is `false`.
 * $component: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $value: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $result: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)

### $degrees($angle)
This function returns the number of degrees that is represented by the specified angle.
 * $angle: [/bali/elements/Angle](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Angle.bali)
 * $result: [/bali/interfaces/Continuous](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Continuous.bali)($range: `-180..180`)

### $difference($first, $second)
This function returns the difference between the two specified scalables.  Both scalables must
be of the same type.
 * $first: [/bali/interfaces/Scalable](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Scalable.bali)
 * $second: [/bali/interfaces/Scalable](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Scalable.bali)
 * $result: [/bali/interfaces/Scalable](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Scalable.bali)

### $document($component, $indentation)
This function returns a text document representation of the specified component prepending
the specified indentation to each line.
 * $component: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $indentation: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)($range: `0..10`)
 * $result: [/bali/elements/Text](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Text.bali)($mediaType: `"application/bali"`)

### $doesMatch($component, $pattern)
This function determines whether or not the specified component matches the specified
pattern.
 * $component: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $pattern: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $result: [/bali/elements/Probability](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Probability.bali)($boolean: `true`)

### $duplicate($component)
This function returns an exact copy of the specified component.
 * $component: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $result: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)

### $duration($first, $second)
This function returns the duration of time between the first specified moment and the last
specified moment.
 * $first: [/bali/elements/Moment](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Moment.bali)
 * $second: [/bali/elements/Moment](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Moment.bali)
 * $result: [/bali/elements/Duration](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Duration.bali)

### $earlier($moment, $duration)
This function returns the moment in time that is earlier than the specified moment in time
by the specified duration of time.
 * $moment: [/bali/elements/Moment](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Moment.bali)
 * $duration: [/bali/elements/Duration](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Duration.bali)
 * $result: [/bali/elements/Moment](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Moment.bali)

### $exponential($base, $exponent)
This function returns the number which is the specified base number raised to the specified
exponent.
 * $base: [/bali/elements/Number](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Number.bali)
 * $exponent: [/bali/elements/Number](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Number.bali)
 * $result: [/bali/elements/Number](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Number.bali)

### $extraction($catalog, $keys)
This function returns a copy of the specified catalog containing only the associations with
the specified keys.  The associations will be in the same order as the specified keys.
 * $catalog: [/bali/collections/Catalog](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Catalog.bali)
 * $keys: [/bali/collections/List](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/List.bali)($itemType: [/bali/abstractions/Element](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Element.bali))
 * $result: [/bali/collections/Catalog](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Catalog.bali)

### $factorial($number)
This function returns the number that is the factorial of the specified number.
 * $number: [/bali/elements/Number](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Number.bali)
 * $result: [/bali/elements/Number](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Number.bali)

### $first($range)
This function returns the first number in the specified range, or `none` if it does not exist.
 * $range: [/bali/elements/Range](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Range.bali)
 * $result: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)

### $format($moment)
This function returns the text defining the ISO 8601 standard format of the specified moment.
 * $moment: [/bali/elements/Moment](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Moment.bali)
 * $result: [/bali/elements/Text](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Text.bali)($mediaType: '"application/iso8601"`)

### $fragment($reference)
This function returns as text the fragment part of the specified reference.
 * $reference: [/bali/elements/Reference](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Reference.bali)
 * $result: [/bali/elements/Text](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Text.bali)

### $hash($component)
This function returns a number in the range -2147483648..2147483647 for the specified component
that is statistically spread evenly over the that range depending on the value of the component.
 * $component: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $result: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)($range: `-2147483648..2147483647`)

### $hasNext($iterator)
This function determines whether or not the specified iterator has another item after the
current slot.
 * $iterator: [/bali/abstractions/Iterator](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Iterator.bali)
 * $result: [/bali/elements/Probability](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Probability.bali)($boolean: `true`)

### $hasPrevious($iterator)
This function determines whether or not the specified iterator has another item before the
current slot.
 * $iterator: [/bali/abstractions/Iterator](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Iterator.bali)
 * $result: [/bali/elements/Probability](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Probability.bali)($boolean: `true`)

### $head($queue)
This function returns the item that is currently at the head of the specified queue.
 * $queue: [/bali/collections/Queue](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Queue.bali)
 * $result: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)

### $hour($moment)
This function returns a number representing the hour part of the specified moment.
 * $moment: [/bali/elements/Moment](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Moment.bali)
 * $result: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)($range: `0..23`)

### $hours($duration)
This function returns the number of hours in the specified duration.
 * $duration: [/bali/elements/Duration](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Duration.bali)
 * $result: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)

### $HTML($component, $style)
This function returns a text HTML representation of the specified component using the
specified style sheet for formatting.
 * $component: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $style: [/bali/elements/Reference](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Reference.bali)
 * $result: [/bali/elements/Text](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Text.bali)($mediaType: `"text/html"`)

### $imaginary($number)
This function returns the imaginary part of the specified complex number.
 * $number: [/bali/elements/Number](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Number.bali)
 * $result: [/bali/interfaces/Continuous](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Continuous.bali)

### $index($sequential, $item)
This function returns the index of the specified item in the specified sequence
as a number in the range from 1 to the number of items in the sequence, or `0`
if the specified item is not in the specified sequence.
 * $sequential: [/bali/interfaces/Sequential](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Sequential.bali)
 * $item: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $result: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)($range: `0..`)

### $insertItem($list, $index, $item)
This function inserts the specified item into the specified list at the specified index.
It returns the updated list.
 * $list: [/bali/collections/List](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/List.bali)
 * $index: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)
 * $item: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $result: [/bali/collections/List](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/List.bali)

### $insertItems($list, $index, $items)
This function inserts the specified items into the specified list at the specified index.
It returns the updated list.
 * $list: [/bali/collections/List](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/List.bali)
 * $index: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)
 * $items: [/bali/abstractions/Collection](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Collection.bali)
 * $result: [/bali/collections/List](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/List.bali)

### $instance($type, $attributes)
This function returns a new instance of the specified type, initialized with the specified
attibutes.
 * $type: [/bali/collections/Catalog](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Catalog.bali)
 * $attributes: [/bali/collections/Catalog](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Catalog.bali)
 * $result: [/bali/collections/Catalog](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Catalog.bali)

### $integer($discrete)
This function returns the value of a discrete component as an integer number.
 * $discrete: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)
 * $result: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)

### $interfaces($component)
This function returns a list of the names of the interfaces supported by the type of the
specified component.
 * $component: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $result: [/bali/collections/List](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/List.bali)($itemType: [/bali/elements/Name](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Name.bali))

### $inverse($scalable)
This function returns the inverse of the specified scalable component.
 * $scalable: [/bali/interfaces/Scalable](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Scalable.bali)
 * $result: [/bali/interfaces/Scalable](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Scalable.bali)

### $isEmpty($sequential)
This function determines whether or not the specified sequence is empty.
 * $sequential: [/bali/interfaces/Sequential](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Sequential.bali)
 * $result: [/bali/elements/Probability](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Probability.bali)($boolean: `true`)

### $isInfinite($number)
This function determines whether or not the value of the specified number is infinite.
 * $number: [/bali/elements/Number](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Number.bali)
 * $result: [/bali/elements/Probability](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Probability.bali)($boolean: `true`)

### $isLess($first, $second)
This function determines whether or not the value of the first specified component is less
than the value of the second specified component.
 * $first: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $second: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $result: [/bali/elements/Probability](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Probability.bali)($boolean: `true`)

### $isMore($first, $second)
This function determines whether or not the value of the first specified component is more
than the value of the second specified component.
 * $first: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $second: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $result: [/bali/elements/Probability](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Probability.bali)($boolean: `true`)

### $isParameterized($component)
This function determines whether or not the specified component is parameterized.
 * $component: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $result: [/bali/elements/Probability](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Probability.bali)($boolean: `true`)

### $isType($component, $type)
This function determines whether or not the specified component is of the specified type.
 * $component: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $type: [/bali/elements/Name](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Name.bali)
 * $result: [/bali/elements/Probability](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Probability.bali)($boolean: `true`)

### $isUndefined($number)
This function determines whether or not the value of the specified number is undefined.
 * $number: [/bali/elements/Number](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Number.bali)
 * $result: [/bali/elements/Probability](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Probability.bali)($boolean: `true`)

### $isZero($number)
This function determines whether or not the value of the specified number is zero.
 * $number: [/bali/elements/Number](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Number.bali)
 * $result: [/bali/elements/Probability](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Probability.bali)($boolean: `true`)

### $item($sequential, $index)
This function returns the item that is at the specified index in the specified sequence.
 * $sequential: [/bali/interfaces/Sequential](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Sequential.bali)
 * $index: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)
 * $result: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)

### $items($sequential, $range)
This function returns the sequence of items for the specified index range in the specified
sequence.
 * $sequential: [/bali/interfaces/Sequential](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Sequential.bali)
 * $range: [/bali/elements/Range](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Range.bali)
 * $result: [/bali/interfaces/Sequential](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Sequential.bali)

### $iterator($sequential)
This function returns an iterator for the specified sequence.
 * $sequential: [/bali/interfaces/Sequential](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Sequential.bali)
 * $result: [/bali/abstractions/Iterator](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Iterator.bali)

### $key($association)
This function returns the key for the specified association.
 * $association: [/bali/structures/Association](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/structures/Association.bali)
 * $result: [/bali/abstractions/Element](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Element.bali)

### $keys($catalog)
This function returns a list of the keys for the specified catalog.  The order of the keys
is maintained.
 * $catalog: [/bali/collections/Catalog](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Catalog.bali)
 * $result: [/bali/collections/List](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/List.bali)($itemType: [/bali/abstractions/Element](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Element.bali))

### $last($range)
This function returns the last number in the specified range, or `none` if it does not exist.
 * $range: [/bali/elements/Range](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Range.bali)
 * $result: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)

### $later($moment, $duration)
This function returns the moment in time that is later than the specified moment in time
by the specified duration of time.
 * $moment: [/bali/elements/Moment](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Moment.bali)
 * $duration: [/bali/elements/Duration](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Duration.bali)
 * $result: [/bali/elements/Moment](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Moment.bali)

### $levels($version)
This function returns a list of numbers corresponding to the version levels for the specified
version string.
 * $version: [/bali/elements/Version](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Version.bali)
 * $result: [/bali/collections/List](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/List.bali)($itemType: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali))

### $list($items, [$parameters])
This function returns a new list containing the specified items and parameterized
using the specified parameters.
 * $items: [/bali/abstractions/Collection](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Collection.bali)
 * $parameters: [/bali/collections/Catalog](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Catalog.bali)
 * $result: [/bali/collections/List](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/List.bali)

### $logarithm($base, $value)
This function returns the number which is the logarithm for the specified base number
of the specified number value.
 * $base: [/bali/elements/Number](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Number.bali)
 * $value: [/bali/elements/Number](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Number.bali)
 * $result: [/bali/elements/Number](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Number.bali)

### $magnitude($number)
This function returns the magnitude of the specified complex number.
 * $number: [/bali/elements/Number](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Number.bali)
 * $result: [/bali/interfaces/Continuous](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Continuous.bali)

### $millisecond($moment)
This function returns a number representing the millisecond part of the specified moment.
 * $moment: [/bali/elements/Moment](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Moment.bali)
 * $result: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)($range: `0..999`)

### $milliseconds($duration)
This function returns the number of milliseconds in the specified duration.
 * $duration: [/bali/elements/Duration](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Duration.bali)
 * $result: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)

### $minute($moment)
This function returns a number representing the minute part of the specified moment.
 * $moment: [/bali/elements/Moment](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Moment.bali)
 * $result: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)($range: `0..59`)

### $minutes($duration)
This function returns the number of minutes in the specified duration.
 * $duration: [/bali/elements/Duration](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Duration.bali)
 * $result: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)

### $month($moment)
This function returns a number representing the month part of the specified moment.
 * $moment: [/bali/elements/Moment](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Moment.bali)
 * $result: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)($range: `1..12`)

### $months($duration)
This function returns the number of months in the specified duration.
 * $duration: [/bali/elements/Duration](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Duration.bali)
 * $result: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)

### $next($iterator)
This function returns the item following the current slot position for the specified iterator.
 * $iterator: [/bali/abstractions/Iterator](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Iterator.bali)
 * $result: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)

### $nextVersion($version, $level)
This function returns the next version string for the specified version string incremented at
the specified level.
 * $version: [/bali/elements/Version](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Version.bali)
 * $level: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)($range: `0..`)
 * $result: [/bali/elements/Version](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Version.bali)

### $not($logical)
This function returns the logical inverse (NOT) of the specified logical component.
 * $logical: [/bali/interfaces/Logical](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Logical.bali)
 * $result: [/bali/interfaces/Logical](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Logical.bali)

### $now()
This function returns the current moment in time.
 * $result: [/bali/elements/Moment](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Moment.bali)

### $or($first, $second)
This function returns the logical disjunction (OR) of the specified logical components.
The logical components must be of the same type.
 * $first: [/bali/interfaces/Logical](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Logical.bali)
 * $second: [/bali/interfaces/Logical](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Logical.bali)
 * $result: [/bali/interfaces/Logical](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Logical.bali)

### $parameter($component, $key)
This function returns the parameter value associated with the specified key in the parameters
for the specified component, or `none` if the parameter does not exist.
 * $component: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $key: [/bali/abstractions/Element](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Element.bali)
 * $result: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)

### $parameters($component)
This function returns the catalog of parameters associated with the specified component.
 * $component: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $result: [/bali/collections/Catalog](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Catalog.bali)

### $parent($tree)
This function returns the parent component for the specified tree.
 * $tree: [/bali/collections/Tree](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Tree.bali)
 * $result: [/bali/collections/Tree](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Tree.bali)

### $path($reference)
This function returns as text the path part of the specified reference.
 * $reference: [/bali/elements/Reference](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Reference.bali)
 * $result: [/bali/elements/Text](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Text.bali)

### $phase($number)
This function returns the phase angle of the specified complex number.
 * $number: [/bali/elements/Number](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Number.bali)
 * $result: [/bali/elements/Angle](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Angle.bali)

### $previous($iterator)
This function returns the item preceding the current slot position for the specified iterator.
 * $iterator: [/bali/abstractions/Iterator](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Iterator.bali)
 * $result: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)

### $probability()
This function returns a new random probability in the range from `0` (`false`) to `1` (`true`).
 * $result: [/bali/elements/Probability](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Probability.bali)

### $procedure($statements, [$parameters])
This function returns a new procedure component composed of the specified statements and
parameterized using the specified parameters.
 * $statements: [/bali/structures/Statements](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/structures/Statements.bali)
 * $parameters: [/bali/collections/Catalog](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Catalog.bali)
 * $result: [/bali/structures/Procedure](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/structures/Procedure.bali)

### $product($first, $second)
This function returns a number that is the product of the first specified number and the second
specified number.
 * $first: [/bali/elements/Number](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Number.bali)
 * $second: [/bali/elements/Number](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Number.bali)
 * $result: [/bali/elements/Number](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Number.bali)

### $query($reference)
This function returns as text the query part of the specified reference.
 * $reference: [/bali/elements/Reference](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Reference.bali)
 * $result: [/bali/elements/Text](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Text.bali)

### $queue($items, [$parameters])
This function returns a new queue containing the specified items and parameterized
using the specified parameters.
 * $items: [/bali/abstractions/Collection](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Collection.bali)
 * $parameters: [/bali/collections/Catalog](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Catalog.bali)
 * $result: [/bali/collections/Queue](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Queue.bali)

### $quotient($first, $second)
This function returns a number that is the quotient of the first specified number and the second
specified number.
 * $first: [/bali/elements/Number](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Number.bali)
 * $second: [/bali/elements/Number](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Number.bali)
 * $result: [/bali/elements/Number](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Number.bali)

### $radians($angle)
This function returns the number of radians that is represented by the specified angle.
 * $angle: [/bali/elements/Angle](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Angle.bali)
 * $result: [/bali/interfaces/Continuous](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Continuous.bali)($range: `-π..π`)

### $range([$first], [$last], [$parameters])
This function returns a range element defined by the specified first and last numbers and
parameterized by the specified parameters.
 * $first: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)
 * $last: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)
 * $parameters: [/bali/collections/Catalog](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Catalog.bali)
 * $result: [/bali/elements/Range](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Range.bali)

### $real($continuous)
This function returns the value of a continuous component as a real number.
 * $continuous: [/bali/interfaces/Continuous](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Continuous.bali)
 * $result: [/bali/interfaces/Continuous](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Continuous.bali)

### $reciprocal($number)
This function returns the number that is the reciprocal of the specified number.
 * $number: [/bali/elements/Number](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Number.bali)
 * $result: [/bali/elements/Number](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Number.bali)

### $remainder($first, $second)
This function returns a number that is the *remainder* of the quotient of the first specified number
and the second specified number.
 * $first: [/bali/elements/Number](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Number.bali)
 * $second: [/bali/elements/Number](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Number.bali)
 * $result: [/bali/elements/Number](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Number.bali)

### $removeAll($collection)
This function removes all items from the specified collection.  It returns the updated collection.
 * $collection: [/bali/abstractions/Collection](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Collection.bali)
 * $result: [/bali/abstractions/Collection](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Collection.bali)

### $removeAttribute($catalog, $key)
This function removes from the specified catalog the value associated with the specified key.  The
updated catalog is returned.
 * $catalog: [/bali/collections/Catalog](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Catalog.bali)
 * $key: [/bali/abstractions/Element](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Element.bali)
 * $result: [/bali/collections/Catalog](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Catalog.bali)

### $removeAttributes($catalog, $keys)
This function removes from the specified catalog the values associated with the specified keys.  The
updated catalog is returned.
 * $catalog: [/bali/collections/Catalog](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Catalog.bali)
 * $keys: [/bali/collections/List](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/List.bali)($itemType: [/bali/abstractions/Element](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Element.bali))
 * $result: [/bali/collections/Catalog](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Catalog.bali)

### $removeHead($queue)
This function removes from the specified queue the head item and returns it.
 * $queue: [/bali/collections/Queue](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Queue.bali)
 * $result: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)

### $removeIndex($list, $index)
This function removes from the specified list the item at the specified index.  The updated
list is returned.
 * $list: [/bali/collections/List](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/List.bali)
 * $index: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)
 * $result: [/bali/collections/List](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/List.bali)

### $removeItem($set, $item)
This function removes from the specified set the specified item.  The updated set is returned.
 * $set: [/bali/collections/Set](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Set.bali)
 * $item: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $result: [/bali/collections/Set](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Set.bali)

### $removeItems($set, $items)
This function removes from the specified set the specified items.  The updated set is returned.
 * $set: [/bali/collections/Set](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Set.bali)
 * $items: [/bali/abstractions/Collection](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Collection.bali)
 * $result: [/bali/collections/Set](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Set.bali)

### $removeRange($list, $range)
This function removes from the specified list the items for the specified index range.  The
updated list is returned.
 * $list: [/bali/collections/List](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/List.bali)
 * $range: [/bali/elements/Range](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Range.bali)
 * $result: [/bali/collections/List](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/List.bali)

### $removeTop($stack)
This function removes from the specified stack the top item and returns it.
 * $stack: [/bali/collections/Stack](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Stack.bali)
 * $result: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)

### $reverseItems($sortable)
This function reverses the order of the items in the specified sortable collection.  The updated
sortable collection is returned.
 * $sortable: [/bali/interfaces/Sortable](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Sortable.bali)
 * $result: [/bali/interfaces/Sortable](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Sortable.bali)

### $sans($first, $second)
This function returns the logical material nonimplication (SANS) of the specified logical components.
The logical components must be of the same type.
 * $first: [/bali/interfaces/Logical](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Logical.bali)
 * $second: [/bali/interfaces/Logical](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Logical.bali)
 * $result: [/bali/interfaces/Logical](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Logical.bali)

### $scaled($scalable, $factor)
This function returns the specified scalable component multiplied by the specified factor.
 * $scalable: [/bali/interfaces/Scalable](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Scalable.bali)
 * $factor: [/bali/interfaces/Continuous](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Continuous.bali)
 * $result: [/bali/interfaces/Scalable](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Scalable.bali)

### $scheme($reference)
This function returns as text the scheme part of the specified reference.
 * $reference: [/bali/elements/Reference](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Reference.bali)
 * $result: [/bali/elements/Text](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Text.bali)

### $second($moment)
This function returns a number representing the second part of the specified moment.
 * $moment: [/bali/elements/Moment](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Moment.bali)
 * $result: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)($range: `0..60`) Note: this allows for a _leap second_ to be added.

### $seconds($duration)
This function returns the number of seconds in the specified duration.
 * $duration: [/bali/elements/Duration](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Duration.bali)
 * $result: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)

### $set($items, [$parameters])
This function returns a new set containing the specified items and parameterized
using the specified parameters.
 * $items: [/bali/abstractions/Collection](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Collection.bali)
 * $parameters: [/bali/collections/Catalog](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Catalog.bali)
 * $result: [/bali/collections/Set](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Set.bali)

### $setAttribute($composite, $key, $value)
This function sets the specified attribute in the specified composite component to the
specified value.  The updated composite component is returned.
 * $composite: [/bali/interfaces/Composite](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Composite.bali)
 * $key: [/bali/abstractions/Element](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Element.bali)
 * $value: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $result: [/bali/interfaces/Composite](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Composite.bali)

### $setItem($list, $index, $item)
This function sets the value at the specified index in the specified list to the specified item.  The
updated list is returned.
 * $list: [/bali/collections/List](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/List.bali)
 * $index: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)
 * $item: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $result: [/bali/collections/List](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/List.bali)

### $setParameter($component, $key, $value)
This function sets the specified parameter in the specified component to the specified value.  The
updated component is returned.
 * $component: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $key: [/bali/abstractions/Element](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Element.bali)
 * $value: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $result: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)

### $shuffleItems($list)
This function randomly shuffles the order of the items in the specified list.  The updated list is returned.
 * $list: [/bali/collections/List](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/List.bali)
 * $result: [/bali/collections/List](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/List.bali)

### $sine($angle)
This function returns a number that is the ratio of the opposite side to the hypotenuse of a right
triangle with the specified angle.
 * $angle: [/bali/elements/Angle](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Angle.bali)
 * $result: [/bali/interfaces/Continuous](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Continuous.bali)

### $size($sequential)
This function returns the number of items that are in the specified sequence.
 * $sequential: [/bali/interfaces/Sequential](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Sequential.bali)
 * $result: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)($range: `0..`)

### $sortItems($sortable)
This function places the items in the specified sortable collection in their _natural_ order.  The
updated sortable collection is returned.
 * $sortable: [/bali/interfaces/Sortable](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Sequential.bali)
 * $result: [/bali/interfaces/Sortable](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Sequential.bali)

### $stack($items, [$parameters])
This function returns a new stack containing the specified items and parameterized
using the specified parameters.
 * $items: [/bali/abstractions/Collection](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Collection.bali)
 * $parameters: [/bali/collections/Catalog](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Catalog.bali)
 * $result: [/bali/collections/Stack](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Stack.bali)

### $statements($procedure)
This function returns the statement tree that define the specified procedure.
 * $procedure: [/bali/structures/Procedure](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/structures/Procedure.bali)
 * $result: [/bali/collections/Tree](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Tree.bali)

### $sum($first, $second)
This function returns the sum of the two specified scalables.  Both scalables must
be of the same type.
 * $first: [/bali/interfaces/Scalable](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Scalable.bali)
 * $second: [/bali/interfaces/Scalable](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Scalable.bali)
 * $result: [/bali/interfaces/Scalable](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Scalable.bali)

### $supplement($angle)
This function returns an angle that is the supplement of the specified angle. The supplementary
angle adds to the specified angle to equal `π`.
 * $angle: [/bali/elements/Angle](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Angle.bali)
 * $result: [/bali/elements/Angle](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Angle.bali)

### $supportsInterface($component, $interface)
This function determines whether or not any of the ancestors of the specified component support
the specified interface name.
 * $component: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $interface: [/bali/elements/Name](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Name.bali)
 * $result: [/bali/elements/Probability](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Probability.bali)($boolean: `true`)

### $tag($size)
This function returns a new random tag with the specified number of bytes.
 * $size: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)($range: `1..64`)
 * $result: [/bali/elements/Tag](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Tag.bali)

### $tangent($angle)
This function returns a number that is the ratio of the opposite side to the adjacent side of a
right triangle with the specified angle.
 * $angle: [/bali/elements/Angle](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Angle.bali)
 * $result: [/bali/interfaces/Continuous](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Continuous.bali)

### $toEnd($iterator)
This function moves the specified iterator to the slot that is just past the last item in the
sequence being iterated over.
 * $iterator: [/bali/abstractions/Iterator](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Iterator.bali)
 * $result: [/bali/abstractions/Iterator](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Iterator.bali)

### $top($stack)
This function returns the item that is currently on top of the specified stack.  The stack is
not affected.
 * $stack: [/bali/collections/Stack](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Stack.bali)
 * $result: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)

### $toSlot($iterator, $slot)
This function moves the specified iterator to the specified slot in the sequence being iterated
over.
 * $iterator: [/bali/abstractions/Iterator](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Iterator.bali)
 * $slot: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)($range: `0..`)
 * $result: [/bali/abstractions/Iterator](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Iterator.bali)

### $toStart($iterator)
This function moves the specified iterator to the slot that is just before the first item in the
sequence being iterated over.
 * $iterator: [/bali/abstractions/Iterator](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Iterator.bali)
 * $result: [/bali/abstractions/Iterator](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Iterator.bali)

### $tree($type, $children)
This function returns a new tree component of the specified type name containing the specified
children nodes.
 * $type: [/bali/elements/Name](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Name.bali)
 * $children: [/bali/abstractions/Collection](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Collection.bali)
 * $result: [/bali/collections/Tree](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Tree.bali)

### $type($component)
This function returns the name of the type of the specified component.
 * $component: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $result: [/bali/elements/Name](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Name.bali)

### $value($association)
This function returns the value for the specified association.
 * $association: [/bali/structures/Association](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/structures/Association.bali)
 * $result: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)

### $weeks($duration)
This function returns the number of weeks in the specified duration.
 * $duration: [/bali/elements/Duration](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Duration.bali)
 * $result: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)

### $xor($first, $second)
This function returns the logical exclusive disjunction (XOR) of the specified logical components.
The logical components must be of the same type.
 * $first: [/bali/interfaces/Logical](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Logical.bali)
 * $second: [/bali/interfaces/Logical](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Logical.bali)
 * $result: [/bali/interfaces/Logical](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Logical.bali)

### $year($moment)
This function returns a number representing the year part of the specified moment.
 * $moment: [/bali/elements/Moment](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Moment.bali)
 * $result: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)

### $years($duration)
This function returns the number of years in the specified duration.
 * $duration: [/bali/elements/Duration](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Duration.bali)
 * $result: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)

