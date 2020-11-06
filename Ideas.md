This page is for long-running ideas. Feel free to add whatever you think could be interesting. Maybe features you would like to see implemented, fun projects that could be built using Physical Bits, cool experiments, I don't know...

Also, if you're interested in contributing some code to the project this would be a good place to look for inspiration.

***

### Extensible VM

This would allow users to add support for any additional hardware that I don't have by extending the firmware. I'm thinking something along the lines of Firmata, where you can either use a general purpose sketch or use it as a library. I'm not sure how to implement this, though, or which extensions points should be added. At the minimum, I think the users should be able to define their own primitives. It would require some language support so I would have to change the UziScript compiler. Some of that support is already there in the form of the `prim` keyword, but I have a feeling that it won't be enough...

### Support other HW (apart from Arduino)

I *think* this shouldn't be __too__ difficult but I don't know. I'm particularly interested in the NodeMCU platform.

### Language improvements

These are some ideas for how to improve the UziScript language. Some of these could also be useful for later optimizations.

1. __Constants__. The `const` keyword could be used to define constant values. These values could be inlined by the compiler in the appropriate places and that could probably save some memory.
2. __Array support__. I'm thinking static arrays shouldn't be too hard to add. Maybe they could be implemented as syntactic sugar on top of regular variables. I don't know.
3. __Struct support__. Something similar to the array might work for structs as well.
4. __Pointers?__ I'm not sure about this but it could be fun.
5. __Strings__. I'm worried about the impact of strings in the memory usage. Maybe I could just add a subset of the ASCII table? Or maybe use some sort of compression?
6. __HEX literals__. This could be useful for specifying bit fields.
7. __Private variables?__ Some variables could be marked as private so that they don't appear in the inspector panel. Although maybe this is useless and imported vars should be private by default.
