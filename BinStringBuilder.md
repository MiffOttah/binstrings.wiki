`MiffTheFox.BinStringBuilder` is a class that allows the construction of a BinString of unspecified size. It uses a [memory stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.memorystream) as the backend to build up the binary data.

# Creating a builder

The `BinStringBuilder` class has two constructors. The one with no parameters will create a builder with an unspecified capacity. You can specify an initial capacity with the other. However, this capacity only affects the initial memory allocation. If more memory is needed, it will be allocated by the memory stream. 

# Writing to a builder

You can use the `Append` method to append bytes or BinStrings to the builder. The entire data to be written will be appended at the end of the buffer.

# Reading from a builder

You can use the `ToBinString` method to return the entire buffer as a [[BinString]].

You can use the `Length` property to see how many bytes of data have been written to the builder so far.

You can use the `ToString` method or use the `BinStringBuilder` in format strings, just like a standard BinString. For more information, see [the documentation of `BinString.ToString`](https://github.com/MiffOttah/binstrings/wiki/BinString#tostring).

