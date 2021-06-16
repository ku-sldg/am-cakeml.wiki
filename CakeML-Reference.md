# Documentation for [CakeML](https://cakeml.org/) v1322 #
<div id="toc">

# Table of Contents #
1. [Top Level](#top_level)
   1. [Functions](#toplevel_funcs)
   1. [Datatypes](#toplevel_types)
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
</div>
<div id="top_level">

# Top Level #
<div id="toplevel_funcs">

## Functions ##
<div id="abs_diff" class="function">

### abs_diff: int → int → int ###
`abs_diff m n`

The absolute difference between two integers.
</div>
<div id="const" class="function">

### const: α → β → α ###
`fun const x _ = x`

The constant function that ignores its second argument.
</div>
<div id="curry" class="function">

### curry: (α × β → γ) → α → β → γ ###
`fun curry f x y = f (x, y)`

This function transforms a function of a pair to its curried form. See also
[`uncurry`](#uncurry).
</div>
<div id="div" class="function">

### div: int → int → int ###
`m div n`

Raises [`Overflow`](#overflow) if the result cannot be represented or `n` is
zero. See also [`mod`](#mod). Alias [`Int.div`](#int_div).
</div>
<div id="even" class="function">

### even: int → bool ###
`even n`

A function which returns true exactly when its argument is even. See also
[`odd`](#odd).
</div>
<div id="exp" class="function">

### exp: int → int → int ###
`exp m n`

Integer exponentiation
</div>
<div id="flip" class="function">

### flip: (α → β → γ) → β → α → γ ###
`fun flip f x y = f y x`

This function takes a function of two arguments and returns a similar function
of arguments in reverse order.
</div>
<div id="fst" class="function">

### fst: α × β → α ###
`fun fst (x, _) = x`

Projects a pair onto its first component. See also [`snd`](#snd).
</div>
<div id="funpow" class="function">

### funpow: (α → α) → int → α → α ###
`funpow f n`

Function powers
</div>
<div id="id" class="function">

### id: α → α ###
`fun id x = x`

This is the identity function.
</div>
<div id="least" class="function">

### least: (int → bool) → int ###
`least pred`

Returns the least non-negative integer which satisfies the predicate `pred`.
</div>
<div id="max" class="function">

### max: int → int → int ###
`max m n`

Returns the largest of its two arguments. See also [`min`](#min).
</div>
<div id="min" class="function">

### min: int → int → int ###
`min m n`

Returns the smallest of its two arguments. See also [`max`](#max).
</div>
<div id="mod" class="function">

### mod: int → int → int ###
` m mod n`

Raises [`Overflow`](#overflow) if the result cannot be represented or `n` is
zero. See also [`div`](#div). Alias [`Int.mod`](#int_mod).
</div>
<div id="not" class="function">

### not: bool → bool ###
`not b`

Returns the logical negation of its argument.
</div>
<div id="o" class="function">

### o: (α → β) → (γ → α) → γ → β ###
`fun o f g x = f (g x)`

This is the composition of two functions.
</div>
<div id="owhile" class="function">

### owhile: (α → bool) → (α → α) → α → α option ###
`owhile cond body init`

See also [`while`](#while).
</div>
<div id="odd" class="function">

### odd: int → bool ###
`odd n`

Tests whether the input is odd. See also [`even`](#even).
</div>
<div id="pre" class="function">

### pre: int → int ###
`pre n`

Predecessor of given non-negative integer. Note that `pre` applied to any
non-positive integer returns zero.
</div>
<div id="print" class="function">

### print: string → unit ###
`print xs`

Prints the given string to standard output.
</div>
<div id="print_app_list" class="function">

### print_app_list: string app_list → unit ###
`print_app_list x`
</div>
<div id="print_int" class="function">

### print_int: int → unit ###
`print_int n`

Prints the given integer to standard output.
</div>
<div id="repeat" class="function">

### repeat: (α → α) → α → β ###
`repeat f`
</div>
<div id="snd" class="function">

### snd: α × β → β ###
`fun snd (_, y) = y`

Projects a pair to its second component. See also [`fst`](#fst).
</div>
<div id="uncurry" class="function">

### uncurry: (α → β → γ) → α × β → γ ###
`fun uncurry f (x, y) = f x y`

Uncurries a function. See also [`curry`](#curry).
</div>
<div id="update" class="function">

### update: α → β → (α → β) → α → β ###
`update x y f z`

No idea what this does
</div>
<div id="while" class="function">

### while: (α → bool) → (α → α) → α → α ###
`while cond body init`

See also [`owhile`](#owhile).
</div>
<div id="plus" class="function">

### +: int → int → int ###
`m + n`

Returns the sum of its two arguments. Raises an [`Overflow`](#overflow)
exception when the result is not representable. Alias [`Int.+`](#int_plus).
</div>
<div id="minus" class="function">

### -: int → int → int ###
`m - n`

Returns the difference of its two arguments. Raises an [`Overflow`](#overflow)
exception when the result is not representable. Alias [`Int.-`](#int_minus).
</div>
<div id="times" class="function">

### *: int → int → int ###
`m * n`

Returns the product of its two arguments. Raises an [`Overflow`](#overflow)
exception when the result is not representable. Alias [`Int.*`](#int_times).
</div>
<div id="neg" class="function">

### ~: int → int ###
`~n`

Returns the negation of its argument. Raises an [`Overflow`](#overflow)
exception when the result is not representable, e.g. `~2^(n-1)` as an `n`-bit
integer. Alias [`Int.~`](#int_neg).
</div>
<div id="eq" class="function">

### =: α → α → bool ###
`x = y`

Equality
</div>
<div id="neq" class="function">

### <>: α → α → bool ###
`x <> y`

Not equal to
</div>
<div id="lt" class="function">

### <: int → int → bool ###
`m < n`

Returns true exactly when the first argument is strictly less than the second.
Alias [`Int.<`](#int_lt).
</div>
<div id="gt" class="function">

### >: int → int → bool ###
`m > n`

Returns true exactly when the first argument is strictly greater than the
second. Alias [`Int.>`](#int_gt).
</div>
<div id="leq" class="function">

### <=: int → int → bool ###
`m <= n`

Returns true exactly when the first argument is less than or equal to the
second. Alias [`Int.<=`](#int_leq).
</div>
<div id="gt" class="function">

### >=: int → int → bool ###
`m >= n`

Returns true exactly when the first argument is greater than or equal to the
second. Alias [`Int.+`](#int_geq).
</div>
<div id="concat_list" class="function">

### @: α list → α list → α list ###
`xs @ ys`

Concatenates of two lists. Alias [`List.@`](#list_concat_op).
</div>
<div id="concat_string" class="function">

### ^: string → string → string ###
`xs ^ ys`

Concatenate two strings. Aliases are [`String.strcat`](#string_strcat) and
[`String.^`](#string_concat_op).
</div>
<div id="assign" class="function">

### :=: α ref → α → unit ###
`xr := value`
Assigns `value` to the reference `xr`.
</div>
<div id="read" class="function">

### !: α ref → α ###
`! xr`

Reads the value stored in `xr`.
</div>
</div>
<div id="toplevel_types">

## Datatypes ##
<div id="type_bool" class="datatype">

### Boolean ###
`datatype bool = False | True`
</div>
<div id="type_list" class="datatype">

### Polymorphic List ###
`datatype` α `list = [] | ::` α `(`α `list)`
</div>
<div id="type_option" class="datatype">

### Option Type ###
`datatype` α `option = None | Some` α
</div>
<div id="type_ordering" class="datatype">

### Ordering ###
`datatype ordering = Less | Greater | Equal`
</div>
<div id="type_unit" class="datatype">

### Unit ###
`datatype unit = ()`
</div>
</div>
</div>
<div id="stdModules">

# Standard Modules #
<div id="alist" class="module">

## Alist ##
<div id="alist_delete" class="function">

### delete: (α × β) list → α → (α × β) list ###
`Alist.delete xys x`

Return a list of pairs which is like `xys` but with at most one pair whose first
component is `x` removed.
</div>
<div id="alist_every" class="function">

### every: (α × β → bool) → (α × β) list → bool ###
`Alist.every pred xys`

Applies the predicate, `pred`, to every element of the list of pairs, `xys`, and
returns true exactly when they all are true.
</div>
<div id="alist_lookup" class="function">

### lookup: (α × β) list → α → β option ###
`Alist.lookup xys x`

Searches through list `xys` for the first pair whose first component is `x`. If
one is found, return `Some` of that value. Otherwise, return `None`.
</div>
<div id="alist_map" class="function">

### map: (α → β) → (γ × α) list → (γ × β) list ###
`Alist.map f xys`

Goes through the list `xys` and for each element pair `(x, y)` and replaces it
with `(x, f y)`.
</div>
<div id="alist_update" class="function">

### update: (α × β) list → α × β → (α × β) list ###
`Alist.update xys (x, y)`

Return a list which is like `xys` but with the first pair whose first component
is `x` replaced by `(x, y)`.
</div>
</div>
<div id="array" class="module">

## Array ##
<div id="array_all" class="function">

### all: (α → bool) → α Array.array → bool ###
`Array.all pred xs`

Applies the predicate, `pred`, to every element of the array, `xs`, and returns
true exactly when they all are true. See also [`Array.exists`](#array_exists).
</div>
<div id="array_app" class="function">

### app: (α → β) → α Array.array → unit ###
`Array.app f xs`

_Possible error_: Usually `f` returns the unit value.
</div>
<div id="array_appi" class="function">

### appi: (int → int → α) → int Array.array → unit ###
`Array.appi fi xs`

_Possible error_: Usually `f` returns the unit value.
</div>
<div id="array_array" class="function">

### array: int → α → α Array.array ###
`Array.array size value`

Generate an array of size `size` each element being equal to `value`.
</div>
<div id="array_arrayEmpty" class="function">

### arrayEmpty: unit → α Array.array ###
`Array.arrayEmpty ()`

Creates an empty array.
</div>
<div id="array_collate" class="function">

### collate: (α → β → ordering) → α Array.array → β Array.array → ordering ###
`Array.collate ord xs ys`

Performs a lexicographic ordering of the two arrays using the ordering `ord`.
</div>
<div id="array_copy" class="function">

### copy: α Array.array → α Array.array → int → unit ###
`Array.copy xs ys offset`

No idea.
</div>
<div id="array_copyVec" class="function">

### copyVec: α Vector.vector → α Array.array → int → unit ###
`Array.copyVec xs ys offset`

No idea.
</div>
<div id="array_exists" class="function">

### exists: (α → bool) → α Array.array → bool ###
`Array.exists pred xs`

Applies the predicate, `pred`, to each element of the array, `xs`, and returns
true exactly when there is at least one true result. See also
[`Array.all`](#array_all).
</div>
<div id="array_find" class="function">

### find: (α → bool) → α Array.array → α option ###
`Array.find pred xs`

Searches through the array `xs` for an element that results in true when the
predicate `pred` is applied.
</div>
<div id="array_findi" class="function">

### findi: (int → α → bool) → α Array.array → (int × α) option ###
`Array.findi predi xs`

Searches through the array `xs` for an index and associated element that
results in true when the predicate `predi` is applied.
</div>
<div id="array_foldl" class="function">

### foldl: (α → β → β) → β → α Array.array → β ###
`Array.foldl oper init xs`

Folds the operation `oper` through the array `xs`, increasing through the
indices, starting with the initial value `init`.

_Possible error_: Type signature should be (α → β → α) → α → β Array.array →
β.
</div>
<div id="array_foldli" class="function">

### foldli: (int → α → β → β) → β → α Array.array → β ###
`Array.foldli oper init xs`

Folds the operation `oper` through the array `xs`, increasing through the
indices, starting with the initial value `init`. Applies `oper` to an index, its
associated array element, and the previous result.
</div>
<div id="array_foldr" class="function">

### foldr: (α → β → β) → β → α Array.array → β ###
`Array.foldr oper init xs`

Folds the operation `oper` through the array `xs`, decreasing through the
indices, starting with the initial value `init`.
</div>
<div id="array_foldri" class="function">

### foldri: (int → α → β → β) → β → α Array.array → β ###
`Array.foldri oper init xs`

Folds the operation `oper` through the array `xs`, decreasing through the
indices, starting with the initial value `init`. Applies `oper` to an index, its
associated array element, and the previous result.
</div>
<div id="array_fromList" class="function">

### fromList: α list → α Array.array ###
`Array.fromList xs`

Converts a list to an array.
</div>
<div id="array_length" class="function">

### length: α Array.array → int ###
`Array.length xs`

Returns the length of an array.
</div>
<div id="array_modify" class="function">

### modify: (α → α) → α Array.array → unit ###
`Array.modify f xs`

Go through the array `xs` modifying each element by applying the function `f` to
each element.
</div>
<div id="array_modifyi" class="function">

### modifyi: (int → α → α) → α Array.array → unit ###
`Array.modifyi f xs`

Go through the array `xs` modifying each element by applying the function `f` to
each index and associated element.
</div>
<div id="array_sub" class="function">

### sub: α Array.array → int → α ###
`Array.sub xs idx`

Returns the `idx`th element of `xs`.
</div>
<div id="array_tabulate" class="function">

### tabulate: int → (int → α) → α Array.array ###
`Array.tabulate size gen`

Generate an array of size `size` where the elements are generated by the
function `gen` applied to each index, `0` up to and including `size - 1`.
</div>
<div id="array_update" class="function">

### update: α Array.array → int → α → unit ###
`Array.update xs idx value`

Update the `idx`th element of the array `xs` to be `value`.
</div>
</div>
<div id="bool" class="module">

## Bool ##
<div id="bool_compare" class="function">

### compare: bool → bool → ordering ###
`Bool.compare b1 b2`

Compares its two arguments with false being less than true.
</div>
<div id="bool_toString" class="function">

### toString: bool → string ###
`Bool.toString b`

Converts `True` into `"True"` and `False` into `"False"`.
</div>
</div>
<div id="char" class="module">

## Char ##
<div id="char_chr" class="function">

### chr: int → char ###
`Char.chr c`

See also [`Char.ord`](#char_ord).
</div>
<div id="char_isSpace" class="function">

### isSpace: char → bool ###
`Char.isSpace c`
</div>
<div id="char_ord" class="function">

### ord: char → int ###
`Char.ord c`

See also [`Char.chr`](#char_chr).
</div>
<div id="char_lt" class="function">

### <: char → char → bool ###
`Char.< c1 c2`
</div>
<div id="char_gt" class="function">

### >: char → char → bool ###
`Char.> c1 c2`
</div>
<div id="char_leq" class="function">

### <=: char → char → bool ###
`Char.<= c1 c2`
</div>
<div id="char_geq" class="function">

### >=: char → char → bool ###
`Char.>= c1 c2`
</div>
</div>
<div id="cmdline" class="module">

## CommandLine ##
<div id="cmdline_arguments" class="function">

### arguments: unit → string list ###
`CommandLine.arguments ()`

Returns the list of command line arguments.
</div>
<div id="cmdline_cline" class="function">

### cline: unit → string list ###
`CommandLine.cline ()`

Returns the entire command line split up into a list.
</div>
<div id="cmdline_name" class="function">

### name: unit → string ###
`CommandLine.name ()`
</div>
</div>
<div id="double" class="module">

## Double ##
<div id="double_abs" class="function">

### abs: Word64.word → Word64.word ###
`Double.abs x`

Absolute value
</div>
<div id="double_fma" class="function">

### fma: Word64.word → Word64.word → Word64.word → Word64.word ###
`Double.fma x y z`

Fused multiply-add
</div>
<div id="double_fromString" class="function">

### fromString: string → Word64.word ###
`Double.fromString xs`

Convert a string to a double.
</div>
<div id="double_sqrt" class="function">

### sqrt: Word64.word → Word64.word ###
`Double.sqrt x`

Square root
</div>
<div id="double_toString" class="function">

### toString: Word64.word → string ###
`Double.toString x`

Convert a double to string.
</div>
<div id="double_plus" class="function">

### +: Word64.word → Word64.word → Word64.word ###
`Double.+ x y`

Plus
</div>
<div id="double_minus" class="function">

### -: Word64.word → Word64.word → Word64.word ###
`Double.- x y`

Minus
</div>
<div id="double_times" class="function">

### *: Word64.word → Word64.word → Word64.word ###
`Double.* x y`

Times
</div>
<div id="double_divides" class="function">

### /: Word64.word → Word64.word → Word64.word ###
`Double./ x y`

Divides
</div>
<div id="double_neg" class="function">

### ~: Word64.word → Word64.word ###
`Double.~ x`

Negation
</div>
<div id="double_eq" class="function">

### =: Word64.word → Word64.word → bool ###
`Double.= x y`
Test for equality
</div>
<div id="double_lt" class="function">

### <: Word64.word → Word64.word → bool ###
`Double.< x y`

Strictly less than
</div>
<div id="double_gt" class="function">

### >: Word64.word → Word64.word → bool ###
`Double.> x y`

Strictly greater than
</div>
<div id="double_leq" class="function">

### <=: Word64.word → Word64.word → bool ###
`Double.<= x y`

Less than or equal to
</div>
<div id="double_geq" class="function">

### >=: Word64.word → Word64.word → bool ###
`Double.>= x y`

Greater than or equal to
</div>
</div>
<div id="hashtable" class="module">

## Hashtable ##
<div id="hashtable_clear" class="function">

### clear: (α, β) Hashtable.hashtable → unit ###
`Hashtable.clear xt`

Clears the hashtable of all entries.
</div>
<div id="hashtable_delete" class="function">

### delete: (α, β) Hashtable.hashtable → α → unit ###
`Hashtable.delete xt key`

Deletes from the hashtable `xt` the entry with key `key`.
</div>
<div id="hashtable_empty" class="function">

### empty: int → (α → int) → (α → α → ordering) → (α, β) Hashtable.hashtable ###
`Hashtable.empty size keyGen keyOrd`

_Possible error_: `keyGen` should have the signature int → α.
</div>
<div id="hashtable_insert" class="function">

### insert: (α, β) Hashtable.hashtable → α → β → unit ###
`Hashtable.insert xt key value`

Inserts the key-value pair `(key, value)` into the hashtable `xt`.
</div>
<div id="hashtable_lookup" class="function">

### lookup: (α, β) Hashtable.hashtable → α → β option ###
`Hashtable.lookup xt key`

Looks up the entry with key `key` in the `xt` hashtable.
</div>
<div id="hashtable_size" class="function">

### size: (α, β) Hashtable.hashtable → int ###
`Hashtable.size xt`

Returns the size of the hashtable.
</div>
<div id="hashtable_toAscList" class="function">

### toAscList: (α, β) Hashtable.hashtable → (α × β) list ###
`Hashtable.toAscList xt`

Converts the given hashtable into a list where the keys are in ascending order.
</div>
</div>
<div id ="int" class="module">

## Int ##
<div id="int_compare" class="function">

### compare: int → int → ordering ###
`Int.compare m n`

Compares its two arguments.
</div>
<div id="int_div" class="function">

### div: int → int → int ###
`Int.div m n`

See [`div`](#div).
</div>
<div id="int_fromNatString" class="function">

### fromNatString: string → int option ###
`Int.fromNatString xs`

No idea
</div>
<div id="int_fromString" class="function">

### fromString: string → int option ###
`Int.fromString xs`

If possible, parse an integer from the given string. Note that negatives can
be denoted with `-` or `~`, e.g. both `"-1"` and `"~1"` parse to negative one.
</div>
<div id="int_gcd" class="function">

### gcd: int → int → int ###
`Int.gcd m n`

Computes the GCD of its two arguments.
</div>
<div id="int_mod" class="function">

### mod: int → int → int ###
`Int.mod m n`

See [`mod`](#mod).
</div>
<div id="int_toString" class="function">

### toString: int → string ###
`Int.toString n`

Converts the given integer to a string. Note negative numbers are prefixed with
`~` and not a minus sign.
</div>
<div id="int_plus" class="function">

### +: int → int → int ###
`Int.+ m n`

See [`+`](#plus).
</div>
<div id="int_minus" class="function">

### -: int → int → int ###
`Int.- m n`

See [`-`](#minus).
</div>
<div id="int_times" class="function">

### *: int → int → int ###
`Int.* m n`

See [`*`](#times).
</div>
<div id="int_neg" class="function">

### ~: int → int ###
`Int.~ n`

See [`~`](#neg).
</div>
<div id="int_lt" class="function">

### <: int → int → bool ###
`Int.< m n`

See [`<`](#lt).
</div>
<div id="int_gt" class="function">

### >: int → int → bool ###
`Int.> m n`

See [`>`](#gt).
</div>
<div id="int_leq" class="function">

### <=: int → int → bool ###
`Int.<= m n`

See [`<=`](#leq).
</div>
<div id="int_geq" class="function">

### >=: int → int → bool ###
`Int.>= m n`

See [`>=`](#geq).
</div>
</div>
<div id="list" class="module">

## List ##
<div id="list_all" class="function">

### all: (α → bool) → α list → bool ###
`List.all pred xs`

Applies the predicate, `pred`, to every element of the list, `xs`, and returns
true exactly when they all return true. See also [`List.exists`](#list_exists).
</div>
<div id="list_all_distinct" class="function">

### all_distinct: α list → bool ###
`List.all_distinct xs`

Returns true exactly when all the elements of the given list are distinct.
</div>
<div id="list_app" class="function">

### app: (α → β) → α list → unit ###
`List.app f xs`

_Possible error_: Usually the function `f` returns a unit value.
</div>
<div id="list_cmp" class="function">

### cmp: (α → β → ordering) → α list → β list → ordering ###
`List.cmp ord xs ys`

See [`List.collate`](#list_collate).
</div>
<div id="list_collate" class="function">

### collate: (α → β → ordering) → α list → β list → ordering ###
`List.collate ord xs ys`

Performs a lexicographic ordering of the two lists using the ordering `ord`.
Aliases are [`List.cmp`](#list_cmp) and [`List.compare`](#list_compare).
</div>
<div id="list_compare" class="function">

### compare: (α → β → ordering) → α list → β list → ordering ###
`List.compare ord xs ys`

Performs a lexicographic ordering of lists `xs` and `ys` using the ordering
`ord`.
</div>
<div id="list_concat" class="function">

### concat: α list list → α list ###
`List.concat xss`

Concatenates a list of lists into a flat list.
</div>
<div id="list_drop" class="function">

### drop: α list → int → α list ###
`List.drop xs count`

Returns the tail of `xs` with the first `count` elements dropped. See also
[`List.take`](#list_take).
</div>
<div id="list_dropUntil" class="function">

### dropUntil: (α → bool) → α list → α list ###
`List.dropUntil pred xs`

Returns the longest tail of the list `xs` where the first element of the tail
makes `pred` return false. See also [`List.takeUntil`](#list_takeUntil).
</div>
<div id="list_exists" class="function">

### exists: (α → bool) → α list → bool ###
`List.exists pred xs`

Applies the predicate, `pred`, to each element of the list, `xs`, and returns
true exactly when there is at least one true result. See also
[`List.all`](#list_all).
</div>
<div id="list_filter" class="function">

### filter: (α → bool) → α list → α list ###
`List.filter pred xs`

Returns a subsequence of `xs` whose elements all make `pred` return true.
</div>
<div id="list_find" class="function">

### find: (α → bool) → α list → α option ###
`List.find pred xs`

Applies the predicate `pred` to each element of the list `xs`. If there is an
element which `pred` maps to true, then `Some` of that element is returned.
Otherwise, `None` is returned.
</div>
<div id="list_foldi" class="function">

### foldi: (int → α → β → β) → β → α list → β ###
`List.foldi oper init xs`

Folds the operation `oper` through the list `xs`, decreasing through the
indices, starting with the initial value `init`. Applies `oper` to an index, its
associated element, and the previous result.
</div>
<div id="list_foldl" class="function">

### foldl: (α → β → α) → α → β list → α ###
`List.foldl oper init xs`

Folds the operation `oper` through the list `xs`, increasing through the
indices, starting with the initial value `init`.
</div>
<div id="list_foldr" class="function">

### foldr: (α → β → β) → β → α list → β ###
`List.foldr oper init xs`

Folds the operation `oper` through the list `xs`, decreasing through the
indices, starting with the initial value `init`.
</div>
<div id="list_foldri" class="function">

### foldri: (int → α → β → β) → β → α list → β ###
`List.foldri oper init xs`

See [`List.foldi`](#list_foldi).
</div>
<div id="list_front" class="function">

### front: α list → α list ###
`List.front xs`

Prints the given list with the last element omitted.
</div>
<div id="list_genlist" class="function">

### genlist: (int → α) → int → α list ###
`List.genlist gen len`

Generates a list of length `len` using the function `gen` applied to the indices,
`0` up to and including `len - 1`.
</div>
<div id="list_getItem" class="function">

### getItem: α list → (α × α list) option ###
`List.getItem xs`

If `xs` is a non-empty list, then returns `Some` of the pair
`(List.hd xs, List.tl xs)`. Otherwise, `None` is returned.
</div>
<div id="list_hd" class="function">

### hd: α list → α ###
`List.hd xs`

Returns the head of the given list. Raises an exception if the list is empty.
</div>
<div id="list_isPrefix" class="function">

### isPrefix: α list → α list → bool ###
`List.isPrefix xs ys`

Returns true exactly when `xs` is a prefix of the list `ys`.
</div>
<div id="list_last" class="function">

### last: α list → α ###
`List.last xs`

Returns the last element of the given list. Raises an exception if the list is
empty.
</div>
<div id="list_length" class="function">

### length: α list → int ###
`List.length xs`

Returns the length of the list.
</div>
<div id="list_map" class="function">

### map: (α → β) → α list → β list ###
`List.map f xs`

Returns a list resulting from applying the function `f` to every element of
the list `xs`.
</div>
<div id="list_mapi" class="function">

### mapi: (int → α → β) → α list → β list ###
`List.mapi f xs`

Returns a list resulting from applying the function `f` to every index and
associated element of `xs`.
</div>
<div id="list_mapPartial" class="function">

### mapPartial: (α → β option) → α list → β list ###
`List.mapPartial f xs`

Returns a list resulting from applying the function `f` to every element of the
list `xs`. Elements that `f` sends to `None` are dropped from the result.
</div>
<div id="list_member" class="function">

### member: α → α list → bool ###
`List.member elt xs`

Returns true exactly when `elt` is an element of `xs`.
</div>
<div id="list_nth" class="function">

### nth: α list → int → α ###
`List.nth xs idx`

Returns the element of `xs` at index `idx`.
</div>
<div id="list_null" class="function">

### null: α list → bool ###
`List.null xs`

Returns true exactly when the given list is empty.
</div>
<div id="list_pad_left" class="function">

### pad_left: α → int → α list → α list ###
`List.pad_left elt reps xs`

Pads the list `xs` on the left with `reps` copies of the `elt`.
</div>
<div id="list_pad_right" class="function">

### pad_right: α → int → α list → α list ###
`List.pad_right elt reps xs`

Pads the list `xs` on the right with `reps` copies of the `elt`.
</div>
<div id="list_partition" class="function">

### partition: (α → bool) → α list → α list × α list ###
`List.partition pred xs`

Partitions the list `xs` into two lists `(ys, zs)` where `ys` contains all the
elements from `xs` that `pred` maps to true and `zs` contains all those mapped
to false.
</div>
<div id="list_rev" class="function">

### rev: α list → α list ###
`List.rev xs`

Reverses the given list.
</div>
<div id="list_snoc" class="function">

### snoc: α → α list → α list ###
`List.snoc elt xs`

Appends `elt` onto the end of `xs`.
</div>
<div id="list_sort" class="function">

### sort: (α → α → bool) → α list → α list ###
`List.sort ord xs`

Sorts the list `xs` according to the ordering `ord`.

_Possible error_: `ord` should return an ordering value.
</div>
<div id="list_splitAtPki" class="function">

### splitAtPki: (int → α → bool) → (α list → α list → β) → α list → β ###
`List.splitAtPki`

No idea
</div>
<div id="list_sum" class="function">

### sum: int list → int ###
`List.sum xs`

Sums the elements of the list.
</div>
<div id="list_tabulate" class="function">

### tabulate: int → (int → α) → α list ###
`List.tabulate len gen`

Generates a list of length `len` using the function `gen` applied to each index,
`0` up to and including `len - 1`.
</div>
<div id="list_take" class="function">

### take: α list → int → α list ###
`List.take xs count`

Returns the first `count` elements from the head of `xs`. See also
[`List.drop`](#list_drop).
</div>
<div id="list_takeUntil" class="function">

### takeUntil: (α → bool) → α list → α list ###
`List.takeUntil pred xs`

Returns the longest prefix of `xs`, all of whose elements `pred` maps to true.
See also [`List.dropUntil`](#list_dropUntil).
</div>
<div id="list_tl" class="function">

### tl: α list → α list ###
`List.tl xs`

Returns the tail of the given list, i.e. the original list with the first
element dropped. Raises an exception if the list is empty.
</div>
<div id="list_unzip" class="function">

### unzip: (α × β) list → α list × β list ###
`List.unzip xys`

Unzips the list of pairs `xys` into a pair of lists `(xs, ys)` where `xs` is the
list of all the first components from elements of `xys`, and `ys` is the list of
second components.
</div>
<div id="list_update" class="function">

### update: α → int → α list → α list ###
`List.update value idx xs`
</div>
<div id="list_zip" class="function">

### zip: α list × β list → (α × β) list ###
`List.zip (xs, ys)`

Zips two lists into a single list of pairs which is as long as the shortest of
the two given lists.
</div>
<div id="list_concat_op" class="function">

### @: α list → α list → α list ###
`List.@ xs ys`

See [`@`](#concat_list).
</div>
</div>
<div id="map" class="module">

## Map ##
<div id="map_delete" class="function">

### delete: (α, β) map → α → (α, β) map ###
`Map.delete xm key`

Returns the map equal to `xm` with the entry corresponding to `key` removed.
</div>
<div id="map_empty" class="function">

### empty: (α → α → ordering) → (α, β) map ###
`Map.empty ord`

Generates an empty mapping based on the ordering `ord`.
</div>
<div id="map_foldrWithKey" class="function">

### foldrWithKey: (α → β → γ → γ) → γ → (α, β) map → γ ###
`Map.foldrWithKey oper init xm`

Folds through the map `xm` with `oper`, increasing through the keys, starting
with the initial value `init`.
</div>
<div id="map_fromList" class="function">

### fromList: (α → α → ordering) → (α × β) list → (α, β) map ###
`Map.fromList ord xys`

Generates a mapping from an ordering `ord` and a list of pairs `xys`.
</div>
<div id="map_insert" class="function">

### insert: (α, β) map → α → β → (α, β) map ###
`Map.insert xm key value`

Inserts into `xm` the key-value pair `(key, value)`.
</div>
<div id="map_isSubmap" class="function">

### isSubmap: (α, β) map → (α, β) map → bool ###
`Map.isSubmap xm ym`

Returns true exactly when the first argument is a submap of the second.
</div>
<div id="map_isSubmapBy" class="function">

### isSubmapBy: (α → β → bool) → (γ, α) map → (γ, β) map → bool ###
`Map.isSubmapBy cmp xm ym`

Returns true exactly when for every key-value pair `(key, xv)` in `xm` there
exists `(key, yv)` in `ym` such that `cmp xv yv` is true and visa-versa.
</div>
<div id="map_lookup" class="function">

### lookup: (α, β) map → α → β option ###
`Map.lookup xm key`

If `key` is a key in `xm`, returns `Some` of the corresponding value. Otherwise,
returns `None`.
</div>
<div id="map_map" class="function">

### map: (α → β) → (γ, α) map → (γ, β) map ###
`Map.map f xm ym`

Goes through the map `xm` applying `f` to the values of each key-value pair.
</div>
<div id="map_null" class="function">

### null: (α, β) map → bool ###
`Map.null xm`

Returns true exactly when the given map is empty.
</div>
<div id="map_toAscList" class="function">

### toAscList: (α, β) map → (α × β) list ###
`Map.toAscList xm`

Converts a given map to a list of key-value pairs where the elements are sorted
by the keys in ascending order.
</div>
<div id="map_union" class="function">

### union: (α, β) map → (α, β) map → (α, β) map ###
`Map.union xm ym`

Forms the union of two maps.
</div>
</div>
<div id="marshalling" class="module">

## Marshalling ##
<div id="marshalling_n2w2" class="function">

### n2w2: int → byte_array → int → unit ###
`Marshalling.n2w2`

No idea
</div>
<div id="marshalling_w22n" class="function">

### w22n: byte_array → int → int ###
`Marshalling.w22n`

No idea
</div>
</div>
<div id="option" class="module">

## Option ##
<div id="option_compare" class="function">

### compare: (α → β → ordering) → α option → β option → ordering ###
`Option.compare ord xo yo`
</div>
<div id="option_compose" class="function">

### compose: (α → β) → (γ → α option) → γ → β option ###
`Option.compose f g x`

When `g x` yields `Some y`, returns `f y`. Otherwise, returns `None`.
</div>
<div id="option_composePartial" class="function">

### composePartial: (α → β option) → (γ → α option) → γ → β option ###
`Option.composePartial f g x`

When `g x` yields `Some y`, returns `f y`. Otherwise, returns `None`.
</div>
<div id="option_getOpt" class="function">

### getOpt: α option → α → α ###
`Option.getOpt xo default`

Returns `x` when `xo = Some x`, and `default` otherwise.
</div>
<div id="option_isNone" class="function">

### isNone: α option → bool ###
`Option.isNone xo`

Returns true exactly when the given option is `None`.
</div>
<div id="option_isSome" class="function">

### isSome: α option → bool ###
`Option.isSome xo`

Returns true exactly when the given option is a `Some` value.
</div>
<div id="option_join" class="function">

### join: α option option → α option ###
`Option.join xoo`

Returns `Some x` when `xoo = Some (Some x)`, and `None` otherwise.
</div>
<div id="option_map" class="function">

### map: (α → β) → α option → β option ###
`Option.map f xo`

Returns `Some (f x)` when `xo = Some x`, and `None` otherwise.
</div>
<div id="option_map2" class="function">

### map2: (α → β → γ) → α option → β option → γ option ###
`Option.map2 f xo yo`

Returns `Some (f x y)` when `xo = Some x` and `yo = Some y`, and `None`
otherwise.
</div>
<div id="option_mapPartial" class="function">

### mapPartial: (α → β option) → α option → β option ###
`Option.mapPartial f xo`

Returns `f x` when `xo = Some x`, and `None` otherwise.
</div>
<div id="option_valOf" class="function">

### valOf: α option → α ###
`Option.valOf xo`

Returns a value only when the given option is a `Some` value. Otherwise, raises
an exception.
</div>
</div>
<div id="pair" class="module">

## Pair ##
<div id="pair_compare" class="function">

### compare: (α → β → ordering) → (γ → δ → ordering) → α × γ → β × δ → ordering ###
`Pair.compare ord1 ord2 (x1,y1) (x2, y2)`

Performs a lexicographic ordering on the two pairs with the two orderings.
</div>
<div id="pair_map" class="function">

### map: (α → β) → (γ → δ) → α × γ → β × δ ###
`Pair.map f g (x, y) = (f x, g y)`
</div>
<div id="pair_toString" class="function">

### toString: (α → string) → (β → string) → α × β → string ###
Converts a pair into a string given how to convert each component into a
string.
</div>
</div>
<div id="prettyprinter" class="module">

## PrettyPrinter ##
<div id="prettyprinter_fromArray" class="function">

### fromArray: (string app_list → string app_list) → string app_list list → string app_list ###
`PrettyPrinter.fromArray`
</div>
<div id="prettyprinter_fromBool" class="function">

### fromBool: bool → string app_list ###
`PrettyPrinter.fromBool`
</div>
<div id="prettyprinter_fromChar" class="function">

### fromChar: char → string app_list ###
`PrettyPrinter.fromChar`
</div>
<div id="prettyprinter_fromInt" class="function">

### fromInt: int → string app_list ###
`PrettyPrinter.fromInt`
</div>
<div id="prettyprinter_fromList" class="function">

### fromList: (α → string app_list) → α list → string app_list ###
`PrettyPrinter.fromList`
</div>
<div id="prettyprinter_fromNum" class="function">

### fromNum: int → string app_list ###
`PrettyPrinter.fromNum`
</div>
<div id="prettyprinter_fromOption" class="function">

### fromOption: (α → string app_list) → α option → string app_list ###
`PrettyPrinter.fromOption`
</div>
<div id="prettyprinter_fromPair" class="function">

### fromPair: (α → string app_list) → (β → string app_list) → α × β → string app_list ###
`PrettyPrinter.fromPair`
</div>
<div id="prettyprinter_fromRat" class="function">

### fromRat: int × int → string app_list ###
`PrettyPrinter.fromRat`
</div>
<div id="prettyprinter_fromString" class="function">

### fromString: string → string app_list ###
`PrettyPrinter.fromString`
</div>
<div id="prettyprinter_fromVector" class="function">

### fromVector: (string app_list → string app_list) → string app_list list → string app_list ###
`PrettyPrinter.fromVector`
</div>
<div id="prettyprinter_fromWord8" class="function">

### fromWord8: Word8.word → string app_list ###
`PrettyPrinter.fromWord8`
</div>
<div id="prettyprinter_fromWord64" class="function">

### fromWord64: Word64.word → string app_list ###
`PrettyPrinter.fromWord64`
</div>
</div>
<div id="rat" class="module">

## Rat ##
<div id="rat_compare" class="function">

### compare: rat → rat → ordering ###
`Rat.compare r s`

Compares two rationals.
</div>
<div id="rat_denominator" class="function">

### denominator: rat → int ###
`Rat.denominator r`

Returns the denominator.
</div>
<div id="rat_fromInt" class="function">

### fromInt: int → rat ###
`Rat.fromInt n`

Converts an integer to a rational.
</div>
<div id="rat_inv" class="function">

### inv: rat → rat ###
`Rat.inv r`

Computes the reciprocal of the given rational.
</div>
<div id="rat_max" class="function">

### max: rat → rat → rat ###
`Rat.max r s`

Computes the maximum of two rationals.
</div>
<div id="rat_min" class="function">

### min: rat → rat → rat ###
`Rat.min r s`

Computes the minimum of two rationals.
</div>
<div id="rat_numerator" class="function">

### numerator: rat → int ###
`Rat.numerator r`

Returns the numerator.
</div>
<div id="rat_toString" class="function">

### toString: rat → string ###
`Rat.toString r`

Converts the given rational to a string.
</div>
<div id="rat_plus" class="function">

### +: rat → rat → rat ###
`Rat.+ r s`

Adds two rationals.
</div>
<div id="rat_minus" class="function">

### -: rat → rat → rat ###
`Rat.- r s`

Subtracts two rationals.
</div>
<div id="rat_neg" class="function">

### ~: rat → rat ###
`Rat.~ r`

Negates a rational.
</div>
<div id="rat_times" class="function">

### *: rat → rat → rat ###
`Rat.* r s`

Multiplies two rationals.
</div>
<div id="rat_divides" class="function">

### /: rat → rat → rat ###
`Rat./ r s`

Divides two rationals.
</div>
<div id="rat_lt" class="function">

### <: rat → rat → bool ###
`Rat.< r s`

Returns true exactly when the first rational is strictly less than the second.
</div>
<div id="rat_gt" class="function">

### >: rat → rat → bool ###
`Rat.> r s`

Returns true exactly when the first rational is strictly greater than the
second.
</div>
<div id="rat_leq" class="function">

### <=: rat → rat → bool ###
`Rat.<= r s`

Returns true exactly when the first rational is less than or equal to the
second.
</div>
<div id="rat_geq" class="function">

### >=: rat → rat → bool ###
`Rat.>= r s`

Returns true exactly when the first rational is greater than or equal to the
second.
</div>
</div>
<div id="runtime" class="module">

## Runtime ##
<div id="runtime_abort" class="function">

### abort: unit → unit ###
`Runtime.abort ()`
</div>
<div id="runtime_assert" class="function">

### assert: bool → string → unit ###
`Runtime.assert b xs`
</div>
<div id="runtime_debugMsg" class="function">

### debugMsg: string → unit ###
`Runtime.debugMsg xs`
</div>
<div id="runtime_exit" class="function">

### exit: int → unit ###
`Runtime.exit n`
</div>
<div id="runtime_fail" class="function">

### fail: unit → unit ###
`Runtime.fail ()`
</div>
<div id="runtime_fullGC" class="function">

### fullGC: unit → unit ###
`Runtime.fullGC ()`
</div>
</div>
<div id="string" class="module">

## String ##
<div id="string_collate" class="function">

### collate: (char → char → ordering) → string → string → ordering ###
`String.collate ord xs ys`

Computes the lexicographic ordering of two strings with the ordering `ord`.
</div>
<div id="string_compare" class="function">

### compare: string → string → ordering ###
`String.compare xs ys`

Computes the lexicographic ordering of two strings.
</div>
<div id="string_concat" class="function">

### concat: string list → string ###
`String.concat xss`

Concatenates a list of strings.
</div>
<div id="string_concatWith" class="function">

### concatWith: string → string list → string ###
`String.concatWith sep xs`

Concatenates a list of strings interleaved with `sep`.
</div>
<div id="string_explode" class="function">

### explode: string → char list ###
`String.explode xs`

Converts a string into a list of characters.
</div>
<div id="string_extract" class="function">

### extract: string → int → int option → string ###
`String.extract xs start endo`

Extracts a substring from `xs` that starts at `start`. The end of the substring
is the end of the string if `endo` is `None`, otherwise ends at the value
contained within.
</div>
<div id="string_fields" class="function">

### fields: (char → bool) → string → string list ###
`String.fields pred xs`

Splits up string `xs` into pieces whenever `pred` is true at a character. These
characters at which `pred` is true are _not_ present in the pieces. Alias
[String.tokens](#string_tokens).
</div>
<div id="string_implode" class="function">

### implode: char list → string ###
`String.implode cs`

Converts a list of characters into a string.
</div>
<div id="string_isPrefix" class="function">

### isPrefix: string → string → bool ###
`String.isPrefix xs ys`

Determines whether the first string is a prefix of the second.
</div>
<div id="string_isSubstring" class="function">

### isSubstring: string → string → bool ###
`String.isSubstring xs ys`

Determines whether the first string is a substring of the second.
</div>
<div id="string_isSuffix" class="function">

### isSuffix: string → string → bool ###
`String.isSuffix xs ys`

Determines whether the first string is a suffix of the second.
</div>
<div id="string_size" class="function">

### size: string → int ###
`String.size xs`

Returns the size of the string.
</div>
<div id="string_split" class="function">

### split: (char → bool) → string → string × string ###
`String.split pred xs`

The longest prefix of `xs` that satisfies `pred` is the first string returned
the rest of `xs` is the second.
</div>
<div id="string_str" class="function">

### str: char → string ###
`String.str c`

Converts a character into a size 1 string.
</div>
<div id="string_strcat" class="function">

### strcat`: string → string → string ###
`String.strcat xs ys`

See [`^`](#concat_string).
</div>
<div id="string_sub" class="function">

### sub: string → int → char ###
`String.sub xs idx`

Returns the `idx`th character of `xs`.
</div>
<div id="string_substring" class="function">

### substring: string → int → int → string ###
`String.substring xs start end`

Returns the substring of `xs` that starts at index `start` and ends at `end`.
</div>
<div id="string_tokens" class="function">

### tokens: (char → bool) → string → string list ###
`String.tokens pred xs`

See [List.fields](#list_fields).
</div>
<div id="string_translate" class="function">

### translate: (char → char) → string → string ###
`String.translate tr xs`
Performs a character by character translation of the given string.
</div>
<div id="string_concat_op" class="function">

### ^: string → string → string ###
`String.^ xs ys`

See [`^`](#concat_string).
</div>
<div id="string_lt" class="function">

### <: string → string → bool ###
`String.< xs ys`

Returns true exactly when the first string comes before the second
lexicographically.
</div>
<div id="string_gt" class="function">

### >: string → string → bool ###
`String.> xs ys`

Returns true exactly when the first string after before the second
lexicographically.
</div>
<div id="string_leq" class="function">

### <=: string → string → bool ###
`String.<= xs ys`

Returns true exactly when the first string comes before or is equal to the
second lexicographically.
</div>
<div id="string_geq" class="function">

### >=: string → string → bool ###
`String.>= xs ys`

Returns true exactly when the first string comes after or is equal to the
second lexicographically.
</div>
</div>
<div id="textio" class="module">

## TextIO ##
<div id="textio_b_closeIn" class="function">

### b_closeIn: TextIO.b_instream → unit ###
`TextIO.b_closeIn ins`
</div>
<div id="textio_b_input" class="function">

### b_input: TextIO.b_instream → byte_array → int → int → int ###
`TextIO.b_input ins bs m n`
</div>
<div id="textio_b_input1" class="function">

### b_input1: TextIO.b_instream → char option ###
`TextIO.b_input1 ins`
</div>
<div id="textio_b_inputAllTokens" class="function">

### b_inputAllTokens: TextIO.b_instream → (char → bool) → (string → α) → α list list ###
`TextIO.b_inputAllTokens ins pred tokenize`
</div>
<div id="textio_b_inputAllTokensFrom" class="function">

### b_inputAllTokensFrom: string → (char → bool) → (string → α) → α list list option ###
`TextIO.b_inputAllTokensFrom xs pred tokenize`
</div>
<div id="textio_b_inputLine" class="function">

### b_inputLine: TextIO.b_instream → string option ###
`TextIO.b_inputLine ins`
</div>
<div id="textio_b_inputLineTokens" class="function">

### b_inputLineTokens: TextIO.b_instream → (char → bool) → (string → α) → α list option ###
`TextIO.b_inputLineTokens ins pred tokenize`
</div>
<div id="textio_b_inputLines" class="function">

### b_inputLines: TextIO.b_instream → string list ###
`TextIO.b_inputLines ins`
</div>
<div id="textio_b_inputLinesFrom" class="function">

### b_inputLinesFrom: string → string list option ###
`TextIO.b_inputLinesFrom xs`
</div>
<div id="textio_b_inputUtil" class="function">

### b_inputUntil: TextIO.b_instream → char → string ###
`TextIO.b_inputUntil ins c`
</div>
<div id="textio_b_openIn" class="function">

### b_openIn: string → TextIO.b_instream ###
`TextIO.b_openIn xs`
</div>
<div id="textio_b_openInSetBufferSize" class="function">

### b_openInSetBufferSize: string → int → TextIO.b_instream ###
`TextIO.b_openInSetBufferSize xs buffSize`
</div>
<div id="textio_closeIn" class="function">

### closeIn: TextIO.instream → unit ###
`TextIO.closeIn ins`
</div>
<div id="textio_closeOut" class="function">

### closeOut: TextIO.outstream → unit ###
`TextIO.closeOut outs`
</div>
<div id="textio_copy" class="function">

### copy: TextIO.instream → TextIO.outstream → unit ###
`TextIO.copy ins outs`
</div>
<div id="textio_input1" class="function">

### input1: TextIO.instream → char option ###
`TextIO.input1 ins`
</div>
<div id="textio_inputAll" class="function">

### inputAll: TextIO.instream → string ###
`TextIO.inputAll ins`
</div>
<div id="textio_inputLine" class="function">

### inputLine: TextIO.instream → string option ###
`TextIO.inputLine ins`
</div>
<div id="textio_inputLines" class="function">

### inputLines: TextIO.instream → string list ###
`TextIO.inputLines ins`
</div>
<div id="textio_inputLinesFrom" class="function">

### inputLinesFrom: string → string list option ###
`TextIO.inputLinesFrom xs`
</div>
<div id="textio_openIn" class="function">

### openIn: string → TextIO.instream ###
`TextIO.openIn xs`
</div>
<div id="textio_openOut" class="function">

### openOut: string → TextIO.outstream ###
`TextIO.openOut xs`
</div>
<div id="textio_output" class="function">

### output: TextIO.outstream → string → unit ###
`TextIO.output outs xs`
</div>
<div id="textio_output1" class="function">

### output1: TextIO.outstream → char → unit ###
`TextIO.output outs c`
</div>
<div id="textio_print" class="function">

### print: string → unit ###
`TextIO.print xs`
</div>
<div id="textio_print_err" class="function">

### print_err: string → unit ###
`TextIO.print_err xs`
</div>
<div id="textio_print_list" class="function">

### print_list: string list → unit ###
`TextIO.print_list xss`
</div>
<div id="textio_stdErr" class="function">

### stdErr: TextIO.outstream ###
`TextIO.stdErr`
</div>
<div id="textio_stdIn" class="function">

### stdIn: TextIO.instream ###
`TextIO.stdIn`
</div>
<div id="textio_stdOut" class="function">

### stdOut: TextIO.outstream ###
`TextIO.stdOut`
</div>
</div>
<div id="vector" class="module">

## Vector ##
<div id="vector_all" class="function">

### all: (α → bool) → α Vector.vector → bool ###
`Vector.all pred xs`

Applies the predicate, `pred`, to every element of the vector, `xs`, and returns
true exactly when they all return true. See also
[`Vector.exists`](#vector_exists).
</div>
<div id="vector_collate" class="function">

### collate: (α → β → ordering) → α Vector.vector → β Vector.vector → ordering ###
`Vector.collate ord xs ys`

Computes the lexicographic ordering of two vectors with the ordering `ord`.
</div>
<div id="vector_concat" class="function">

### concat: α Vector.vector list → α Vector.vector ###
`Vector.concat xss`

Concatenates a list of vectors into a single vector.
</div>
<div id="vector_exists" class="function">

### exists: (α → bool) → α Vector.vector → bool ###
`Vector.exists pred xs`

Applies the predicate, `pred`, to each element of the vector, xs, and returns
true exactly when there is at least one true result. See also
[`Vector.all`](#vector_all).
</div>
<div id="vector_find" class="function">

### find: (α → bool) → α Vector.vector → α option ###
`Vector.find pred xs`

Applies the predicate `pred` to each element of the vector `xs`. If there is an
element which `pred` maps to true, then `Some` of that element is returned.
Otherwise, `None` is returned.
</div>
<div id="vector_findi" class="function">

### findi: (int → α →` bool`) → α Vector.vector → (int × α) option ###
`Vector.findi predi xs`

Searches through the vector `xs` for an index and associated element that
results in true when the predicate `predi` is applied.
</div>
<div id="vector_foldl" class="function">

### foldl: (α → β → α) → α → β Vector.vector → α ###
`Vector.foldl oper init xs`

Folds the operation `oper` through the vector `xs`, increasing through the
indices, starting with the initial value `init`.
</div>
<div id="vector_foldli" class="function">

### foldli: (int → α → β → β) → β → α Vector.vector → β ###
`Vector.foldi oper init xs`

Folds the operation `oper` through the vector `xs`, increasing through the
indices, starting with the initial value `init`. Applies `oper` to an index, its
associated element, and the previous result.

_Possible error_: Signature of `oper` is the same for folding right.
</div>
<div id="vector_foldr" class="function">

### foldr: (α → β → β) → β → α Vector.vector → β ###
`Vector.foldl oper init xs`

Folds the operation `oper` through the vector `xs`, decreasing through the
indices, starting with the initial value `init`.
</div>
<div id="vector_foldri" class="function">

### foldri: (int → α → β → β) → β → α Vector.vector → β ###
`Vector.foldi oper init xs`

Folds the operation `oper` through the vector `xs`, decreasing through the
indices, starting with the initial value `init`. Applies `oper` to an index, its
associated element, and the previous result.
</div>
<div id="vector_fromList" class="function">

### fromList: α list → α Vector.vector ###
`Vector.fromList xs`

Converts a list to a vector.
</div>
<div id="vector_length" class="function">

### length: α Vector.vector → int ###
`Vector.length xs`

Returns the length of an vector.
</div>
<div id="vector_map" class="function">

### map: α Vector.vector → (α → β) → β Vector.vector ###
`Vector.map xs f`

Returns a vector resulting from applying the function `f` to every element of
the vector `xs`.

_Possible error_: Inconsistent signature with other `map`s.
</div>
<div id="vector_mapi" class="function">

### mapi: α Vector.vector → (int → α → β) → β Vector.vector ###
`Vector.mapi xs f`

Returns a vector resulting from applying the function `f` to every index and
associated element of `xs`.

_Possible error_: Inconsistent signature with other `mapi`s.
</div>
<div id="vector_sub" class="function">

### sub: α Vector.vector → int → α ###
`Vector.sub xs idx`

Returns the `idx`th element of `xs`.
</div>
<div id="vector_tabulate" class="function">

### tabulate: int → (int → α) → α Vector.vector ###
`Vector.tabulate len gen`

Generates a vector of length `len` using the function `gen` applied to each
index, `0` up to and including `len - 1`.
</div>
<div id="vector_toList" class="function">

### toList: α Vector.vector → α list ###
`Vector.toList xs`

Converts a vector to a list.
</div>
<div id="vector_update" class="function">

### update: α Vector.vector → int → α → α Vector.vector ###
`Vector.update xs idx elt`

Returns a new vector which is identical to `xs` with the exception of the
`idx`th element being replaced by `elt`.
</div>
</div>
<div id="word8" class="module">

### Word8 ###
<div id="word8_andb" class="function">

### andb: Word8.word → Word8.word → Word8.word ###
`Word8.andb w1 w2`

Logical and of two bytes
</div>
<div id="word8_fromInt" class="function">

### fromInt: int → Word8.word ###
`Word8.fromInt n`
</div>
<div id="word8_notb" class="function">

### notb: Word8.word → Word8.word ###
`Word8.notb w`

Logical not of a byte
</div>
<div id="word8_orb" class="function">

### orb: Word8.word → Word8.word → Word8.word ###
`Word8.orb w1 w2`

Logical or of two bytes
</div>
<div id="word8_toInt" class="function">

### toInt: Word8.word → int ###
`Word8.toInt w`

Converts a byte into an integer.
</div>
<div id="word8_xorb" class="function">

### xorb: Word8.word → Word8.word → Word8.word ###
`Word8.xorb w1 w2`

Logical xor of two bytes
</div>
<div id="word8_plus" class="function">

### +: Word8.word → Word8.word → Word8.word ###
`Word8.+ w1 w2`

Sum of two bytes
</div>
<div id="word8_minus" class="function">

### -: Word8.word → Word8.word → Word8.word ###
`Word8.- w1 w2`

Difference of two bytes
</div>
<div id="word8_shiftl" class="function">

### <<: Word8.word → int → Word8.word ###
`Word8.<< w n`

Logical shift left
</div>
<div id="word8_lshiftr" class="function">

### >>: Word8.word → int → Word8.word ###
`Word8.>> w n`

Logical shift right
</div>
<div id="word8_ashiftr" class="function">

### ~>>: Word8.word → int → Word8.word ###
`Word8.~>> w n`

Arithmetic shift right
</div>
</div>
<div id="word8array" class="module">

## Word8Array ##
<div id="word8array_array" class="function">

### array: int → Word8.word → byte_array ###
`Word8Array.array n w`

Creates a byte array of size `n` all of whose elements are `w`.
</div>
<div id="word8array_copy" class="function">

### copy: byte_array → int → int → byte_array → int → unit ###
`Word8Array.copy bs1 m n bs2 p`
</div>
<div id="word8array_copyVec" class="function">

### copyVec: string → int → int → byte_array → int → unit ###
`Word8Array.copyVec xs m n bs p`
</div>
<div id="word8array_findi" class="function">

### findi: (Word8.word → bool) → byte_array → (int × Word8.word) option ###
`Word8Array.findi pred bs`
</div>
<div id="word8array_length" class="function">

### length: byte_array → int ###
`Word8Array.length bs`

Returns the length of a byte array.
</div>
<div id="word8array_sub" class="function">

### sub: byte_array → int → Word8.word ###
`Word8Array.sub bs idx`

Returns the `idx`th byte in the byte array `bs`.
</div>
<div id="word8array_substring" class="function">

### substring: byte_array → int → int → string ###
`Word8Array.substring bs m n`
</div>
<div id="word8array_update" class="function">

### update: byte_array → int → Word8.word → unit ###
`Word8Array.update bs idx value`

Updates the `idx`th byte to be `value` in the byte array `bs`.
</div>
</div>
<div id="word64" class="module">

## Word64 ##
<div id="word64_andb" class="function">

### andb: Word64.word → Word64.word → Word64.word ###
`Word64.andb w1 w2`

Logical and of two words.
</div>
<div id="word64_concatAll" class="function">

### concatAll: Word8.word → Word8.word → Word8.word → Word8.word → Word8.word → Word8.word → Word8.word → Word8.word → Word64.word ###
`Word64.concatAll w0 w1 w2 w3 w4 w5 w6 w7`

Concatenation of eight bytes into one 64-bit word.
</div>
<div id="word64_fromInt" class="function">

### fromInt: int → Word64.word ###
`Word64.fromInt n`
</div>
<div id="word64_notb" class="function">

### notb: Word64.word → Word64.word ###
`Word64.notb w`

Logical not of a word
</div>
<div id="word64_orb" class="function">

### orb: Word64.word → Word64.word → Word64.word ###
`Word64.orb w1 w2`

Logical or of two words
</div>
<div id="word64_toInt" class="function">

### toInt: Word64.word → int ###
`Word64.toInt w`

Converts an 64-bit word to an integer.
</div>
<div id="word64_xorb" class="function">

### xorb: Word64.word → Word64.word → Word64.word ###
`Word64.xorb w1 w2`

Logical xor of two words
</div>
<div id="word64_plus" class="function">

### +: Word64.word → Word64.word → Word64.word ###
`Word64.+ w1 w2`

Sum of two words
</div>
<div id="word64_minus" class="function">

### -: Word64.word → Word64.word → Word64.word ###
`Word64.- w1 w2`

Difference of two words
</div>
<div id="word64_shiftl" class="function">

### <<: Word64.word → int → Word64.word ###
`Word64.<< w n`

Logical shift left
</div>
<div id="word64_lshiftr" class="function">

### >>: Word64.word → int → Word64.word ###
`Word64.>> w n`

Logical shift right
</div>
<div id="word64_ashiftr" class="function">

### ~>>: Word64.word → int → Word64.word ###
`Word64.~>> w n`

Arithmetic shift right
</div>
</div>
</div>
<div id="exceptions">

# Exceptions #
</div>
