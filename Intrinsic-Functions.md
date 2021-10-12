<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### Contents
 * [`A - C`](#AddItemCollection-Item)
 * [`D - H`](#DayMoment)
 * [`I - M`](#ImaginaryNumber)
 * [`N - R`](#NextIterator)
 * [`S - Z`](#SansFirst-Second)

### $addItem($collection, $item)
This function attempts to add the specified item to the specified collection.  It returns the
updated collection.
 * $collection: [/bali/abstractions/Collection](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Collection.bali)
 * $item: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $result: [/bali/abstractions/Collection](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Collection.bali)

### $ancestry($component)
This function returns a list of names for the types that the specified component has in its
ancestry.
 * $component: [/bali/interfaces/Reflective](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Reflective.bali)
 * $result: [/bali/collections/List](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/List.bali)($itemType: [/bali/elements/Name](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Name.bali))

### $and($first, $second)
This function returns the logical conjunction (AND) of the specified logical components.
The logical components must be of the same type.
 * $first: [/bali/libraries/Logical](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/libraries/Logical.bali)
 * $second: [/bali/libraries/Logical](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/libraries/Logical.bali)
 * $result: [/bali/libraries/Logical](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/libraries/Logical.bali)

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
 * $first: [/bali/interfaces/Comparable](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Comparable.bali)
 * $component: [/bali/interfaces/Comparable](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Comparable.bali)
 * $result: [/bali/elements/Boolean](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Boolean.bali)

### $areSame($first, $second)
This function determines whether or not the specified components are actually the same component.
 * $first: [/bali/interfaces/Comparable](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Comparable.bali)
 * $component: [/bali/interfaces/Comparable](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Comparable.bali)
 * $result: [/bali/elements/Boolean](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Boolean.bali)

### $association($key, $value)
This function returns a new association between the specified key and value.
 * $key: [/bali/abstractions/Element](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Element.bali)
 * $value: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $result: [/bali/collections/Association](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Association.bali)

### $attribute($composite, $key)
This function returns the attribute value associated with the specified key from the specified composite component.
 * $composite: [/bali/interfaces/Composite](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Composite.bali)
 * $key: [/bali/abstractions/Element](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Element.bali)
 * $result: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)

### $authority($resource)
This function returns as text the authority part of the specified resource.
 * $resource: [/bali/elements/Resource](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Resource.bali)
 * $result: [/bali/elements/Text](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Text.bali)

### $base02($binary, [$indentation])
This function returns as text a base 2 encoding of the specified binary string prepending the
specified indentation to each line.
 * $binary: [/bali/elements/Binary](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Binary.bali)
 * $indentation: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)($range: `0..10`)
 * $result: [/bali/elements/Text](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Text.bali)

### $base16($binary, [$indentation])
This function returns as text a base 16 encoding of the specified binary string prepending the
specified indentation to each line.
 * $binary: [/bali/elements/Binary](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Binary.bali)
 * $indentation: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)($range: `0..10`)
 * $result: [/bali/elements/Text](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Text.bali)

### $base32($binary, [$indentation])
This function returns as text a base 32 encoding of the specified binary string prepending the
specified indentation to each line.
 * $binary: [/bali/elements/Binary](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Binary.bali)
 * $indentation: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)($range: `0..10`)
 * $result: [/bali/elements/Text](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Text.bali)

### $base64($binary, [$indentation])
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

### $bytes($tag)
This function returns a binary string containing the bytes that make up the specified tag.
 * $tag: [/bali/elements/Tag](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Tag.bali)
 * $result: [/bali/elements/Binary](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Binary.bali)

### $catalog([$parameters])
This function returns a new empty catalog parameterized using the specified parameters.
 * $parameters: [/bali/collections/Catalog](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Catalog.bali)
 * $result: [/bali/collections/Catalog](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Catalog.bali)

### $chain($first, $second)
This function returns a new chainable component that is the result of appending the second specified
chainable component to the first specified chainable component.  Both components must be of the same type.
 * $first: [/bali/libraries/Chainable](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/libraries/Chainable.bali)
 * $second: [/bali/libraries/Chainable](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/libraries/Chainable.bali)
 * $result: [/bali/libraries/Chainable](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/libraries/Chainable.bali)

### $citation($document)
This function returns a citation to the specified document.
 * $document: [/bali/collections/Catalog](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Catalog.bali)
 * $result: [/bali/collections/Catalog](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Catalog.bali)($type: `/bali/notary/Citation`)

### $code($procedure)
This function returns the statement tree structure that define the specified procedure.
 * $procedure: [/bali/trees/Procedure](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/trees/Procedure.bali)
 * $result: [/bali/trees/Node](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/trees/Node.bali)

### $coinToss($weight)
This function returns the results of a random coin toss where the coin is weighted with the specified
probability.
 * $weight: [/bali/elements/Probability](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Probability.bali)
 * $result: [/bali/elements/Boolean](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Boolean.bali)

### $comparator()
This function returns a canonical comparator agent that can be used to rank components in their _natural_
order.
 * $result: [/bali/abstractions/Comparator](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Comparator.bali)

### $complement($angle)
This function returns an angle component that is the complement of the specified angle component. The
complementary angle adds to the specified angle to equal `π/2`.
 * $angle: [/bali/elements/Angle](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Angle.bali)
 * $result: [/bali/elements/Angle](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Angle.bali)

### $component($source)
This function returns the component defined by the specified source text.
 * $source: [/bali/elements/Text](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Text.bali)($mediaType: `"application/bali"`)
 * $result: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)

