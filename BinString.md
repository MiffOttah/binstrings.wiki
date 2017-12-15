`MiffTheFox.BinString` is the primary class of this library. A BinString is an ordered series of eight-bit bytes, similar to the way a text string (`System.String`) is an ordered series of sixteen-bit characters. When working with binary (non-textual) data, a BinString provides easier manipulation then working directly on an array of byte[].

# Constructors

    new BinString()

Creates a new BinString with a length of zero.

    new BinString(byte[] data)

Creates a new BinString with the specified data.

    new BinString(int length)

Creates a new BinString consisting of `length` bytes of 0x00.

    new BinString(int length, byte given)

Creates a new BinString consisting of `length` bytes of the `given` byte.
