`MiffTheFox.BinString` is the primary class of this library. A BinString is an ordered series of eight-bit bytes, similar to the way a text string (`System.String`) is an ordered series of sixteen-bit characters. When working with binary (non-textual) data, a BinString provides easier manipulation then working directly on an array of `System.Byte`s.

# How to create a BinString

To create a BinString, you can use a constructor, a static creation method, or cast from an array of bytes.

To create an empty BinString, simply call the parameterless constructor. You can also just use the `BinString.Empty` property.

To create a BinString that's a single byte repeated *n* times, use the `BinString(int length, byte given)` constructor.

You can make a single-character BinString with thie constructor as well (just set length = 1), or you can cast a `System.Byte` to a BinString.

To create a BinString from a text string, use the `BinString.FromTextString` method. Please note that you'll have to specify an encoding (via a `System.Text.Encoding`) object-- BinStrings store binary data and not text!

To create a BinString from Base64 or hexidecimal encoding, use the `BinString.FromBase64String` or `BinString.FromBytes` methods, repectively. For Base32 encoding, see the [[Base32]] class.

Another overload of `BinString.FromBytes` lets you specify a BinString by passing each byte individually.

To create a BinString from URL or escaped encoding (such as produced by `BinString.ToUrlString` or `BinString.ToEscapedString`), use the static `BinString.FromUrlString` and `BinString.FromEscapedString` methods.

If you already have an array of bytes, you can just use the `BinString(byte[] data)` constructor, or just cast the array to a BinString. If you have some other type of `IEnumerable<byte>`, you'll have to convert it to an array; I recommend [using LINQ](https://docs.microsoft.com/en-us/dotnet/api/system.linq.enumerable.toarray).

The static `BinString.Join` method will combine a sequence of BinStrings into one. The optional `glue` parameter will be inserted between each part.

# How to get data out of a BinString

The easiest way is to do nothing: BinStrings implicitly cast to byte arrays, so you can just directly pass it to your favorite methods that expect a `byte[]`.

If you're manipulating the data yourself, you can access each byte in the BinString by index, or enumerate over it.

```c#
    var data = BinString.FromBytes(10, 20, 30, 40, 50);
    Console.WriteLine(data[2]); // 30

    int sum = 0;
    foreach (byte b in data) sum += b;
    Console.WriteLine(sum); // 150
```

The `Length` property indicates the length of the string. The `Count` property functions identically; it is required for `ICollection<byte>` support.

# How to compare BinStrings

BinStrings implement the `Equals` and `GetHashCode` methods, so those can be used to check two BinStrings for equality. There is an overload of `Equals` for comparing to another BinString as opposed to the default `System.Object`. A BinString won't equal any object that isn't itself a BinString.

Two BinStrings are equal if and only if they have the same length and each byte in each position is the same.

The `==` and `!=` operators can also be used to compare equality.

Like text strings, BinStrings can be compared relatively. You can do this with the `CompareTo` method or the `<`, `>`, `<=`, and `>=` operators. Since the `BinString` class implements `IComparable`, you can have other code sort it generically.

