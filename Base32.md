`MiffTheFox.Base32` provides methods for encoding and decoding base32 binary data with a specified character set.

Unlike base 16 (hex) and base 64, there is no standard alphabet or ruleset for base 32. Therefore, each instance of this class allows the encoding and decoding rules to be customized.

# Usage

The class must first be instantiated before it can be used. You can adjust the encoding and decoding options (see below) to match your needs by changing the properties of the class.

Once you have a `Base32` object, then you can use the `GetString` method to encode a binary string to a text string, or the `GetBinString` method to decode a text string to a binary string.

# Options

## Character Set

The `CharacterSet` property refers to the alphabet used to encode and decode the data. This must be a text string of exactly 32 characters.

For ease of use, four common base 32 character sets are provided as constants.

| Constant | Description | Alphabet |
| -------- | ----------- | -------- |
| `Base32.CHARSET_RFC4648` | The character set defined by [RFC 4648](https://tools.ietf.org/html/rfc4648). | `ABCDEFGHIJKLMNOPQRSTUVWXYZ234567` |
| `Base32.CHARSET_ZBASE32` | The z-base-32 character set. | `ybndrfg8ejkmcpqxot1uwisza345h769` |
| `Base32.CHARSET_CROCKFORD` | The character set used in [Douglas Crockford's Base32](http://www.crockford.com/wrmg/base32.html). Note that this isn't a conforming implementatino of Crockford Base32, as decodes require the exact encoded character, no checksumming is used, and padding must be disabled elsewhere. | `0123456789ABCDEFGHJKMNPQRSTVWXYZ` |
| `Base32.CHARSET_BASE32HEX` | Triacontakaidecimal, also known as base32hex, is an extension of hexidecimal: the digits 0 through 9 and the capital letters A through V in order. | `0123456789ABCDEFGHIJKLMNOPQRSTUV` |

You can also provide this property in the constructor. If not specified, the default alphabet is `Base32.CHARSET_RFC4648`.

## Padding

The `Padding` property is a single `char` that gets appended to the end of the data enough times to provide a even multiple of eight characters as described in [RFC 4648](https://tools.ietf.org/html/rfc4648#section-6). By default, this is the RFC compliant `=` sign, but it can be any single character.

The `UsePadding` property is a boolean that determines whether or not the padding character is applied. By default, it is enabled.

## Case Sensitivity

The `IgnoreCase` property is a boolean that indicates whether or not case-insensitive comparison should be used for decoding base 32 strings. By default, it is enabled. For case sensitive decoding, set the property to false.

The `Culture` property controls which culture is used to perform a case-insensitive comparison. For more information on culture in .NET, see [the .NET documentation](https://docs.microsoft.com/en-us/dotnet/api/system.globalization.cultureinfo). If `IgnoreCase` is set to false, or a `CultureInfo` is specified for the `GetBinString` method, this property is ignored.
