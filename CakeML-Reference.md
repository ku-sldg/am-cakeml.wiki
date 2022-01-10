# Documentation for [CakeML](https://cakeml.org/) v1322 #

Feel free to edit and correct this document. As an example, try searching for "[List.length](#length-%CE%B1-list--int)" to find the function that computes the length of a list.

# Table of Contents #
1. [Top Level](#top-level)
   1. [Functions](#functions)
   1. [Datatypes](#datatypes)
1. [Standard Modules](#stdModules)
   1. [Alist](#alist)
   1. [Array](#array)
   1. [Bool](#bool)
   1. [Char](#char)
   1. [CommandLine](#cmdline)
   1. [Double](#double)
   1. [Hashtable](#hashtable)
   1. [Int](#int)
   1. [List](#list)
   1. [Map](#map)
   1. [Marshalling](#marshalling)
   1. [Option](#option)
   1. [Pair](#pair)
   1. [PrettyPrinter](#prettyprinter)
   1. [Rat](#rat)
   1. [Runtime](#runtime)
   1. [String](#string)
   1. [TextIO](#textio)
   1. [Vector](#vector)
   1. [Word8](#word8)
   1. [Word8Array](#word8array)
   1. [Word64](#word64)
1. [Exceptions](#exceptions)

# Top Level #

## Functions ##

### abs_diff: int → int → int ###
`abs_diff m n`

The absolute difference between two integers.

### const: α → β → α ###
`fun const x _ = x`

The constant function that ignores its second argument.

### curry: (α × β → γ) → α → β → γ ###
`fun curry f x y = f (x, y)`

This function transforms a function of a pair to its curried form. See also [`uncurry`](#uncurry-%CE%B1--%CE%B2--%CE%B3--%CE%B1--%CE%B2--%CE%B3).

### div: int → int → int ###
`m div n`

Raises an exception if the result cannot be represented or `n` is zero. See also [`mod`](#mod-int--int--int). Alias [`Int.div`](#div-int--int--int-1).

### even: int → bool ###
`even n`

A function which returns true exactly when its argument is even. See also [`odd`](#odd-int--bool).

### exp: int → int → int ###
`exp m n`

Integer exponentiation

### flip: (α → β → γ) → β → α → γ ###
`fun flip f x y = f y x`

This function takes a function of two arguments and returns a similar function of arguments in reverse order.

### fst: α × β → α ###
`fun fst (x, _) = x`

Projects a pair onto its first component. See also [`snd`](#snd-%CE%B1--%CE%B2--%CE%B2).

### funpow: (α → α) → int → α → α ###
`funpow f n`

Function powers

### id: α → α ###
`fun id x = x`

This is the identity function.

### least: (int → bool) → int ###
`least pred`

Returns the least non-negative integer which satisfies the predicate `pred`.

### max: int → int → int ###
`max m n`

Returns the largest of its two arguments. See also [`min`](#min-int--int--int).

### min: int → int → int ###
`min m n`

Returns the smallest of its two arguments. See also [`max`](#max-int--int--int).

### mod: int → int → int ###
` m mod n`

Raises an exception if the result cannot be represented or `n` is zero. See also [`div`](#div-int--int--int). Alias [`Int.mod`](#mod-int--int--int-1).

### not: bool → bool ###
`not b`

Returns the logical negation of its argument.

### o: (α → β) → (γ → α) → γ → β ###
`fun o f g x = f (g x)`

This is the composition of two functions.

### owhile: (α → bool) → (α → α) → α → α option ###
`owhile cond body init`

See also [`while`](#while-%CE%B1--bool--%CE%B1--%CE%B1--%CE%B1--%CE%B1).

### odd: int → bool ###
`odd n`

Tests whether the input is odd. See also [`even`](#even-int--bool).

### pre: int → int ###
`pre n`

Predecessor of given non-negative integer. Note that `pre` applied to any non-positive integer returns zero.

### print: string → unit ###
`print xs`

Prints the given string to standard output.

### print_app_list: string app_list → unit ###
`print_app_list x`

### print_int: int → unit ###
`print_int n`

Prints the given integer to standard output.

### repeat: (α → α) → α → β ###
`repeat f`

### snd: α × β → β ###
`fun snd (_, y) = y`

Projects a pair to its second component. See also [`fst`](#fst-%CE%B1--%CE%B2--%CE%B1).

### uncurry: (α → β → γ) → α × β → γ ###
`fun uncurry f (x, y) = f x y`

Uncurries a function. See also [`curry`](#curry-%CE%B1--%CE%B2--%CE%B3--%CE%B1--%CE%B2--%CE%B3).

### update: α → β → (α → β) → α → β ###
`fun update x y f z = if z == x then y else f x`

Create a modification of the function `f` where `x` maps to `y`.

### while: (α → bool) → (α → α) → α → α ###
`while cond body init`

See also [`owhile`](#owhile-%CE%B1--bool--%CE%B1--%CE%B1--%CE%B1--%CE%B1-option).

### +: int → int → int ###
`m + n`

Returns the sum of its two arguments. Raises an exception when the result cannot be represented. Alias [`Int.+`](#-int--int--int-2).

### -: int → int → int ###
`m - n`

Returns the difference of its two arguments. Raises an exception when the result cannot be represented. Alias [`Int.-`](#--int--int--int-1).

### *: int → int → int ###
`m * n`

Returns the product of its two arguments. Raises an exception when the result cannot be represented. Alias [`Int.*`](#-int--int--int-3).

### ~: int → int ###
`~n`

Returns the negation of its argument. Raises an exception when the result cannot be represented, e.g. `~2^(n-1)` as an `n`-bit integer. Alias [`Int.~`](#-int--int-1).

### =: α → α → bool ###
`x = y`

Equality

### <>: α → α → bool ###
`x <> y`

Not equal to

### <: int → int → bool ###
`m < n`

Returns true exactly when the first argument is strictly less than the second. Alias [`Int.<`](#-int--int--bool-4).

### >: int → int → bool ###
`m > n`

Returns true exactly when the first argument is strictly greater than the second. Alias [`Int.>`](#-int--int--bool-5).

### <=: int → int → bool ###
`m <= n`

Returns true exactly when the first argument is less than or equal to the second. Alias [`Int.<=`](#-int--int--bool-6).

### >=: int → int → bool ###
`m >= n`

Returns true exactly when the first argument is greater than or equal to the second. Alias [`Int.>=`](#-int--int--bool-7).

### @: α list → α list → α list ###
`xs @ ys`

Concatenates of two lists. Alias [`List.@`](#-%CE%B1-list--%CE%B1-list--%CE%B1-list-1).

### ^: string → string → string ###
`xs ^ ys`

Concatenate two strings. Aliases are [`String.strcat`](#strcat-string--string--string) and [`String.^`](#-string--string--string-1).

### :=: α ref → α → unit ###
`xr := value`
Assigns `value` to the reference `xr`.

### !: α ref → α ###
`! xr`

Returns the value stored in `xr`.

## Datatypes ##

### Boolean ###
`datatype bool = False | True`

### Polymorphic List ###
`datatype` α `list = [] | ::` α `(`α `list)`

### Option Type ###
`datatype` α `option = None | Some` α

### Ordering ###
`datatype ordering = Less | Greater | Equal`

### Unit ###
`datatype unit = ()`

# Standard Modules #

## Alist ##

### delete: (α × β) list → α → (α × β) list ###
`Alist.delete xys x`

Return a list of pairs which is like `xys` but with at most one pair whose first component is `x` removed.

### every: (α × β → bool) → (α × β) list → bool ###
`Alist.every pred xys`

Applies the predicate, `pred`, to every element of the list of pairs, `xys`, and returns true exactly when they all are true.

### lookup: (α × β) list → α → β option ###
`Alist.lookup xys x`

Searches through list `xys` for the first pair whose first component is `x`. If one is found, return `Some` of that value. Otherwise, return `None`.

### map: (α → β) → (γ × α) list → (γ × β) list ###
`Alist.map f xys`

Goes through the list `xys` and for each element pair `(x, y)` and replaces it with `(x, f y)`.

### update: (α × β) list → α × β → (α × β) list ###
`Alist.update xys (x, y)`

Return a list which is like `xys` but with the first pair whose first component is `x` replaced by `(x, y)`.

## Array ##

### all: (α → bool) → α Array.array → bool ###
`Array.all pred xs`

Applies the predicate, `pred`, to every element of the array, `xs`, and returns true exactly when they all are true. See also [`Array.exists`](#exists-%CE%B1--bool--%CE%B1-arrayarray--bool).

### app: (α → β) → α Array.array → unit ###
`Array.app f xs`

_Possible error_: Usually `f` returns the unit value.

### appi: (int → int → α) → int Array.array → unit ###
`Array.appi fi xs`

_Possible error_: Usually `f` returns the unit value.

### array: int → α → α Array.array ###
`Array.array size value`

Generate an array of size `size` each element being equal to `value`.

### arrayEmpty: unit → α Array.array ###
`Array.arrayEmpty ()`

Creates an empty array.

### collate: (α → β → ordering) → α Array.array → β Array.array → ordering ###
`Array.collate ord xs ys`

Performs a lexicographic ordering of the two arrays using the ordering `ord`.

### copy: α Array.array → α Array.array → int → unit ###
`Array.copy xs ys offset`

Copies the entire contents of array `xs` into array `ys`, starting from index `offset` in `ys`. An exception may be raised if `ys` is not large enough.

### copyVec: α Vector.vector → α Array.array → int → unit ###
`Array.copyVec xs ys offset`

Copies the entire contents of vector `xs` into array `ys`, starting from index `offset` in `ys`. An exception may be raised if `ys` is not large enough.

### exists: (α → bool) → α Array.array → bool ###
`Array.exists pred xs`

Applies the predicate, `pred`, to each element of the array, `xs`, and returns true exactly when there is at least one true result. See also [`Array.all`](#all-%CE%B1--bool--%CE%B1-arrayarray--bool).

### find: (α → bool) → α Array.array → α option ###
`Array.find pred xs`

Searches through the array `xs` for an element that results in true when the predicate `pred` is applied.

### findi: (int → α → bool) → α Array.array → (int × α) option ###
`Array.findi predi xs`

Searches through the array `xs` for an index and associated element that
results in true when the predicate `predi` is applied.

### foldl: (α → β → β) → β → α Array.array → β ###
`Array.foldl oper init xs`

Folds the operation `oper` through the array `xs`, increasing through the indices, starting with the initial value `init`.

_Possible error_: Type signature should be (α → β → α) → α → β Array.array → β.

### foldli: (int → α → β → β) → β → α Array.array → β ###
`Array.foldli oper init xs`

Folds the operation `oper` through the array `xs`, increasing through the indices, starting with the initial value `init`. Applies `oper` to an index, its associated array element, and the previous result.

### foldr: (α → β → β) → β → α Array.array → β ###
`Array.foldr oper init xs`

Folds the operation `oper` through the array `xs`, decreasing through the indices, starting with the initial value `init`.

### foldri: (int → α → β → β) → β → α Array.array → β ###
`Array.foldri oper init xs`

Folds the operation `oper` through the array `xs`, decreasing through the indices, starting with the initial value `init`. Applies `oper` to an index, its associated array element, and the previous result.

### fromList: α list → α Array.array ###
`Array.fromList xs`

Converts a list to an array.

### length: α Array.array → int ###
`Array.length xs`

Returns the length of an array.

### modify: (α → α) → α Array.array → unit ###
`Array.modify f xs`

Go through the array `xs` modifying each element by applying the function `f` to each element.

### modifyi: (int → α → α) → α Array.array → unit ###
`Array.modifyi f xs`

Go through the array `xs` modifying each element by applying the function `f` to each index and associated element.

### sub: α Array.array → int → α ###
`Array.sub xs idx`

Returns the `idx`th element of `xs`.

### tabulate: int → (int → α) → α Array.array ###
`Array.tabulate size gen`

Generate an array of size `size` where the elements are generated by the function `gen` applied to each index, `0` up to and including `size - 1`.

### update: α Array.array → int → α → unit ###
`Array.update xs idx value`

Update the `idx`th element of the array `xs` to be `value`.

## Bool ##

### compare: bool → bool → ordering ###
`Bool.compare b1 b2`

Compares its two arguments with false being less than true.

### toString: bool → string ###
`Bool.toString b`

Converts `True` into `"True"` and `False` into `"False"`.

## Char ##

### chr: int → char ###
`Char.chr c`

See also [`Char.ord`](#ord-char--int).

### isSpace: char → bool ###
`Char.isSpace c`

### ord: char → int ###
`Char.ord c`

See also [`Char.chr`](#chr-int--char).

### <: char → char → bool ###
`Char.< c1 c2`

### >: char → char → bool ###
`Char.> c1 c2`

### <=: char → char → bool ###
`Char.<= c1 c2`

### >=: char → char → bool ###
`Char.>= c1 c2`

## CommandLine ##

### arguments: unit → string list ###
`CommandLine.arguments ()`

Returns the list of command line arguments.

### cline: unit → string list ###
`CommandLine.cline ()`

Returns the entire command line split up into a list.

### name: unit → string ###
`CommandLine.name ()`

Returns the name of the executable.

## Double ##
<div id="double_abs" class="function">

### abs: Word64.word → Word64.word ###
`Double.abs x`

Absolute value

### fma: Word64.word → Word64.word → Word64.word → Word64.word ###
`Double.fma x y z`

Fused multiply-add

### fromString: string → Word64.word ###
`Double.fromString xs`

Convert a string to a double. Note this only parses `-` negation.

### sqrt: Word64.word → Word64.word ###
`Double.sqrt x`

Square root

### toString: Word64.word → string ###
`Double.toString x`

Convert a double to string. This only produces `-` negation.

### +: Word64.word → Word64.word → Word64.word ###
`Double.+ x y`

Plus

### -: Word64.word → Word64.word → Word64.word ###
`Double.- x y`

Minus

### *: Word64.word → Word64.word → Word64.word ###
`Double.* x y`

Times

### /: Word64.word → Word64.word → Word64.word ###
`Double./ x y`

Divides

### ~: Word64.word → Word64.word ###
`Double.~ x`

Negation

### =: Word64.word → Word64.word → bool ###
`Double.= x y`

Test for equality

### <: Word64.word → Word64.word → bool ###
`Double.< x y`

Strictly less than

### >: Word64.word → Word64.word → bool ###
`Double.> x y`

Strictly greater than

### <=: Word64.word → Word64.word → bool ###
`Double.<= x y`

Less than or equal to

### >=: Word64.word → Word64.word → bool ###
`Double.>= x y`

Greater than or equal to

## Hashtable ##

### clear: (α, β) Hashtable.hashtable → unit ###
`Hashtable.clear xt`

Clears the hashtable of all entries.

### delete: (α, β) Hashtable.hashtable → α → unit ###
`Hashtable.delete xt key`

Deletes from the hashtable `xt` the entry with key `key`.

### empty: int → (α → int) → (α → α → ordering) → (α, β) Hashtable.hashtable ###
`Hashtable.empty size keyGen keyOrd`

_Possible error_: `keyGen` should have the signature int → α.

### insert: (α, β) Hashtable.hashtable → α → β → unit ###
`Hashtable.insert xt key value`

Inserts the key-value pair `(key, value)` into the hashtable `xt`.

### lookup: (α, β) Hashtable.hashtable → α → β option ###
`Hashtable.lookup xt key`

Looks up the entry with key `key` in the `xt` hashtable.

### size: (α, β) Hashtable.hashtable → int ###
`Hashtable.size xt`

Returns the size of the hashtable.

### toAscList: (α, β) Hashtable.hashtable → (α × β) list ###
`Hashtable.toAscList xt`

Converts the given hashtable into a list where the keys are in ascending order.

## Int ##
<div id="int_compare" class="function">

### compare: int → int → ordering ###
`Int.compare m n`

Compares its two arguments.

### div: int → int → int ###
`Int.div m n`

See [`div`](#div-int--int--int).

### fromNatString: string → int option ###
`Int.fromNatString xs`

Presumably like [`fromString`](#fromstring-string--int-option), but limited to parsing naturals.

### fromString: string → int option ###
`Int.fromString xs`

If possible, parse an integer from the given string. Note that negatives can
be denoted with `-` or `~`, e.g. both `"-1"` and `"~1"` parse to negative one.

### gcd: int → int → int ###
`Int.gcd m n`

Computes the GCD of its two arguments.

### mod: int → int → int ###
`Int.mod m n`

See [`mod`](#mod-int--int--int).

### toString: int → string ###
`Int.toString n`

Converts the given integer to a string. Note negative numbers are prefixed with
`~` and not a minus sign.

### +: int → int → int ###
`Int.+ m n`

See [`+`](#-int--int--int).

### -: int → int → int ###
`Int.- m n`

See [`-`](#--int--int--int).

### *: int → int → int ###
`Int.* m n`

See [`*`](#-int--int--int-1).

### ~: int → int ###
`Int.~ n`

See [`~`](#-int--int).

### <: int → int → bool ###
`Int.< m n`

See [`<`](#-int--int--bool).

### >: int → int → bool ###
`Int.> m n`

See [`>`](#-int--int--bool-1).

### <=: int → int → bool ###
`Int.<= m n`

See [`<=`](#-int--int--bool-2).

### >=: int → int → bool ###
`Int.>= m n`

See [`>=`](#-int--int--bool-3).

## List ##

### all: (α → bool) → α list → bool ###
`List.all pred xs`

Applies the predicate, `pred`, to every element of the list, `xs`, and returns true exactly when they all return true. See also [`List.exists`](#exists-%CE%B1--bool--%CE%B1-list--bool).

### all_distinct: α list → bool ###
`List.all_distinct xs`

Returns true exactly when all the elements of the given list are distinct.

### app: (α → β) → α list → unit ###
`List.app f xs`

_Possible error_: Usually the function `f` returns a unit value.

### cmp: (α → β → ordering) → α list → β list → ordering ###
`List.cmp ord xs ys`

See [`List.collate`](#collate-%CE%B1--%CE%B2--ordering--%CE%B1-list--%CE%B2-list--ordering).

### collate: (α → β → ordering) → α list → β list → ordering ###
`List.collate ord xs ys`

Performs a lexicographic ordering of the two lists using the ordering `ord`.
Aliases are [`List.cmp`](#cmp-%CE%B1--%CE%B2--ordering--%CE%B1-list--%CE%B2-list--ordering) and [`List.compare`](#compare-%CE%B1--%CE%B2--ordering--%CE%B1-list--%CE%B2-list--ordering).

### compare: (α → β → ordering) → α list → β list → ordering ###
`List.compare ord xs ys`

See [`List.collate`](#collate-%CE%B1--%CE%B2--ordering--%CE%B1-list--%CE%B2-list--ordering).

### concat: α list list → α list ###
`List.concat xss`

Concatenates a list of lists into a flat list.

### drop: α list → int → α list ###
`List.drop xs count`

Returns the tail of `xs` with the first `count` elements dropped. See also [`List.take`](#take-%CE%B1-list--int--%CE%B1-list).

### dropUntil: (α → bool) → α list → α list ###
`List.dropUntil pred xs`

Returns the longest tail of the list `xs` where the first element of the tail makes `pred` return false. See also [`List.takeUntil`](#takeuntil-%CE%B1--bool--%CE%B1-list--%CE%B1-list).

### exists: (α → bool) → α list → bool ###
`List.exists pred xs`

Applies the predicate, `pred`, to each element of the list, `xs`, and returns true exactly when there is at least one true result. See also
[`List.all`](#all-%CE%B1--bool--%CE%B1-list--bool).

### filter: (α → bool) → α list → α list ###
`List.filter pred xs`

Returns a subsequence of `xs` whose elements all make `pred` return true.

### find: (α → bool) → α list → α option ###
`List.find pred xs`

Applies the predicate `pred` to each element of the list `xs`. If there is an element which `pred` maps to true, then `Some` of that element is returned. Otherwise, `None` is returned.

### foldi: (int → α → β → β) → β → α list → β ###
`List.foldi oper init xs`

Folds the operation `oper` through the list `xs`, increasing through the indices, starting with the initial value `init`. Applies `oper` to an index, its associated element, and the previous result.

_Error_: This function should be named `foldli`, and this change is made in later versions of CakeML.

### foldl: (α → β → α) → α → β list → α ###
`List.foldl oper init xs`

Folds the operation `oper` through the list `xs`, increasing through the indices, starting with the initial value `init`.

### foldr: (α → β → β) → β → α list → β ###
`List.foldr oper init xs`

Folds the operation `oper` through the list `xs`, decreasing through the indices, starting with the initial value `init`.

### foldri: (int → α → β → β) → β → α list → β ###
`List.foldri oper init xs`

Folds the operation `oper` through the list `xs`, decreasing through the indices, starting with the initial value `init`. Applies `oper` to an index, its associated element, and the previous result.

### front: α list → α list ###
`List.front xs`

Prints the given list with the last element omitted.

### genlist: (int → α) → int → α list ###
`List.genlist gen len`

Generates a list of length `len` using the function `gen` applied to the indices, `0` up to and including `len - 1`.

### getItem: α list → (α × α list) option ###
`List.getItem xs`

If `xs` is a non-empty list, then returns `Some` of the pair `(List.hd xs, List.tl xs)`. Otherwise, `None` is returned.

### hd: α list → α ###
`List.hd xs`

Returns the head of the given list. Raises an exception if the list is empty.

### isPrefix: α list → α list → bool ###
`List.isPrefix xs ys`

Returns true exactly when `xs` is a prefix of the list `ys`.

### last: α list → α ###
`List.last xs`

Returns the last element of the given list. Raises an exception if the list is empty.

### length: α list → int ###
`List.length xs`

Returns the length of the list.

### map: (α → β) → α list → β list ###
`List.map f xs`

Returns a list resulting from applying the function `f` to every element of the list `xs`.

### mapi: (int → α → β) → α list → β list ###
`List.mapi f xs`

Returns a list resulting from applying the function `f` to every index and associated element of `xs`.

### mapPartial: (α → β option) → α list → β list ###
`List.mapPartial f xs`

Returns a list resulting from applying the function `f` to every element of the list `xs`. Elements that `f` sends to `None` are dropped from the result.

### member: α → α list → bool ###
`List.member elt xs`

Returns true exactly when `elt` is an element of `xs`.

### nth: α list → int → α ###
`List.nth xs idx`

Returns the element of `xs` at index `idx`.

### null: α list → bool ###
`List.null xs`

Returns true exactly when the given list is empty.

### pad_left: α → int → α list → α list ###
`List.pad_left elt reps xs`

Pads the list `xs` on the left with `reps` copies of the `elt`.

### pad_right: α → int → α list → α list ###
`List.pad_right elt reps xs`

Pads the list `xs` on the right with `reps` copies of the `elt`.

### partition: (α → bool) → α list → α list × α list ###
`List.partition pred xs`

Partitions the list `xs` into two lists `(ys, zs)` where `ys` contains all the elements from `xs` that `pred` maps to true and `zs` contains all those mapped to false.

### rev: α list → α list ###
`List.rev xs`

Reverses the given list.

### snoc: α → α list → α list ###
`List.snoc elt xs`

Appends `elt` onto the end of `xs`.

### sort: (α → α → bool) → α list → α list ###
`List.sort ord xs`

Sorts the list `xs` according to the ordering `ord`.

_Possible error_: `ord` should return an ordering value.

### splitAtPki: (int → α → bool) → (α list → α list → β) → α list → β ###
`List.splitAtPki`

No idea

### sum: int list → int ###
`List.sum xs`

Sums the elements of the list.

### tabulate: int → (int → α) → α list ###
`List.tabulate len gen`

Generates a list of length `len` using the function `gen` applied to each index, `0` up to and including `len - 1`.

### take: α list → int → α list ###
`List.take xs count`

Returns the first `count` elements from the head of `xs`. See also [`List.drop`](#drop-%CE%B1-list--int--%CE%B1-list).

### takeUntil: (α → bool) → α list → α list ###
`List.takeUntil pred xs`

Returns the longest prefix of `xs`, all of whose elements `pred` maps to true. See also [`List.dropUntil`](#dropuntil-%CE%B1--bool--%CE%B1-list--%CE%B1-list).

### tl: α list → α list ###
`List.tl xs`

Returns the tail of the given list, i.e. the original list with the first element dropped. Raises an exception if the list is empty.

### unzip: (α × β) list → α list × β list ###
`List.unzip xys`

Unzips the list of pairs `xys` into a pair of lists `(xs, ys)` where `xs` is the list of all the first components from elements of `xys`, and `ys` is the list of second components.

### update: α → int → α list → α list ###
`List.update value idx xs`

Returns list `xs` where index `idx` holds value `value`. Presumably throws exception if `idx` is out of bounds.

### zip: α list × β list → (α × β) list ###
`List.zip (xs, ys)`

Zips two lists into a single list of pairs which is as long as the shortest of the two given lists.

### @: α list → α list → α list ###
`List.@ xs ys`

See [`@`](#-%CE%B1-list--%CE%B1-list--%CE%B1-list).

## Map ##

### delete: (α, β) map → α → (α, β) map ###
`Map.delete xm key`

Returns the map equal to `xm` with the entry corresponding to `key` removed.

### empty: (α → α → ordering) → (α, β) map ###
`Map.empty ord`

Generates an empty mapping based on the ordering `ord`.

### foldrWithKey: (α → β → γ → γ) → γ → (α, β) map → γ ###
`Map.foldrWithKey oper init xm`

Folds through the map `xm` with `oper`, increasing through the keys, starting with the initial value `init`.

### fromList: (α → α → ordering) → (α × β) list → (α, β) map ###
`Map.fromList ord xys`

Generates a mapping from an ordering `ord` and a list of pairs `xys`.

### insert: (α, β) map → α → β → (α, β) map ###
`Map.insert xm key value`

Inserts into `xm` the key-value pair `(key, value)`.

### isSubmap: (α, β) map → (α, β) map → bool ###
`Map.isSubmap xm ym`

Returns true exactly when the first argument is a submap of the second.

### isSubmapBy: (α → β → bool) → (γ, α) map → (γ, β) map → bool ###
`Map.isSubmapBy cmp xm ym`

Returns true exactly when for every key-value pair `(key, xv)` in `xm` there
exists `(key, yv)` in `ym` such that `cmp xv yv` is true and visa-versa.

### lookup: (α, β) map → α → β option ###
`Map.lookup xm key`

If `key` is a key in `xm`, returns `Some` of the corresponding value. Otherwise, returns `None`.

### map: (α → β) → (γ, α) map → (γ, β) map ###
`Map.map f xm ym`

Goes through the map `xm` applying `f` to the values of each key-value pair.

### null: (α, β) map → bool ###
`Map.null xm`

Returns true exactly when the given map is empty.

### toAscList: (α, β) map → (α × β) list ###
`Map.toAscList xm`

Converts a given map to a list of key-value pairs where the elements are sorted by the keys in ascending order.

### union: (α, β) map → (α, β) map → (α, β) map ###
`Map.union xm ym`

Forms the union of two maps.

## Marshalling ##

### n2w2: int → byte_array → int → unit ###
`Marshalling.n2w2 i b j`

Writes marshalled (serialized) `i` into byte array `b`, starting from index `j`. Expects integer to fit into two words (bytes). Used by the FFI.
Inverse of w22n.

### w22n: byte_array → int → int ###
`Marshalling.w22n b i`

Unmarshalls (deserializes) the integer in byte array `b` at index `i`. Inverse of `n2w2`.

## Option ##

### compare: (α → β → ordering) → α option → β option → ordering ###
`Option.compare ord xo yo`

### compose: (α → β) → (γ → α option) → γ → β option ###
`Option.compose f g x`

When `g x` yields `Some y`, returns `f y`. Otherwise, returns `None`.

### composePartial: (α → β option) → (γ → α option) → γ → β option ###
`Option.composePartial f g x`

When `g x` yields `Some y`, returns `f y`. Otherwise, returns `None`.

### getOpt: α option → α → α ###
`Option.getOpt xo default`

Returns `x` when `xo = Some x`, and `default` otherwise.

### isNone: α option → bool ###
`Option.isNone xo`

Returns true exactly when the given option is `None`.

### isSome: α option → bool ###
`Option.isSome xo`

Returns true exactly when the given option is a `Some` value.

### join: α option option → α option ###
`Option.join xoo`

Returns `Some x` when `xoo = Some (Some x)`, and `None` otherwise.

### map: (α → β) → α option → β option ###
`Option.map f xo`

Returns `Some (f x)` when `xo = Some x`, and `None` otherwise.

### map2: (α → β → γ) → α option → β option → γ option ###
`Option.map2 f xo yo`

Returns `Some (f x y)` when `xo = Some x` and `yo = Some y`, and `None` otherwise.

### mapPartial: (α → β option) → α option → β option ###
`Option.mapPartial f xo`

Returns `f x` when `xo = Some x`, and `None` otherwise.

### valOf: α option → α ###
`Option.valOf xo`

Returns a value only when the given option is a `Some` value. Otherwise, raises an exception.

## Pair ##
<div id="pair_compare" class="function">

### compare: (α → β → ordering) → (γ → δ → ordering) → α × γ → β × δ → ordering ###
`Pair.compare ord1 ord2 (x1,y1) (x2, y2)`

Performs a lexicographic ordering on the two pairs with the two orderings.

### map: (α → β) → (γ → δ) → α × γ → β × δ ###
`Pair.map f g (x, y) = (f x, g y)`

### toString: (α → string) → (β → string) → α × β → string ###
Converts a pair into a string given how to convert each component into a string.

## PrettyPrinter ##

### fromArray: (string app_list → string app_list) → string app_list list → string app_list ###
`PrettyPrinter.fromArray`

### fromBool: bool → string app_list ###
`PrettyPrinter.fromBool`

### fromChar: char → string app_list ###
`PrettyPrinter.fromChar`

### fromInt: int → string app_list ###
`PrettyPrinter.fromInt`

### fromList: (α → string app_list) → α list → string app_list ###
`PrettyPrinter.fromList`

### fromNum: int → string app_list ###
`PrettyPrinter.fromNum`

### fromOption: (α → string app_list) → α option → string app_list ###
`PrettyPrinter.fromOption`

### fromPair: (α → string app_list) → (β → string app_list) → α × β → string app_list ###
`PrettyPrinter.fromPair`

### fromRat: int × int → string app_list ###
`PrettyPrinter.fromRat`

### fromString: string → string app_list ###
`PrettyPrinter.fromString`

### fromVector: (string app_list → string app_list) → string app_list list → string app_list ###
`PrettyPrinter.fromVector`

### fromWord8: Word8.word → string app_list ###
`PrettyPrinter.fromWord8`

### fromWord64: Word64.word → string app_list ###
`PrettyPrinter.fromWord64`

## Rat ##

### compare: rat → rat → ordering ###
`Rat.compare r s`

Compares two rationals.

### denominator: rat → int ###
`Rat.denominator r`

Returns the denominator.

### fromInt: int → rat ###
`Rat.fromInt n`

Converts an integer to a rational.

### inv: rat → rat ###
`Rat.inv r`

Computes the reciprocal of the given rational.

### max: rat → rat → rat ###
`Rat.max r s`

Computes the maximum of two rationals.

### min: rat → rat → rat ###
`Rat.min r s`

Computes the minimum of two rationals.

### numerator: rat → int ###
`Rat.numerator r`

Returns the numerator.

### toString: rat → string ###
`Rat.toString r`

Converts the given rational to a string.

### +: rat → rat → rat ###
`Rat.+ r s`

Adds two rationals.

### -: rat → rat → rat ###
`Rat.- r s`

Subtracts two rationals.

### ~: rat → rat ###
`Rat.~ r`

Negates a rational.

### *: rat → rat → rat ###
`Rat.* r s`

Multiplies two rationals.

### /: rat → rat → rat ###
`Rat./ r s`

Divides two rationals.

### <: rat → rat → bool ###
`Rat.< r s`

Returns true exactly when the first rational is strictly less than the second.

### >: rat → rat → bool ###
`Rat.> r s`

Returns true exactly when the first rational is strictly greater than the second.

### <=: rat → rat → bool ###
`Rat.<= r s`

Returns true exactly when the first rational is less than or equal to the second.

### >=: rat → rat → bool ###
`Rat.>= r s`

Returns true exactly when the first rational is greater than or equal to the second.

## Runtime ##

### abort: unit → unit ###
`Runtime.abort ()`

### assert: bool → string → unit ###
`Runtime.assert b xs`

### debugMsg: string → unit ###
`Runtime.debugMsg xs`

### exit: int → unit ###
`Runtime.exit n`

### fail: unit → unit ###
`Runtime.fail ()`

### fullGC: unit → unit ###
`Runtime.fullGC ()`

## String ##
<div id="string_collate" class="function">

### collate: (char → char → ordering) → string → string → ordering ###
`String.collate ord xs ys`

Computes the lexicographic ordering of two strings with the ordering `ord`.

### compare: string → string → ordering ###
`String.compare xs ys`

Computes the lexicographic ordering of two strings.

### concat: string list → string ###
`String.concat xss`

Concatenates a list of strings.

### concatWith: string → string list → string ###
`String.concatWith sep xs`

Concatenates a list of strings interleaved with `sep`.

### explode: string → char list ###
`String.explode xs`

Converts a string into a list of characters.

### extract: string → int → int option → string ###
`String.extract xs start endo`

Extracts a substring from `xs` that starts at `start`. The end of the substring is the end of the string if `endo` is `None`, otherwise ends at the value contained within.

### fields: (char → bool) → string → string list ###
`String.fields pred xs`

Splits up string `xs` into pieces whenever `pred` is true at a character. These characters at which `pred` is true are _not_ present in the pieces. Alias [`String.tokens`](#tokens-char--bool--string--string-list).

### implode: char list → string ###
`String.implode cs`

Converts a list of characters into a string.

### isPrefix: string → string → bool ###
`String.isPrefix xs ys`

Determines whether the first string is a prefix of the second.

### isSubstring: string → string → bool ###
`String.isSubstring xs ys`

Determines whether the first string is a substring of the second.

### isSuffix: string → string → bool ###
`String.isSuffix xs ys`

Determines whether the first string is a suffix of the second.

### size: string → int ###
`String.size xs`

Returns the size of the string.

### split: (char → bool) → string → string × string ###
`String.split pred xs`

The longest prefix of `xs` that satisfies `pred` is the first string returned the rest of `xs` is the second.

### str: char → string ###
`String.str c`

Converts a character into a size 1 string.

### strcat: string → string → string ###
`String.strcat xs ys`

See [`^`](#-string--string--string).

### sub: string → int → char ###
`String.sub xs idx`

Returns the `idx`th character of `xs`.

### substring: string → int → int → string ###
`String.substring xs start end`

Returns the substring of `xs` that starts at index `start` and ends at `end`.

### tokens: (char → bool) → string → string list ###
`String.tokens pred xs`

See [List.fields](#fields-char--bool--string--string-list).

### translate: (char → char) → string → string ###
`String.translate tr xs`

Performs a character by character translation of the given string.

### ^: string → string → string ###
`String.^ xs ys`

See [`^`](#-string--string--string).

### <: string → string → bool ###
`String.< xs ys`

Returns true exactly when the first string comes before the second lexicographically.

### >: string → string → bool ###
`String.> xs ys`

Returns true exactly when the first string after before the second lexicographically.

### <=: string → string → bool ###
`String.<= xs ys`

Returns true exactly when the first string comes before or is equal to the second lexicographically.

### >=: string → string → bool ###
`String.>= xs ys`

Returns true exactly when the first string comes after or is equal to the second lexicographically.

## TextIO ##

### b_closeIn: TextIO.b_instream → unit ###
`TextIO.b_closeIn ins`

### b_input: TextIO.b_instream → byte_array → int → int → int ###
`TextIO.b_input ins bs m n`

### b_input1: TextIO.b_instream → char option ###
`TextIO.b_input1 ins`

### b_inputAllTokens: TextIO.b_instream → (char → bool) → (string → α) → α list list ###
`TextIO.b_inputAllTokens ins pred tokenize`

### b_inputAllTokensFrom: string → (char → bool) → (string → α) → α list list option ###
`TextIO.b_inputAllTokensFrom xs pred tokenize`

### b_inputLine: TextIO.b_instream → string option ###
`TextIO.b_inputLine ins`

### b_inputLineTokens: TextIO.b_instream → (char → bool) → (string → α) → α list option ###
`TextIO.b_inputLineTokens ins pred tokenize`

### b_inputLines: TextIO.b_instream → string list ###
`TextIO.b_inputLines ins`

### b_inputLinesFrom: string → string list option ###
`TextIO.b_inputLinesFrom xs`

### b_inputUntil: TextIO.b_instream → char → string ###
`TextIO.b_inputUntil ins c`

### b_openIn: string → TextIO.b_instream ###
`TextIO.b_openIn xs`

### b_openInSetBufferSize: string → int → TextIO.b_instream ###
`TextIO.b_openInSetBufferSize xs buffSize`

### closeIn: TextIO.instream → unit ###
`TextIO.closeIn ins`

### closeOut: TextIO.outstream → unit ###
`TextIO.closeOut outs`

### copy: TextIO.instream → TextIO.outstream → unit ###
`TextIO.copy ins outs`

### input1: TextIO.instream → char option ###
`TextIO.input1 ins`

### inputAll: TextIO.instream → string ###
`TextIO.inputAll ins`

### inputLine: TextIO.instream → string option ###
`TextIO.inputLine ins`

### inputLines: TextIO.instream → string list ###
`TextIO.inputLines ins`

### inputLinesFrom: string → string list option ###
`TextIO.inputLinesFrom xs`

### openIn: string → TextIO.instream ###
`TextIO.openIn xs`

### openOut: string → TextIO.outstream ###
`TextIO.openOut xs`

### output: TextIO.outstream → string → unit ###
`TextIO.output outs xs`

### output1: TextIO.outstream → char → unit ###
`TextIO.output outs c`

### print: string → unit ###
`TextIO.print xs`

### print_err: string → unit ###
`TextIO.print_err xs`

### print_list: string list → unit ###
`TextIO.print_list xss`

### stdErr: TextIO.outstream ###
`TextIO.stdErr`

### stdIn: TextIO.instream ###
`TextIO.stdIn`

### stdOut: TextIO.outstream ###
`TextIO.stdOut`

## Vector ##

### all: (α → bool) → α Vector.vector → bool ###
`Vector.all pred xs`

Applies the predicate, `pred`, to every element of the vector, `xs`, and returns true exactly when they all return true. See also [`Vector.exists`](#exists-%CE%B1--bool--%CE%B1-vectorvector--bool).

### collate: (α → β → ordering) → α Vector.vector → β Vector.vector → ordering ###
`Vector.collate ord xs ys`

Computes the lexicographic ordering of two vectors with the ordering `ord`.

### concat: α Vector.vector list → α Vector.vector ###
`Vector.concat xss`

Concatenates a list of vectors into a single vector.

### exists: (α → bool) → α Vector.vector → bool ###
`Vector.exists pred xs`

Applies the predicate, `pred`, to each element of the vector, xs, and returns true exactly when there is at least one true result. See also [`Vector.all`](#all-%CE%B1--bool--%CE%B1-vectorvector--bool).

### find: (α → bool) → α Vector.vector → α option ###
`Vector.find pred xs`

Applies the predicate `pred` to each element of the vector `xs`. If there is an element which `pred` maps to true, then `Some` of that element is returned. Otherwise, `None` is returned.

### findi: (int → α →` bool`) → α Vector.vector → (int × α) option ###
`Vector.findi predi xs`

Searches through the vector `xs` for an index and associated element that results in true when the predicate `predi` is applied.

### foldl: (α → β → α) → α → β Vector.vector → α ###
`Vector.foldl oper init xs`

Folds the operation `oper` through the vector `xs`, increasing through the indices, starting with the initial value `init`.

### foldli: (int → α → β → β) → β → α Vector.vector → β ###
`Vector.foldi oper init xs`

Folds the operation `oper` through the vector `xs`, increasing through the indices, starting with the initial value `init`. Applies `oper` to an index, its associated element, and the previous result.

_Possible error_: Signature of `oper` is the same for folding right.

### foldr: (α → β → β) → β → α Vector.vector → β ###
`Vector.foldl oper init xs`

Folds the operation `oper` through the vector `xs`, decreasing through the indices, starting with the initial value `init`.

### foldri: (int → α → β → β) → β → α Vector.vector → β ###
`Vector.foldi oper init xs`

Folds the operation `oper` through the vector `xs`, decreasing through the indices, starting with the initial value `init`. Applies `oper` to an index, its associated element, and the previous result.

### fromList: α list → α Vector.vector ###
`Vector.fromList xs`

Converts a list to a vector.

### length: α Vector.vector → int ###
`Vector.length xs`

Returns the length of an vector.

### map: α Vector.vector → (α → β) → β Vector.vector ###
`Vector.map xs f`

Returns a vector resulting from applying the function `f` to every element of the vector `xs`.

_Possible error_: Inconsistent signature with other `map`s.

### mapi: α Vector.vector → (int → α → β) → β Vector.vector ###
`Vector.mapi xs f`

Returns a vector resulting from applying the function `f` to every index and associated element of `xs`.

_Possible error_: Inconsistent signature with other `mapi`s.

### sub: α Vector.vector → int → α ###
`Vector.sub xs idx`

Returns the `idx`th element of `xs`.

### tabulate: int → (int → α) → α Vector.vector ###
`Vector.tabulate len gen`

Generates a vector of length `len` using the function `gen` applied to each index, `0` up to and including `len - 1`.

### toList: α Vector.vector → α list ###
`Vector.toList xs`

Converts a vector to a list.

### update: α Vector.vector → int → α → α Vector.vector ###
`Vector.update xs idx elt`

Returns a new vector which is identical to `xs` with the exception of the `idx`th element being replaced by `elt`.

### Word8 ###
<div id="word8_andb" class="function">

### andb: Word8.word → Word8.word → Word8.word ###
`Word8.andb w1 w2`

Logical and of two bytes

### fromInt: int → Word8.word ###
`Word8.fromInt n`

### notb: Word8.word → Word8.word ###
`Word8.notb w`

Logical not of a byte

### orb: Word8.word → Word8.word → Word8.word ###
`Word8.orb w1 w2`

Logical or of two bytes

### toInt: Word8.word → int ###
`Word8.toInt w`

Converts a byte into an integer.

### xorb: Word8.word → Word8.word → Word8.word ###
`Word8.xorb w1 w2`

Logical xor of two bytes

### +: Word8.word → Word8.word → Word8.word ###
`Word8.+ w1 w2`

Sum of two bytes

### -: Word8.word → Word8.word → Word8.word ###
`Word8.- w1 w2`

Difference of two bytes

### <<: Word8.word → int → Word8.word ###
`Word8.<< w n`

Logical shift left

### >>: Word8.word → int → Word8.word ###
`Word8.>> w n`

Logical shift right

### ~>>: Word8.word → int → Word8.word ###
`Word8.~>> w n`

Arithmetic shift right

## Word8Array ##

### array: int → Word8.word → byte_array ###
`Word8Array.array n w`

Creates a byte array of size `n` all of whose elements are `w`.

### copy: byte_array → int → int → byte_array → int → unit ###
`Word8Array.copy bs1 m n bs2 p`

Copies the `n` elements of byte array `bs1` into byte array `bs2`, starting from index `m` in `bs1` and index `p` in `bs2`.

### copyVec: string → int → int → byte_array → int → unit ###
`Word8Array.copyVec xs m n bs p`

Copies the `n` elements of string `xs` into byte array `bs`, starting from index `m` in `xs` and index `p` in `bs`.

### findi: (Word8.word → bool) → byte_array → (int × Word8.word) option ###
`Word8Array.findi pred bs`

### length: byte_array → int ###
`Word8Array.length bs`

Returns the length of a byte array.

### sub: byte_array → int → Word8.word ###
`Word8Array.sub bs idx`

Returns the `idx`th byte in the byte array `bs`.

### substring: byte_array → int → int → string ###
`Word8Array.substring bs m n`

### update: byte_array → int → Word8.word → unit ###
`Word8Array.update bs idx value`

Updates the `idx`th byte to be `value` in the byte array `bs`.

## Word64 ##

### andb: Word64.word → Word64.word → Word64.word ###
`Word64.andb w1 w2`

Logical and of two words.

### concatAll: Word8.word → Word8.word → Word8.word → Word8.word → Word8.word → Word8.word → Word8.word → Word8.word → Word64.word ###
`Word64.concatAll w0 w1 w2 w3 w4 w5 w6 w7`

Concatenation of eight bytes into one 64-bit word.

### fromInt: int → Word64.word ###
`Word64.fromInt n`

### notb: Word64.word → Word64.word ###
`Word64.notb w`

Logical not of a word

### orb: Word64.word → Word64.word → Word64.word ###
`Word64.orb w1 w2`

Logical or of two words

### toInt: Word64.word → int ###
`Word64.toInt w`

Converts an 64-bit word to an integer.

### xorb: Word64.word → Word64.word → Word64.word ###
`Word64.xorb w1 w2`

Logical xor of two words

### +: Word64.word → Word64.word → Word64.word ###
`Word64.+ w1 w2`

Sum of two words

### -: Word64.word → Word64.word → Word64.word ###
`Word64.- w1 w2`

Difference of two words

### <<: Word64.word → int → Word64.word ###
`Word64.<< w n`

Logical shift left

### >>: Word64.word → int → Word64.word ###
`Word64.>> w n`

Logical shift right

### ~>>: Word64.word → int → Word64.word ###
`Word64.~>> w n`

Arithmetic shift right