### $conjugate($number)
This function returns the complex conjugate of the specified complex number.
 * $number: [/bali/elements/Number](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Number.bali)
 * $result: [/bali/elements/Number](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Number.bali)

### $connector($range)
This function returns the endpoint inclusion connector text string for the specified range.
 * $range: [/bali/collection/Range](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collection/Range.bali)
 * $result: [/bali/strings/Text](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/strings/Text.bali)

### $cosine($angle)
This function returns a number that is the ratio of the adjacent side to the hypotenuse of a right
triangle with the specified angle component.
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
 * $first: [/bali/libraries/Scalable](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/libraries/Scalable.bali)
 * $second: [/bali/libraries/Scalable](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/libraries/Scalable.bali)
 * $result: [/bali/libraries/Scalable](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/libraries/Scalable.bali)

### $document($component)
This function returns a text document representation of the specified component.
 * $component: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $result: [/bali/elements/Text](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Text.bali)($mediaType: `"application/bali"`)

### $doesMatch($component, $pattern)
This function determines whether or not the specified component matches the specified
pattern.
 * $component: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $pattern: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $result: [/bali/elements/Boolean](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Boolean.bali)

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

### $effective($range)
This function the effective range of integers for the specified range.
 * $range: [/bali/collections/Range](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Range.bali)
 * $result: [/bali/collections/Range](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Range.bali)

### $emptyCollection($collection)
This function removes all items from the specified collection.  It returns the updated collection.
 * $collection: [/bali/abstractions/Collection](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Collection.bali)
 * $result: [/bali/abstractions/Collection](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Collection.bali)

### $exponential($base, $exponent)
This function returns the number which is the specified base number raised to the specified
exponent.
 * $base: [/bali/elements/Number](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Number.bali)
 * $exponent: [/bali/elements/Number](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Number.bali)
 * $result: [/bali/elements/Number](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Number.bali)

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

### $fragment($resource)
This function returns as text the fragment part of the specified resource.
 * $resource: [/bali/elements/Resource](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Resource.bali)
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
 * $result: [/bali/elements/Boolean](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Boolean.bali)

