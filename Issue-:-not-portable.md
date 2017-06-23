Hey, it looks to me that this code isn't portable at all.

It's what... C99 ?

The array should be created on the heap to have a size unknown at compile time. What you're using here is a C99 add-on feature. And the way you call include file doesn't look like C++ at all.