The `GetHashCode` function computes a [FNV-1a hash](https://en.wikipedia.org/wiki/Fowler–Noll–Vo_hash_function) of the BinString's binary data and returns the lower 32 bits as an integer. This hash is designed to be quick, not cryptographically secure. If you want a cryptographically secure hash, check out [.NET's standard cryptography functions](https://docs.microsoft.com/en-us/dotnet/api/system.security.cryptography).

The static `IsNullOrEmpty` function operates similarly to the text string function: it will return true if the parameter is null or an empty (zero-length) BinString, and false otherwise.

# ToString

You can create various text representations of a BinString using the `ToString` method. BinStrings are `IFormattable`, so you can use them in [Interpolated Strings](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interpolated-strings) or `String.Format`.

| Format String | Description | Example | Also provided by |
| ------------- | ----------- | ------- | ---------------- |
| `x` or `X`    | Hexadecimal encoding. Each byte is written as two characters of hex. If the format string is followed by a string, that string will be used as separator. Otherwise, there will be no separator. A capital X produces uppercase hex, and a lowercase x produces lowercase. | `546573740d0a` | *(n/a)* |
| `s` or `S`    | Same as `x`, except the separator is a space. Since format strings cannot end in spaces, this can be used to produce space-separated hex. | `54 65 73 74 0d 0a` | *(n/a)* |
| `u` or `U`    | URL encoding. All bytes from 0x21 to 0x7e, except 0x2b (ASCII `%`) are repersented by their ASCII characters. All other bytes are repersented with a `%`, followed by two hexidecimal characters. This is similar to the URL encoding specified by [RFC 1738](https://tools.ietf.org/html/rfc1738). | `Test%0d%0a` | `ToUrlString` |
| `e` or `E`    | Backslash encoding. All bytes from 0x21 to 0x7e, except 0x5c, 0x22, and 0x27 (ASCII `\\`, `"` and `'`) are repersented by their ASCII characters. 0x5c, is repersented by two backslashes (`\\\\`). All other bytes are repersented with a `\\x`, followed by two hexidecimal characters.  | `Test\x0d\x0a` | `ToEscapedString` |
| `q` or `Q`    | Quoted-Printable encoding. | `Test=0d=0a` | `ToQuotedPrintableString` |
| `64`          | Base64 encoding. | `VGVzdA0K` | `ToBase64String` |
| `85`          | ASCII-85 encoding. | `<~<+U,m%13~>` | `ToAscii85String` |

Passing the general format string (`g` or `G`), no format string, null, or an empty string will default to `x`.

There is also an overload of `ToString` for creating text strings from binary strings via a character encoding.

```c#
var source = "Hello, world!";
var bin = BinString.FromTextString(source, Encoding.UTF8);
Assert.AreEqual(source, bin.ToString(Encoding.UTF8));
```

# Advanced String Conversion

The `ToUrlString` and `ToEscapedString` methods will provide the same functionality as the `u` and `e` format strings.

The `ToAscii85String` function will encode the BinString using [Ascii85 (Base85)](https://en.wikipedia.org/wiki/Ascii85). The `lineLength` parameter will indicate how many characters per line. If a negative argument is passed, there will be no linebreaks inserted.

The `FromAscii85String` will decode Ascii85 text into a BinString.

The `ToQuotedPrintableString` function will encode the BinString using [Quoted-Printable encoding](https://en.wikipedia.org/wiki/Quoted-printable). You can control the formatting options via the `QuotedPrintableFormattingOptions` enumeration, providing any combination of options.

* `QuotedPrintableFormattingOptions.LowerCaseHex` - If specified, hexadecimal numbers will be in lower case. If omitted, hexadecimal numbers will be in upper case.
* `QuotedPrintableFormattingOptions.KeepNewlines` - If specified, any byte sequence that maps to a newline will be preserved in the output string. If omitted, those sequences will be encoded.
* `QuotedPrintableFormattingOptions.DontEnforceLineLengthLimit` - If specified, the output will only contain newlines as speciifed by the KeepNewLines flag. If omitted, newlines will be added to keep the total length of each line under 76 characters, as specified by MIME.

The `Uuencode` method can be used to create a UNIX uuencode file with the contents of the binary string, whereas the `Uudecode` method can parse these files. The encoder requires providing a filename to be encoded, as well as an optional set of UNIX permissions. The decoder in this library ignores these points of data.

# BinString Operations

Like `System.String`, the operations on a BinString don't mutate the original, but instead return a new BinString.

BinStrings support the addition operator (`+`) for concatenation. You can concatenate two BinStrings, or a BinString and a byte.

```c#
var foo = BinString.FromBytes(1, 2, 3);
var bar = BinString.FromBytes(4, 5, 6);
Assert.AreEqual(BinString.FromBytes(1, 2, 3, 4, 5, 6), foo + bar);
```

You can repeat a BinString a specified number of times by using the `Repeat` method or the `*` operator.

```c#
var shortStr = BinString.FromTextString("Test", Encoding.ASCII);
var repeated = shortStr * 4;
Assert.AreEqual("TestTestTestTest", repeated.ToString(Encoding.ASCII));
```

Many of the BinString operations mimic those for text strings. You can use the `Insert` method to insert another byte or BinString at a specified index. You can use `PadLeft` and `PadRight` to pad the string to a specified length. You can use `Substring` or `Remove` to take only part of the string. The `Trim`, `TrimLeft`, and `TrimRight` methods will let you trim padding from the string.

# Searching a BinString

BinStrings are easily searchable for certain bytes or byte sequences.

The easiest way to search a BinString is with the `IndexOf` method. If it finds the parameter in the string, it will return the index, otherwise it returns `-1`. This method uses a naive iteration for the single-byte version and the [Boyer-Moore algorithm](https://en.wikipedia.org/wiki/Boyer%E2%80%93Moore_string_search_algorithm) for finding substrings.

If you have to repeatedly search for a specific substring in BinStrings, then it is recommended to use the [[BinBoyerMoore]] class to take advantage of the Boyer-Moore algorithm's preprocessing.

You can use either the static or instance `Replace` methods to replace a substring with another. The needle and replacement substrings do not have to be the same length.

The `Split` method will split up a BinString on a specified needle, like the identically named text string method.

# Converting BinStrings to and from numeric types

BinStrings of an apporopriate length can be converted to standard .NET integer types (and vice versa). By passing the appropriate value of the `MiffTheFox.IntegerEndianess` enumeration, the endianess (order) can be specified, unlike with `System.BitConverter`.

The following methods can be used for conversion this way. Each "To" method is an instance method on the BinString, and takes a single optional `IntegerEndianess` parameter. Each "From" method is a static mehod on the BinString type, and takes two parameters: the number to be converted into a BinString and, optionally, the endianess. If the endianess is not specified, it defaults to `IntegerEndianess.Native`.

| Numeric type | C# name | VB.NET name | BinString form length | Convert To | Convert From |
| ------------ | ------- | ----------- | --------------------- | ---------- | ------------ |
| `System.Int16` | `short` | `Short` | 2 | `BinString.ToInt16` | `BinString.FromInt16` |
| `System.UInt16` | `ushort` | `UShort` | 2 | `BinString.ToUInt16` | `BinString.FromUInt16` |
| `System.Int32` | `int` | `Integer` | 4 | `BinString.ToInt32` | `BinString.FromInt32` |
| `System.UInt32` | `uint` | `UInteger` | 4 | `BinString.ToUInt32` | `BinString.FromUInt32` |
| `System.Int64` | `long` | `Long` | 8 | `BinString.ToInt64` | `BinString.FromInt64` |
| `System.UInt64` | `ulong` | `ULong` | 8 | `BinString.ToUInt64` | `BinString.FromUInt64` |

The `IntegerEndianess` enumeration supports the following values.

| Value | Description |
| ----- | ----------- |
| `Native` | The native endianess used by the platform. |
| `BigEndian` | Big-endian, with the most significant byte first and the least significant byte last. |
| `LittleEndian` | Little-endian, with the least significant byte first and the most significant byte last. |

BinStrings can be also converted to standard numeric types using the various `IConvertable` methods or the `System.Convert` class. This interprets the binary data as a 8, 16, 32, or 64 bit integer or a 32 or 64 bit floating point via the `System.BitConverter` class. Therefore, it is affected by the endianness of the system. See the [BitConverter docs](https://docs.microsoft.com/en-us/dotnet/api/system.bitconverter) for more information.

The BinString must have either the correct number of bytes or be empty to be converted. (Empty BinStrings will be converted to 0.) All other lengths will result in an `System.OverflowException` being thrown.

Numerics can be converted to BinStrings with [[extension methods|BinStringExtensionMethods]].