### $hasPrevious($iterator)
This function determines whether or not the specified iterator has another item before the
current slot.
 * $iterator: [/bali/abstractions/Iterator](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Iterator.bali)
 * $result: [/bali/elements/Boolean](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Boolean.bali)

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

### $html($component, $style)
This function returns an HTML representation of the specified component using the specified style sheet for
formatting.
 * $component: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $style: [/bali/elements/Resource](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Resource.bali)
 * $result: [/bali/elements/Text](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Text.bali)($mediaType: `"text/html"`)

### $imaginary($number)
This function returns the imaginary part of the specified complex number.
 * $number: [/bali/elements/Number](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Number.bali)
 * $result: [/bali/libraries/Numerical](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/libraries/Numerical.bali)

### $insertItem($list, $slot, $item)
This function inserts the specified item into the specified list in the specified slot.
It returns the updated list.
 * $list: [/bali/collections/List](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/List.bali)
 * $slot: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)
 * $item: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $result: [/bali/collections/List](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/List.bali)

### $insertItems($list, $slot, $item)
This function inserts the specified sequence of items into the specified list in the specified slot.
It returns the updated list.
 * $list: [/bali/collections/List](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/List.bali)
 * $slot: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)
 * $item: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $result: [/bali/collections/List](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/List.bali)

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
 * $scalable: [/bali/libraries/Scalable](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/libraries/Scalable.bali)
 * $result: [/bali/libraries/Scalable](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/libraries/Scalable.bali)

### $isEnumerable($range)
This function determines whether or not the specified ranges is an enumerable range of integers.
 * $range: [/bali/collections/Range](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Range.bali)
 * $result: [/bali/elements/Boolean](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Boolean.bali)

### $isLess($first, $second)
This function determines whether or not the value of the first specified component is less
than the value of the second specified component.
 * $first: [/bali/interfaces/Comparable](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Comparable.bali)
 * $second: [/bali/interfaces/Comparable](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Comparable.bali)
 * $result: [/bali/elements/Boolean](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Boolean.bali)

### $isMore($first, $second)
This function determines whether or not the value of the first specified component is more
than the value of the second specified component.
 * $first: [/bali/interfaces/Comparable](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Comparable.bali)
 * $second: [/bali/interfaces/Comparable](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Comparable.bali)
 * $result: [/bali/elements/Boolean](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Boolean.bali)

### $isNegative($polarized)
This function determines whether or not the specified polarized component has a negative numerical value.
 * $polarized: [/bali/interfaces/Polararized](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Polararized.bali)
 * $result: [/bali/elements/Boolean](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Boolean.bali)

### $isSignificant($component)
This function determines whether or not the specified component has an _interesting_ value.  Values
that are **not** considered interesting include `none`, `false`, `""`, `''`, `[ ]`, `[:]`, `0`, `0%`, `~0`,
`~P0D`and probabilities that are less than `.5`.
 * $component: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $result: [/bali/elements/Boolean](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Boolean.bali)

### $item($sequential, $index)
This function returns the item that is at the specified index in the specified sequence.
 * $sequential: [/bali/interfaces/Sequential](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Sequential.bali)
 * $index: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)
 * $result: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)

### $iterator($sequential)
This function returns an iterator for the specified sequence.
 * $sequential: [/bali/interfaces/Sequential](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Sequential.bali)
 * $result: [/bali/abstractions/Iterator](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Iterator.bali)

### $key($association)
This function returns the key for the specified association.
 * $association: [/bali/collections/Association](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Association.bali)
 * $result: [/bali/abstractions/Element](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Element.bali)

### $keys($catalog)
This function returns the list of keys for the specified catalog.
 * $catalog: [/bali/collection/Catalog](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collection/Catalog.bali)
 * $result: [/bali/collection/List](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collection/List.bali)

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

### $list([$parameters])
This function returns a new empty list parameterized using the specified parameters.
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
 * $result: [/bali/libraries/Numerical](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/libraries/Numerical.bali)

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

