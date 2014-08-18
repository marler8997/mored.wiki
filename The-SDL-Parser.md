The `more.sdl` and `more.sdlreflection` modules provide support for parsing [SDL (Simple Desclarative Language)](http://sdl.ikayzo.org/display/SDL/Language+Guide).  This library was written with the following goals:

1. Robust and Stable.
 
  A robust library with a comprehensive set of unit tests.  Should be stable enough for any production level code.
2. Performace.

  With the comprehensive set of unit tests an extra level of care was taken to write a lightweight parser that performs lighting fast.
2. No unneeded dynamic memory.

  The parser doesn't allocate any unnecessary memory.  There are 2 places where it will allocate memory. The first is when the user requests the SDL strings to be duplicated.  The user will use this option when they plan on throwing away the original SDL, otherwise the parser will just use the original SDL memory and just save the sdl names/strings using slices into that memory.
  The second place the SDL parser will allocate memory is inside the value and attribute appender classes.  The parser must be able to hold a full tag (not including it's children) in memory so whatever tag has the largest number of values/attributes will determine how much memory the parser will end up allocating.

Parser Models
---
The `more` [SDL](http://sdl.ikayzo.org/display/SDL/Language+Guide) parser supports 2 parser models, the StAX model and the "compile-time" Reflection model.

Parser Type | Recommendation     | User Code Size | User Control
:-----------|:-------------------|:---------------|:-----------
Reflection  | Use if it can work |  Smallest       | Least Control
StAX        | Use if Reflection doesn't provide enough control | Largest        | Most Control

Note: If the developer needs fine grained control over some parts of the SDL and can use Reflection for other parts then a combination of Reflection and StAX can be used.

The Reflection Parser Model
---
```D
import more.sdl;
import more.sdlreflection;

struct MyObject {
    ...
}

void parseMyObject(ref MyObject myObject, char[] sdl) {
    parseSdlInto(myObject, sdl);
}
```

The StAX Parser Mode
---
_fill in this section later_


Memory
---
_fill in this section later_
