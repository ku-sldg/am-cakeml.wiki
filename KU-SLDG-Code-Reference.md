# Table of Contents #

1. [Utilities](#utilities)
   1. [BinaryParser](#binaryparser)
   1. [ByteString](#bytestring)
   1. [Extra](#extra)
      1. [CharExtra](#charextra)
      1. [ListExtra](#listextra)
      1. [OptionExtra](#optionextra)
      1. [TextIOExtra](#textioextra)
      1. [Word8ArrayExtra](#word8arrayextra)
      1. [Word8Extra](#word8extra)
   1. [Http](#http)
   1. [Json](#json)
   1. [Parser](#parser)
   1. [Misc](#misc)
      1. [FFI](#ffi)
      1. [Result](#result)
1. [System](#system)
   1. [Crytpo](#crytpo)
   1. [Random](#random)
   1. [Socket](#socket)
   1. [Time](#time)
      1. [Cache](#cache)
   1. [Meas](#meas)

# Utilities #

## BinaryParser ##

Uses the type aliases `stream = BString.bstring × int` and
`α parser = stream → (α, string) result × stream`. The `stream` consists of a 
byte string and a count of the number of bytes that have been processed so far.
The `α parser` represents a parser combinator for a byte string.

Depends upon `util/Misc.sml`, `util/Extra.sml`, and `util/ByteString.sml`.

### any: int → BString.bstring parser ###
`BinaryParser.any len`

Consumes exactly `len` bytes and then succeeds. If there aren't enough bytes,
this function fails.

### at: int → α parser → α parser ###
`BinaryParser.at pos p`

Runs the parser `p` failing if the position field is different from `pos`.

### bind: α parser → (α → β parser) → β parser ###
`BinaryParser.bind p funcp`

Runs parser `p`, and upon success, passes the result to `funcp` which generates
a second parser combinator that is run.

### choice: (α parser) list → α parser ###
`BinaryParser.choice ps`

Runs through a list of parsers to try until either one succeeds or all options
fail. Upon the first success, this function returns that result. Otherwise this
fails.

### count: int → α parser → (α list) parser ###
`BinaryParser.count n p`

Runs the parser `p` exactly `n` times, collecting the results in a list. If `n`
is not positive, this function returns a successful result. 

### empty: unit parser ###
`BinaryParser.empty`

Parser for the empty byte string. Used to mark the occurrence of the end of a
byte string.

### endingNulls: int → unit parser ###
`BinaryParser.endingNulls width`

Parses null bytes until the position field is a multiple of `width`, then
expects the byte string to be exhausted. If the current position is already a
multiple of `width`, then the byte string is expected to be empty.

### fixedInt: int → BString.endianness → int parser ###
`BinaryParser.fixedInt width endian`

Parses a fixed `width` integer according to the given `endian` format.

### label: string → α parser → α parser ###
`BinaryParser.label errMsg p`

Runs parser `p` over the byte string and upon failure returns the error message
`errMsg`.

### leftoverNulls: int → unit parser ###
`BinaryParser.leftoverNulls width`

Parses null bytes until the position field is a multiple of `width`. If the
current position is already a multiple of `width`, then this function succeeds
without consuming input.

### map: (α → β) → α parser → β parser ###
`BinaryParser.map f p`

Runs parser `p` and upon success, applies the function `f` to the result.

### nulls: int → unit parser ###
`BinaryParser.nulls len`

Parses `len` null bytes.

### parse: α parser → BString.bstring → (α, string) result ###
`BinaryParser.parse p bs`

Runs the parser `p` over the byte string `bs`, returning the result.

### parseWithPrefix: α parser → string → string → (α, string) result ###
`BinaryParser.parseWithPrefix p prefix str`

Runs the parser `p` over the string `str` after stripping off the prefix
`prefix`.

### remainingNulls: int → α parser → α parser ###
`BinaryParser.remainingNulls width p`

Parses null bytes until the position field is a multiple of `width`, then runs
the parser `p`. If the current position is already a multiple of `width`, then
the only parser `p` is run. See [`endingNulls`](#endingNulls-int--unit-parser)
and [`leftoverNulls`](#leftoverNulls-int--unit-parser) as useful instances
of this function.

### resetPos: int → α parser → α parser ###
`BinaryParser.resetPos pos p`

Runs the parser `p` overwritting the position field `pos`.

### return: α → β parser → α parser ###
`BinaryParser.return value p`

Runs parser `p` over the byte string and on success returns the value `value`.

### seq: α parser → β parser → β parser ###
`BinaryParser.seq p1 p2`

Sequentially runs parser `p1` and then `p2` over the given byte string,
discarding a successful result from `p1`.

### seqs: (α parser) list → (α list) parser ###
`BinaryParser.seqs ps`

Runs a sequence of parsers `ps`, one after the another.

### success: unit parser ###
`BinaryParser.success`

Parser which succeeds without ever consuming input.

## ByteString ##

This file contains a type `bstring` which wraps a CakeML string, treating each
character as a byte&mdash;e.g., `"A"` would represent the byte string `0x40`. It
also contains a simple datatype `endianness` which has two 0-ary constructors
`BigEndian` and `LittleEndian` which serve as flags telling various functions
how to treat the byte strings.

This file depends upon `./util/Extra.sml`.

### compare: bstring → bstring → ordering ###
`BString.compare bs1 bs2`

### concat: bstring → bstring → bstring ###
`BString.concat bs1 bs2`

### concatList: bstring list → bstring ###
`BString.concatList bss`

### empty: bstring ###
`BString.empty`

### explode: bstring → Word8.word list ###
`BString.explode bs`

### extract: bstring → int → int option → bstring ###
`BString.extract bs start leno`

### foldl: (α → Word8.word → α) → α → bstring → α ###
`BString.foldl`

### foldli: (int → char → Word8.word → char) → char → bstring → char ###
`BString.foldli`

### foldr: (Word8.word → α → α) → α → bstring → α ###
`BString.foldr`

### foldri: (int → Word8.word → α → α) → α → bstring → α ###
`BString.foldri`

### fromByteArray: byte_array → bstring ###
`BString.fromByteArray ba`

### fromCString: string → bstring ###
`BString.fromCString str`

Takes the longest prefix of `str` which consists of non-null characters and
treats it as a byte string. 

### fromInt: BString.endianness → int → bstring ###
`BString.fromInt endian num`

Converts the integer `num` into the given `endian` format. If `num` is negative,
the empty byte string is returned.

### fromIntLength: int → BString.endianness → int → bstring ###
`BString.fromIntLength len endian num`

Converts the integer `num` into the given `endian` format with a fixed length of
`len`. Negative values of `num` will result in a byte string of nulls.

### fromString: string → bstring ###
`BString.fromString bs`

_This is probably not the function you want._ Most likely you want to use the
[BString.unshow](#unshow-string--bstring) to convert a hexadecimal string to a
byte string. This function merely treats each character as a byte, e.g. the
string `"A"` would be interpreted as `0x40`.

### implode: Word8.word list → bstring ###
`BString.implode ws`

### isEmpty: bstring → bool ###
`BString.isEmpty bs`

### hd: bstring → Word8.word ###
`BString.hd bs`

Explodes the byte string `bs` into a list of bytes, then takes the head of the
list.

### nullByte: bstring ###
`BString.nullByte`

A single null byte.

### length: bstring → int ###
`BString.length bs`

### map: (Word8.word → Word8.word) → bstring → bstring ###
`BString.map func bs`

### nulls: int → bstring ###
`BString.nulls len`

Generates a byte string of null bytes whose length is `len`.

### replicate: int → Word8.word → bstring ###
`BString.replicate len w`

Generates a byte string which consists of `len` copies of the byte `w`.

### rev: bstring → bstring ###
`BString.rev bs`

Reverses the byte string.

### show: bstring → string ###
`BString.show bs`

Converts a byte string into a string of hexadecimals.

### singleton: Word8.word → bstring ###
`BString.singleton w`

Promotes a single byte into a byte string.

### sub: bstring → int → Word8.word ###
`BString.sub bs idx`

Gets the byte at index `idx` in the byte string `bs`.

### substring: bstring → int → int → bstring ###
`BString.substring bs start len`

Gets a substring of the byte string `bs` starting at index `start` with lenght
`len`.

### tl: bstring → bstring ###
`BString.tl bs`

Explodes the byte string `bs` into a list of bytes, then takes the tail of the
list, and finally implodes the list.

### toByteArray: bstring → byte_array ###
`BString.toByteArray bs`

### toCString: bstring → string ###
`BString.toCString bs`

Takes the longest prefix of non-null bytes in the byte string `bs` and treats
them as characters in a string.

### toInt: BString.endianness → bstring → int ###
`BString.toInt endian bs`

Converts a byte string `bs` in the `endian` format into a nonnegative integer.

### tokens: (Word8.word → bool) → bstring → bstring list ###
`BString.tokens pred bs`

Like `String.tokens` but for byte strings.

### toLength: BString.endianness → int → bstring → bstring ###
`BString.toLength endian len bs`

Either extends the byte string `bs` to the given length `len` or takes the most
significant substring of that length according to the `endian` format.

### toString: bstring → string ###
`BString.toString bs`

_This is probably not the function you want._ Most likely you want to use the
[BString.show](#show-bstring--string) to convert a byte string to a hexadecimal
string. This function merely treats each byte as a character, e.g. the
byte `0x40` would be interpreted as the string `"A"`.

### unshow: string → bstring ###
`BString.unshow str`

Takes a hexadecimal string `str` and converts it to a byte string. Throws an
[`Word8Extra.InvalidHex`](#word8extra) exception if the string has an odd length
or a conversion is unsuccessful.

### xor: BString.endianness → bstring → bstring → bstring ###
`BString.xor bs1 bs2`

## Extra ##

### CharExtra ###

#### crlf: string ####
`CharExtra.crlf`

#### isAlpha: char → bool ####
`CharExtra.isAlpha chr`

Only works for ASCII character set.

#### isAlphaNum: char → bool ####
`CharExtra.isAlphaNum chr`

Only works for ASCII character set.

#### isDigit: char → bool ####
`CharExtra.isDigit chr`

Only works for ASCII character set.

#### isHex: char → bool ####
`CharExtra.isHex chr`

#### isLower: char → bool ####
`CharExtra.isLower chr`

Only works for ASCII character set.

#### isOctal: char → bool ####
`CharExtra.isOctal chr`

#### isSpace: char → bool ####
`CharExtra.isSpace chr`

Only works for ASCII character set.

#### isUpper: char → bool ####
`CharExtra.isUpper chr`

Only works for ASCII character set.

#### null: char ####
`CharExtra.null`

### ListExtra ###

#### intersperse: α → α list → α list ####
`ListExtra.intersperse sep xs`

Creates a list from the elements of `xs` with each pair separated by the element
`sep`.

#### replicate: int → α → α list ####
`ListExtra.replicate len elt`

Generates a list of length `len` containing only `elt`. See also
[`List.genlist`](#genlist-int--%CE%B1--int--%CE%B1-list).

#### span: (α → bool) → α list → α list × α list ####
`ListExtra.span pred xs`

Splits the list `xs` into the largest prefix that satisfies `pred` and the
remainder of the list.

#### zip: α list → β list → (α × β) list ####
`ListExtra.zip xs ys`

Zips two lists together into a list of pairs.

#### zipWith: (α → β → γ) → α list → β list → γ list ####
`ListExtra.zipWidth func xs ys`

Zips two lists together using the function `func`.

### OptionExtra ###

#### option: α → (β → α) → β option → α ####
`OptionExtra.option noneValue someFunc xo`

If `xo = None`, then `noneValue` is returned. Otherwise `xo = Some x` and
`someFunc x` is returned.

### StringExtra ###

#### crlfLines: string → string list ####
`StringExtra.crlfLines str`

Break the string `str` up at each occurrence of `\r\n`.

#### escape: : string → string ####
`StringExtra.escape str`

Takes a string `str` and escapes all occurences of `\` and `"`.

#### foldl: (α → char → α) → α → string → α ####
`StringExtra.foldl func init str`

#### foldli: (int → char → α → α) → α → string → α ####
`StringExtra.foldli func init str`

#### foldr: (char → α → α) → α → string → α ####
`StringExtra.foldr func init str`

#### foldri: (int → char → α → α) → α → string → α ####
`StringExtra.foldri func init str`

#### map: (char → char) → string → string ####
`StringExtra.map func str`

#### rev: string → string ####
`StringExtra.rev str`

Reverses the string `str`.

#### splitAt: int → string → string * string ####
`StringExtra.splitAt idx str`

Split `str` at index `idx` so that `(str[0..idx - 1], str[idx..])` is returned.

#### toCString: string → string ####
`StringExtra.toCString str`

Takes the longest prefix of `str` which consists of non-null characters.

### TextIOExtra ###

#### printLn: string → unit ####
`TextIOExtra.printLn str`

#### printLn_err: string → unit ####
`TextIOExtra.printLn_err str`

### Word8ArrayExtra ###

#### nulls: int → byte_array ####
`Word8ArrayExtra.nulls len`

Generates an array of null bytes with length `len`.

### Word8Extra ###

Defines an `InvalidHex` exception which is usually thrown when converting a
hexadecimal string to a byte fails.

#### null: Word8.word ####
`Word8Extra.null`

#### toHex: Word8.word → string ####
`Word8Extra.toHex`

Converts a byte to a hexadecimal string of length 2.

#### fromHex: string → Word8.word ####
`Word8Extra.fromHex`

Tries to convert a hexadecimal string to a byte. Throws `InvalidHex` if
unsuccessful.

## Http ##

This file introduces two new datatypes: a HTTP `request` and a HTTP `response`.
The `request` takes a HTTP verb as a `string`, a URL as a `string`, a HTTP
version as a `string`, headers as a `(string × string) list` , and a message as
a `string option`. The `response` takes a HTTP version as a `string`, a HTTP
status code as a `string`, a HTTP response phrase as a `string`, headers as a
`(string × string) list`, and a message as a `string`.

This file depends upon `./util/Misc.sml`, `./util/Extra.sml`, and
 `./util/Parser.sml`.

### print_request: Http.request → string ###
`Http.print_request`

Converts a HTTP request to a string to be printed to the console, i.e. uses `\n`
to terminate lines.

### print_response: Http.response → string ###
`Http.print_response`

Converts a HTTP response to a string to be printed to the console, i.e. uses
`\n` to terminate lines.

### requestFromString: string → (Http.request, string) result ###
`Http.requestFromString`

Parses a HTTP request from a string.

### requestToString: Http.request → string ###
`Http.requestToString req`

Converts a HTTP request to a string to be sent over the wire, i.e. uses `\r\n`
to terminate lines.

### responseExtractMessage: Http.response → (string list → α) → (α, string) result ###
`Http.responseExtractMessage`

Used to extract a chunked HTTP message.

### responseFromString: string → (Http.response, string) result ###
`Http.responseFromString`

Parses a HTTP response from a string.

### responseToString: Http.response → string ###
`Http.responseToString`

Converts a HTTP response to a string to be sent over the wire, i.e. uses `\r\n`
to terminate lines.

## Json ##
Defines a JSON datatype called `json` and an exception `Exn` that takes two
strings.

Depends upon `./util/Misc.sml`, `./util/Extra.sml`, and `./util/Parser.sml`.

### fromBool: bool → Json.json ###
`Json.fromBool b`

Converts a boolean into a JSON value.

### fromDouble: Word64.word → Json.json ###
`Json.fromDouble d`

Converts a double into a JSON value.

### fromInt: int → Json.json ###
`Json.fromInt n`

Converts an integer into a JSON value.

### fromList: Json.json list → Json.json ###
`Json.fromList xs`

Converts a list of JSON values into a single JSON array.

### fromMap: (string, Json.json) map → Json.json ###
`Json.fromMap xm`

Converts a map of strings to JSON values into a JSON object.

### fromPairList: (string × Json.json) list → Json.json ###
`Json.fromPairList xs`

Converts a list of pairs of strings and JSON values into a JSON object.

### fromString: string → Json.json ###
`Json.fromString str`

Converts a string into a JSON value.

### insert: Json.json → string → Json.json → Json.json option ###
`Json.insert json key value`

If `json` is a JSON object, then insert the `key` and `value` pair and return
the result. Otherwise, return `None`.

### isNull: Json.json → bool ###
`Json.isNull json`

Returns true if and only if `json` is null.

### lookup: string → Json.json → Json.json option ###
`Json.lookup key json`

Looks up the value associated with the `key` in `json`.

### null: Json.json ###
`Json.null`

### parse: string → (Json.json, string) result ###
`Json.parse str`

Takes a string and tries to parse out a JSON value.

### parseMany: string → (Json.json list, string) result ###
`Json.parseMany str`

Takes a string and tries to parse out zero or more JSON values.

### stringify: Json.json → string ###
`Json.stringify json`

Converts the JSON value `json` into its string representation.

### toBool: Json.json → bool option ###
`Json.toBool json`

Tries to convert `json` to a boolean value.

### toDouble: Json.json → Word64.word option ###
`Json.toDouble`

Tries to convert `json` to a double value.

### toInt: Json.json → int option ###
`Json.toInt`

Tries to convert `json` to an integer value.

### toList: Json.json → Json.json list option ###
`Json.toList`

Tries to convert `json` to a list of JSON values.

### toMap: Json.json → (string, Json.json) map option ###
`Json.toMap`

Tries to convert `json` to a map from strings to JSON values.

### toString: Json.json → string option ###
`Json.toString`

Tries to convert `json` to a string value.

## Parser ##

This file uses two type aliases: an `α stream` which is an `α list × int × int`
and a `(α, β) parser` which is `β stream → (α, string) result × β stream`.

Depends upon the files `./util/Misc.sml` and `./util/Extra.sml`.

### alphaNum: (char, char) parser ###
`Parser.alphaNum`

Parses an ASCII alphanumeric character.

### anyChar: (char, char) parser ###
`Parser.anyChar`

Parses any character.

### bind: (α, β) parser → (α → (γ, β) parser) → (γ, β) parser ###
`Parser.bind p funcp`

Runs parser `p`, and upon its success, passes the result to `funcp` to generate
the next parser to run.

### bindResult: (α → (β, string) result) → (α, γ) parser → (β, γ) parser ###
`Parser.bindResult func p`

Runs parser `p`, and upon its success, applies `func` to the result.

### char: char → (char, char) parser ###
`Parser.char chr`

Parses the character `chr`.

### choice: ((α, β) parser) list → (α, β) parser ###
`Parser.choice ps`

Runs a list of parsers `ps` one-by-one until either one succeeds or all the
parsers have failed. Once the first parser succeeds, this combinator returns 
the result from that success. Otherwise, the combinator fails.

### crlf: (char, char) parser ###
`Parser.crlf`

Parses a carriage return followed by a line feed, returning just a line feed
upon success.

### between: (α, β) parser → (γ, β) parser → (δ, β) parser → (δ, β) parser ###
`Parser.between openp closep p`

Parses `p` which sits between `openp` and `closep`, discarding the results of
the delimiters.

### count: int → (α, β) parser → (α list, β) parser ###
`Parser.count n p`

Runs the parser `p` exactly `n` times. If `n` is not positive, this combinator
succeeds without consuming any input.

### digit: (char, char) parser ###
`Parser.digit`

Parses an ASCII digit.

### eof: (unit, α) parser ###
`Parser.eof`

Parses the end of the stream. Useful as the final parser combinator.

### hexDigit: (char, char) parser ###
`Parser.hexDigit`

Parses a hexadecimal digit.

### label: α → (β, α) parser → (β, α) parser ###
`Parser.label errMsg p`

Runs parser `p` and upon an error returns `errMsg`.

### letter: (char, char) parser ###
`Parser.letter`

Parses an ASCII letter.

### lower: (char, char) parser ###
`Parser.lower`

Parses a lowercase ASCII letter.

### many: (α, β) parser → (α list, β) parser ###
`Parser.many p`

Runs the parser `p` zero or more times. This combinator always succeeds.

### many1: (α, β) parser → (α list, β) parser ###
`Parser.many1 p`

Runs the parser `p` one or more times.

### manyTill: (α, β) parser → (γ, β) parser → (α list, β) parser ###
`Parser.manyTill p stopp`

Runs the parser `p` repeatedly until `stopp` succeeds.

### map: (α → β) → (α, γ) parser → (β, γ) parser ###
`Parser.map f p`

Runs the parser `p` and applies the function `f` to a successful result.

### noneOf: char list → (char, char) parser ###
`Parser.noneOf chrs`

A parser that succeeds when the next character is not one in `chrs`.

### octalDigit: (char, char) parser ###
`Parser.octalDigit`

Parser for an octal digit.

### oneOf: char list → (char, char) parser ###
`Parser.oneOf chrs`

A parser that succeeds when the next character is in `chrs`.

### option: α → (α, β) parser → (α, β) result ###
`Parser.option value p`

Runs the parser `p` and returns `value` only if the parse fails.

### parse: (α, char) parser → string → (α, string) result ###
`Parser.parse p str`

Runs the parser `p` over the string `str`.

### return: α → (β, γ) parser → (α, γ) parser ###
`Parser.return value p`

Runs the parser `p` and upon success, returns the `value`.

### satisfy: (char → bool) → (char, char) parser ###
`Parser.satisfy pred`

Parses any character that satisfies `pred`.

### sepBy: (α, β) parser → (γ, β) parser → (α list, β) parser ###
`Parser.sepBy p sep`

Parsers zero or more occurrences of `p` which are separated by `sep`.

### seq: (α, β) parser → (γ, β) parser → (γ, β) parser  ###
`Parser.seq p1 p2`

Parsers `p1` followed by `p2`, discarding the result of `p1`.

### skipMany: (α, β) parser → (unit, β) parser ###
`Parser.skipMany p`

Skips zero or more occurrences of `p`.

### space: (char, char) parser ###
`Parser.space`

Parsers an ASCII whitespace.

### spaces: (unit, char) parser ###
`Parser.spaces`

Skips over zero or more occurrences of ASCII whitespace.

### string: string → (string, char) parser ###
`Parser.string str`

Parses a single instance of `str` in the character stream.

### try: (α, β) parser → (α, β) parser ###
`Parser.try p`

Tries to parse with `p` and backtracks on failure.

### upper: (char, char) parser ###
`Parser.upper`

Parse an ASCII uppercase character.

## Misc ##

Defines a datatype `result` in the top-level with two unary contructors: `Ok`
and `Err`.

#### undefined: unit → α ####
`undefined ()`

A convenient tool when trying to compile CakeML. Programmed to throw an error
whenever it is encountered.

#### when: bool → (unit → unit) → unit ####
`when b f`

If `b = True`, run `f ()`. Otherwise, return `()`.

#### whenSome: α option → (α → unit) → unit ####
`whenSome xo f`

If `xo = Some x`, run `f x`. Otherwise, return `()`.

#### whenOk: (α, β) result → (α → unit) → unit ####
`whenOk xr f`

If `xr = Ok x`, run `f x`. Otherwise, return `()`.

### FFI ###

Defines a type alias `ffi = string → byte_array → unit`.

#### bufferTooSmall: Word8.word ####
`FFI.bufferTooSmall`

Status constant like [`FFI.success`](#success-word8word8) and
[`FFI.failure`](#failure-word8word8).

#### call: (string → byte_array → α) → int → BString.bstring → BString.bstring ####
`FFI.call ffi outLen input`

Calls the FFI function `ffi` passing it the input byte string `input` and an
output byte string of length `outLen`.

#### callBool: (string → byte_array → α) → BString.bstring → bool ####
`FFI.callBool ffi input`

Calls the FFI function `ffi` which returns a boolean passing it the input byte
string `input`.

#### callOpt: (string → byte_array → α) → int → BString.bstring → BString.bstring option ####
`FFI.callOpt ffi outLen input`

Calls the FFI function `ffi` passing it the input byte string `input` and an
output byte string of length `outLen`. The first byte of the output to indicate
success or failure determining whether or not the value returned is a `Some` or
a `None` value.

#### callOptFlex: (string → byte_array → α) → int → BString.bstring → BString.bstring option ####
`FFI.callOptFlex ffi outLen input`

Calls the FFI function `ffi` passing it the input byte string `input` and an
output byte string of length `outLen`. The first byte of the output to indicate
success or failure determining whether or not the value returned is a `Some` or
a `None` value. If the first byte is neither success or failure, then the FFI
is called again but with `outLen` doubled.

#### success: Word8.word ####
`FFI.success`

Status code constant indicating success.

#### failure: Word8.word ####
`FFI.failure`

Status code constant indicating failure.

#### n2w2: int → BString.bstring ####
`FFI.n2w2`

#### nullSeparated: string list → BString.bstring ####
`FFI.nullSeparated`

Takes a list of strings, treats them as byte strings, and intersperses them with
null bytes.

### Result ###

Defines an exception `Exn` that takes no arguments.

#### app: (α → unit) → (α, β) result → unit ####
`Result.app f xr`

If `xr = Ok x`, then executes `f x`. Otherwise, just returns `()`.

#### appErr: (α → unit) → (β, α) result → unit ####
`Result.appErr g yr`

If `yr = Err y`, then executes `g y`. Otherwise, just returns `()`.

#### bind: (α, β) result → (α → (γ, β) result) → (γ, β) result ####
`Result.bind xr f`

If `xr = Ok x`, returns `f x`. Otherwise, `xr = Err y` and `Err y` is returned.

#### compare: (α → β → ordering) → (γ → δ → ordering) → (α, γ) result → (β, δ) result → ordering ####
`Result.compare okComp errComp xr yr`

Compares `xr` to `yr` using `okComp` when both are `Ok` values and `errComp`
when both are `Err` values. When `xr` is an `Ok` and `yr` is an `Err`, the
function returns `Less`. And it returns `Greater` when the roles are reversed.

#### getRes: (α, β) result → α → α ####
`Result.getRes xr default`

Returns `x` whenever `xr = Ok x`, and returns `default` otherwise.

#### equal: (α → β → bool) → (γ → δ → bool) → (α, γ) result → (β, δ) result → bool ####
`Result.equal okEq errEq xr yr`

Compares `xr` and `yr` using `okEq` when both are `Ok` values and `errEq` when
both are `Err` values.

#### err: α → (β, α) result ####
`Result.err y`

Returns `Err y`. This allows one to write simply `Result.err` instead of
`(fn x => Err x)`.

#### errValOf: (α, β) result → β ####
`Result.errValOf yr`

If `yr = Err y`, returns `y`. Otherwise, raises an exception.

#### isErr: (α, β) result → bool ####
`Result.isErr xr`

Returns true if and only if `xr` is an `Err` value.

#### isOk: (α, β) result → bool ####
`Result.isOk xr`

Returns true if and only if `xr` is an `Ok` value.

#### join: ((α, β) result, β) result → (α, β) result ####
`Result.join xrr`

Returns `Ok x` whenever `xrr = Ok (Ok x)`, and returns an `Err` value otherwise.

#### map: (α → β) → (α, γ) result → (β, γ) result ####
`Result.map f xr`

Returns `Ok (f x)` whenever `xr = Ok x`. Otherwise, it leaves `Err` values
alone.

#### mapErr: (α → β) → (γ, α) result → (γ, β) result ####
`Result.mapErr g yr`

Returns `Err (g y)` whenever `yr = Err y`. Otherwise, it leaves `Ok` values
alone.

#### ok: α → (α, β) result ####
`Result.ok x`

Returns `Ok x`. Allows one to simply write `Result.ok` instead of
`(fn x => Ok x)`.

#### okValOf: (α, β) result → α ####
`Result.okValOf`

If `xr = Ok x`, returns `x`. Otherwise raises an exception.

#### result: (α → β) → (γ → β) → (α, γ) result → β ####
`Result.result okFn errFn xr`

If `xr = Ok x`, then returns `okFn x`. Else `xr = Err y` and `errFn y` is
returned.

# System #

## Crypto ##
Defines an exception `Err` that takes a string. Uses the
[High Assurance Cryptographic Library (HACL*)](https://hacl-star.github.io/).
Private keys are set to be 32 bytes in length, public keys 64 bytes, symmetric
keys 32 bytes, signatures 64 bytes, and hashes 64 bytes.

Depends upon `./util/Misc.sml` and `./util/ByteString.sml`.

### decrypt: BString.bstring → BString.bstring → int → BString.bstring → BString.bstring ###
`Crypto.decrypt key nonce counter ciphertext`

Symmetric decryption using the Chacha20 cipher.

### encrypt: BString.bstring → BString.bstring → int → BString.bstring → BString.bstring ###
`Crypto.encrypt key nonce counter plaintext`

Symmetric encryption using the Chacha20 cipher.

### generateDHSecret: BString.bstring → BString.bstring → BString.bstring ###
`Crypto.generateDHSecret privateKey publicKey`

Generates a shared secret given a private key and a public key from different
key pairs. Useful for doing symmetric encryption when you have asymmetric keys
using the Curve25519 algorithm.Throws an `Err` exception if `privateKey` is not
of length 32 or `publicKey` is not length 64.

### generateEncryptionPublicKey: BString.bstring → BString.bstring ###
`Crypto.generateEncryptionPublicKey privateKey`

Generates the public encryption key from the private key using the Curve25519
algorithm. Throws an `Err` exception if `privateKey` is not of length 32.

### generateSignaturePublicKey: BString.bstring → BString.bstring ###
`Crypto.generateSignaturePublicKey privateKey`

Generates the public signing key from the private key for the Ed25519 signing
algorithm. Throws an `Err` exception if `privateKey` is not of length 32.

### hash: BString.bstring → BString.bstring ###
`Crypto.hash message`

Computes the SHA2-512 hash of the message.

### sigCheck: BString.bstring → BString.bstring → BString.bstring → bool ###
`Crypto.sigCheck publicKey signature message`

Checks the signature on the given message against the given public key using the
Ed25519 algorithm. Throws an `Err` exception if `publicKey` is not of length 64.

### signMsg: BString.bstring → BString.bstring → BString.bstring ###
`Crypto.signMsg privateKey message`

Signs the given message with the given private key using the Ed25519 algorithm.
Throws an `Err` exception if `privateKey` is not of length 32.


## Random ##

Defines a new datatype `rng` which holds the state of the random number
generator.

Depends upon `./util/Misc.sml`, `./util/ByteString.sml`, and
`./system/crypto/CryptoFFI.sml`.

### random: rng → int → BString.bstring ###
`Random.random randState len`

Generates a random byte string of length `len`.

### seed: BString.bstring → rng ###
`Random.seed bs`

Argument should be a length 32 byte string.

## Socket ##

Defines a new datatype `sockfd`, two exceptions `Err` which takes a string
and `InvalidFD` which takes no arguments.

### accept: Socket.sockfd → Socket.sockfd ###
`Socket.accept fd`

Throws `Err` if there is an error from calling accept.

### connect: string → int → Socket.sockfd ###
`Socket.connect host port`

Throws `Err` if there is an error from calling connect.

### close: Socket.sockfd → unit ###
`Socket.close fd`

Throws `InvalidFD` if the file descriptor is invalid.

### inputAll: Socket.sockfd → string ###
`Socket.inputAll fd`

Throws `InvalidFD` if the file descriptor ir invalid.

### listen: int → int → Socket.sockfd ###
`Socket.listen port queueLen`

Throws `Err` if there is an error from calling listening.

### output: Socket.sockfd → string → unit ###
`Socket.output fd str`

Throws `InvalidFD` if the file descriptor is invalid.

### showFd: Socket.sockfd → string ###
`Socket.showFd fd`

## Time ##

Depends upon `./util/Extra.sml` and `./util/ByteString.sml`.

#### timestamp: unit → int ####
`timestamp ()`

Returns the current timestamp in microseconds.

#### pacer: int → (α → β) → α → γ ####
`pacer period loop input`

#### waitUntil: int → unit ####
`waitUntil timestamp`

Wait until system timestamp is at least `timestamp`, timestamp is in
microseconds.

#### wait: int → unit ####
`wait period`

Wait for a `period` of time, and `period` is in microseconds.

### Cache ###

New datatype `(α, β) cache` is a reference to a mapping from `α` values to `β`
values which resets after a period of time.

#### lookup: (α, β) Cache.cache → α → β option ####
`Cache.lookup cache key`

Lookup `key` in `cache`.

#### new: int → (α, β) Cache.cache ####
`Cache.new period`

Create a new, empty cache which resets every `period`, where `period` is in
microseconds.

#### update: (α, β) Cache.cache → α × β → unit ####
`Cache.update cache (key, value)`

Updates `cache` to map `key` to `value`.

## Meas ##

Depends upon `./util/Misc.sml`, `./util/Extra.sml`, and `./util/ByteString.sml`.

#### hashFile: string → BString.bstring ####
`Meas.hashFile fileName`

#### hashRegion: string → string → string → BString.bstring ####
`Meas.hashRegion pid startHex endHex`

#### readDir: string → (string × Meas.entryType) list ####
`Meas.readDir dirName`

#### readDirNoDot: string → (string × Meas.entryType) list ####
`Meas.readDirNoDot dirName`

#### urand: int → BString.bstring ####
`Meas.urand len`