### $nextVersion($version, [$level])
This function returns the next version string for the specified version string incremented at
the specified level.
 * $version: [/bali/elements/Version](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Version.bali)
 * $level: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)($range: `0..`)
 * $result: [/bali/elements/Version](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Version.bali)

### $node($type)
This function returns a new empty node component of the specified type name.
 * $type: [/bali/elements/Name](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Name.bali)
 * $result: [/bali/trees/Node](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/trees/Node.bali)

### $not($logical)
This function returns the logical inverse (NOT) of the specified logical component.
 * $logical: [/bali/libraries/Logical](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/libraries/Logical.bali)
 * $result: [/bali/libraries/Logical](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/libraries/Logical.bali)

### $now()
This function returns the current moment in time.
 * $result: [/bali/elements/Moment](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Moment.bali)

### $or($first, $second)
This function returns the logical disjunction (OR) of the specified logical components.
The logical components must be of the same type.
 * $first: [/bali/libraries/Logical](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/libraries/Logical.bali)
 * $second: [/bali/libraries/Logical](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/libraries/Logical.bali)
 * $result: [/bali/libraries/Logical](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/libraries/Logical.bali)

### $parameters($component)
This function returns the catalog of parameters associated with the specified component.
 * $component: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $result: [/bali/collections/Catalog](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Catalog.bali)

### $path($resource)
This function returns as text the path part of the specified resource.
 * $resource: [/bali/elements/Resource](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Resource.bali)
 * $result: [/bali/elements/Text](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Text.bali)

### $phase($number)
This function returns the phase angle of the specified complex number.
 * $number: [/bali/elements/Number](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Number.bali)
 * $result: [/bali/elements/Angle](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Angle.bali)

### $previous($iterator)
This function returns the item preceding the current slot position for the specified iterator.
 * $iterator: [/bali/abstractions/Iterator](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Iterator.bali)
 * $result: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)

### $procedure($code, [$parameters])
This function returns a new procedure component containing the specified code and parameterized using
the specified parameters.
 * $code: [/bali/trees/Code](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/trees/Code.bali)
 * $parameters: [/bali/collections/Catalog](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Catalog.bali)
 * $result: [/bali/trees/Procedure](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/trees/Procedure.bali)

### $product($first, $second)
This function returns a number that is the product of the first specified number and the second
specified number.
 * $first: [/bali/elements/Number](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Number.bali)
 * $second: [/bali/elements/Number](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Number.bali)
 * $result: [/bali/elements/Number](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Number.bali)

### $query($resource)
This function returns as text the query part of the specified resource.
 * $resource: [/bali/elements/Resource](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Resource.bali)
 * $result: [/bali/elements/Text](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Text.bali)

### $queue([$parameters])
This function returns a new empty queue parameterized using the specified parameters.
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

### $random()
This function returns a new random probability in the range from `0` (`false`) to `1` (`true`).
 * $result: [/bali/elements/Probability](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Probability.bali)

### $range([$first], [$last], [$parameters])
This function returns a range element defined by the specified first and last numbers and
parameterized by the specified parameters.
 * $first: [/bali/abstractions/Element](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Element.bali)
 * $last: [/bali/abstractions/Element](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Element.bali)
 * $parameters: [/bali/collections/Catalog](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Catalog.bali)
 * $result: [/bali/elements/Range](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Range.bali)

### $ranking($first, $second)
This function returns the relative ranking of the specified components using a canonical comparator.
 * $first: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $second: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $result: [/bali/libraries/Numerical](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/libraries/Numerical.bali)

### $real($numerical)
This function returns the value of a numerical component as a real number.
 * $numerical: [/bali/libraries/Numerical](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/libraries/Numerical.bali)
 * $result: [/bali/libraries/Numerical](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/libraries/Numerical.bali)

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

