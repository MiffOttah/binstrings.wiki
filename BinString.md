`MiffTheFox.BinString` is the primary class of this library. A BinString is an ordered series of eight-bit bytes, similar to the way a text string (`System.String`) is an ordered series of sixteen-bit characters. When working with binary (non-textual) data, a BinString provides easier manipulation then working directly on an array of `System.Byte`s.

# How to create a BinString

To create a BinString, you can use a constructor, a static creation method, or cast from an array of bytes.

To create an empty BinString, simply call the parameterless constructor. You can also just use the `BinString.Empty` property.

To create a BinString that's a single byte repeated *n* times, use the `BinString(int length, byte given)` constructor.

You can make a single-character BinString with thie constructor as well (just set length = 1), or you can cast a `System.Byte` to a BinString.

To create a BinString from a text string, use the `BinString.FromTextString` method. Please note that you'll have to specify an encoding (via a `System.Text.Encoding`) object-- BinStrings store binary data and not text!

To create a BinString from Base64 or hexidecimal encoding, use the `BinString.FromBase64String` or `BinString.FromBytes` methods, repectively. For Base32 encoding, see the [[Base32]] class.

Another overload of `BinString.FromBytes` lets you specify a BinString by passing each byte individually.

Lastly, if you already have an array of bytes, you can just use the `BinString(byte[] data)` constructor, or just cast the array to a BinString. If you have some other type of `IEnumerable<byte>`, you'll have to convert it to an array; I recommend [using LINQ](https://docs.microsoft.com/en-us/dotnet/api/system.linq.enumerable.toarray).

# How to get data out of a BinString

The easiest way is to do nothing: BinStrings implicitly cast to byte arrays, so you can just directly pass it to your favorite `byte[]` methods.

If you're manipulating the data yourself, you can access each byte in the BinString by index, or enumerate over it.

```c#
    var data = BinString.FromBytes(10, 20, 30, 40, 50);
    Console.WriteLine(data[2]); // 30

    int sum = 0;
    foreach (byte b in data) sum += b;
    Console.WriteLine(sum); // 150
```

# How to compare BinStrings

BinStrings implement the `Equals` and `GetHashCode` methods, so those can be used to check two BinStrings for equality. There is an overload of `Equals` for comparing to another BinString as opposed to the default `System.Object`. A BinString won't equal any object that isn't itself a BinString.

Two BinStrings are equal if and only if they have the same length and each byte in each position is the same.

The `==` and `!=` operators can also be used to compare equality.

Like text strings, BinStrings can be compared relatively. You can do this with the `CompareTo` method or the `<`, `>`, `<=`, and `>=` operators. Since the `BinString` class implements `IComparable`, you can have other code sort it generically.

The `GetHashCode` function computes a [FNV-1a hash](https://en.wikipedia.org/wiki/Fowler–Noll–Vo_hash_function) of the BinString's binary data and returns the lower 32 bits as an integer. This hash is designed to be quick, not cryptographically secure. If you want a cryptographically secure hash, check out [.NET's standard cryptography functions](https://docs.microsoft.com/en-us/dotnet/api/system.security.cryptography).

# ToString

You can create various text representations of a BinString using the `ToString` method. BinStrings are `IFormattable`, so you can use them in [Interpolated Strings](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interpolated-strings) or `String.Format`.

| Format String | Description | Example |
| ------------- | ----------- | ------- |
| `x` or `X`    | Hexadecimal encoding. Each byte is written as two characters of hex. If the format string is followed by a string, that string will be used as separator. Otherwise, there will be no separator. A capital X produces uppercase hex, and a lowercase x produces lowercase. | `546573740d0a` |
| `s` or `S`    | Same as `x`, except the separator is a space. Since format strings cannot end in spaces, this can be used to produce space-separated hex. | `54 65 73 74 0d 0a` |
| `u` or `U`    | URL encoding. All bytes from 0x21 to 0x7e, except 0x2b (ASCII `%`) are repersented by their ASCII characters. All other bytes are repersented with a `%`, followed by two hexidecimal characters. This is similar to the URL encoding specified by [RFC 1738](https://tools.ietf.org/html/rfc1738). | `Test%0d%0a`
| `e` or `E`    | Backslash encoding. All bytes from 0x21 to 0x7e, except 0x5c, 0x22, and 0x27 (ASCII `\\`, `"` and `'`) are repersented by their ASCII characters. 0x5c, is repersented by two backslashes (`\\\\`). All other bytes are repersented with a `\\x`, followed by two hexidecimal characters.  | `Test\x0d\x0a` |
| `64`          | Base64 encoding. | `VGVzdA0K` |



