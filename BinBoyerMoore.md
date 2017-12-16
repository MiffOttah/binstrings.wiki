`MiffTheFox.BinBoyerMoore` provides an implementation of the Boyer-Moore string search algorithm for BinStrings.

When the class is constructed, the needle is preprocessed and the preprocessed data is stored in memory.

Once instantiated, the algorithm can find the first occurrence given needle in haystack strings, returning the index if found or -1 if not. Call the `FindNeedleIn` method with the specified haystack.

For more information on the algorithm itself, see [Wikipedia](https://en.wikipedia.org/wiki/Boyer%E2%80%93Moore_string_search_algorithm).