### $removeAttribute($catalog, $key)
This function removes from the specified catalog the value associated with the specified key.  The
updated catalog is returned.
 * $catalog: [/bali/collections/Catalog](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Catalog.bali)
 * $key: [/bali/abstractions/Element](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Element.bali)
 * $result: [/bali/collections/Catalog](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Catalog.bali)

### $removeHead($queue)
This function removes from the specified queue the head item and returns it.
 * $queue: [/bali/collections/Queue](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Queue.bali)
 * $result: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)

### $removeIndex($list, $index)
This function removes from the specified list the item at the specified index.  The removed item is returned.
 * $list: [/bali/collections/List](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/List.bali)
 * $index: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)
 * $result: [/bali/collections/List](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/List.bali)

### $removeIndices($list, $indices)
This function removes from the specified list the items at the specified indices.  The indices must be in
increasing order or the results are unpredictable.  A list of the removed items is returned.
 * $list: [/bali/collections/List](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/List.bali)
 * $indices: [/bali/interfaces/Sequential](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Sequential.bali)($itemType: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)
 * $result: [/bali/collections/List](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/List.bali)

### $removeItem($set, $item)
This function removes from the specified set the specified item.  The updated set is returned.
 * $set: [/bali/collections/Set](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Set.bali)
 * $item: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $result: [/bali/collections/Set](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Set.bali)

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
 * $first: [/bali/libraries/Logical](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/libraries/Logical.bali)
 * $second: [/bali/libraries/Logical](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/libraries/Logical.bali)
 * $result: [/bali/libraries/Logical](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/libraries/Logical.bali)

### $scaled($scalable, $factor)
This function returns the specified scalable component multiplied by the specified factor.
 * $scalable: [/bali/libraries/Scalable](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/libraries/Scalable.bali)
 * $factor: [/bali/libraries/Numerical](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/libraries/Numerical.bali)
 * $result: [/bali/libraries/Scalable](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/libraries/Scalable.bali)

### $scheme($resource)
This function returns as text the scheme part of the specified resource.
 * $resource: [/bali/elements/Resource](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Resource.bali)
 * $result: [/bali/elements/Text](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Text.bali)

### $second($moment)
This function returns a number representing the second part of the specified moment.
 * $moment: [/bali/elements/Moment](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Moment.bali)
 * $result: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)($range: `0..60`) Note: this allows for a _leap second_ to be added.

### $seconds($duration)
This function returns the number of seconds in the specified duration.
 * $duration: [/bali/elements/Duration](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Duration.bali)
 * $result: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)

### $set([$parameters])
This function returns a new empty set parameterized using the specified parameters.
 * $parameters: [/bali/collections/Catalog](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Catalog.bali)
 * $result: [/bali/collections/Set](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Set.bali)

### $setAttribute($composite, $key, $value)
This function sets the specified attribute in the specified composite component to the
specified value.  The updated composite component is returned.
 * $composite: [/bali/interfaces/Composite](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Composite.bali)
 * $key: [/bali/abstractions/Element](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Element.bali)
 * $value: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $result: [/bali/interfaces/Composite](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Composite.bali)

### $setFirst($range, $value)
This function sets the first value of the specified range to the specified value.  The updated range
is returned.
 * $range: [/bali/collections/Range](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Range.bali)
 * $value: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $result: [/bali/collections/Range](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Range.bali)

### $setItem($list, $index, $item)
This function sets the value at the specified index in the specified list to the specified item.  The
updated list is returned.
 * $list: [/bali/collections/List](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/List.bali)
 * $index: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)
 * $item: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $result: [/bali/collections/List](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/List.bali)

### $setLast($range, $value)
This function sets the last value of the specified range to the specified value.  The updated range
is returned.
 * $range: [/bali/collections/Range](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Range.bali)
 * $value: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $result: [/bali/collections/Range](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Range.bali)

### $setParameter($component, $key, $value)
This function sets the specified parameter in the specified component to the specified value.  The
updated component is returned.
 * $component: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $key: [/bali/abstractions/Element](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Element.bali)
 * $value: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $result: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)

### $setValue($association, $value)
This function sets the value of the specified association to the specified value.  The updated association
is returned.
 * $association: [/bali/collections/Association](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Association.bali)
 * $value: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $result: [/bali/collections/Association](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Association.bali)

### $shuffleItems($list)
This function randomly shuffles the order of the items in the specified list.  The updated list is returned.
 * $list: [/bali/collections/List](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/List.bali)
 * $result: [/bali/collections/List](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/List.bali)

### $sine($angle)
This function returns a number that is the ratio of the opposite side to the hypotenuse of a right
triangle with the specified angle component.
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

### $sorter([$comparator])
This function returns a merge sorter agent that can be used to sort the items in a sortable collection using the
specified comparator agent.
 * $comparator: [/bali/abstractions/Comparator](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Comparator.bali)
 * $result: [/bali/abstractions/Sorter](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Sorter.bali)

### $source($component, [$indentation])
This function returns a text narrative representation of the specified component prepending
the specified indentation to each line.
 * $component: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)
 * $indentation: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)($range: `[0..10]`)
 * $result: [/bali/elements/Text](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Text.bali)($mediaType: `"application/bali"`)

### $stack([$parameters])
This function returns a new empty stack parameterized using the specified parameters.
 * $parameters: [/bali/collections/Catalog](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Catalog.bali)
 * $result: [/bali/collections/Stack](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Stack.bali)

### $sum($first, $second)
This function returns the sum of the two specified scalables.  Both scalables must
be of the same type.
 * $first: [/bali/libraries/Scalable](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/libraries/Scalable.bali)
 * $second: [/bali/libraries/Scalable](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/libraries/Scalable.bali)
 * $result: [/bali/libraries/Scalable](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/libraries/Scalable.bali)

### $supplement($angle)
This function returns an angle component that is the supplement of the specified angle component. The
supplementary angle adds to the specified angle to equal `π`.
 * $angle: [/bali/elements/Angle](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Angle.bali)
 * $result: [/bali/elements/Angle](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Angle.bali)

### $tag([$size])
This function returns a new random tag with the specified number of bytes.
 * $size: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)($range: `1..64`)
 * $result: [/bali/elements/Tag](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Tag.bali)

### $tangent($angle)
This function returns a number that is the ratio of the opposite side to the adjacent side of a
right triangle with the specified angle component.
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

### $validVersion($current, $next)
This function determines whether or not the specified next version string is a valid subsequent version string
for the specified version string.
 * $current: [/bali/elements/Version](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Version.bali)
 * $next: [/bali/elements/Version](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Version.bali)
 * $result: [/bali/elements/Boolean](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Boolean.bali)

### $value($association)
This function returns the value for the specified association.
 * $association: [/bali/collections/Association](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/collections/Association.bali)
 * $result: [/bali/abstractions/Component](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/abstractions/Component.bali)

### $weeks($duration)
This function returns the number of weeks in the specified duration.
 * $duration: [/bali/elements/Duration](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Duration.bali)
 * $result: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)

### $xor($first, $second)
This function returns the logical exclusive disjunction (XOR) of the specified logical components.
The logical components must be of the same type.
 * $first: [/bali/libraries/Logical](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/libraries/Logical.bali)
 * $second: [/bali/libraries/Logical](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/libraries/Logical.bali)
 * $result: [/bali/libraries/Logical](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/libraries/Logical.bali)

### $year($moment)
This function returns a number representing the year part of the specified moment.
 * $moment: [/bali/elements/Moment](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Moment.bali)
 * $result: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)

### $years($duration)
This function returns the number of years in the specified duration.
 * $duration: [/bali/elements/Duration](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/elements/Duration.bali)
 * $result: [/bali/interfaces/Discrete](https://github.com/craterdog-bali/bali-core-components/blob/master/src/bali/interfaces/Discrete.bali)

