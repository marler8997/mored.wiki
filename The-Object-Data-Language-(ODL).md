A language for representing objects (groups of name/value pairs) and lists. Designed to be concise and easy to read/write by humans and machines.

### Examples

Let's start with an example (taken from http://json.org/example)
```apacheconf
# Supports comments
menu {
    id "file",
    value "File",
    popup {
        menuitem [
            {value "New",   onclick "CreateNewDoc()"}
            {value "Open",  onclick "OpenDoc()"}
            {value "Close", onlick "CloseDov()"}
        ]
    }
}
```
ODL looks like JSON or SDL (See the comparison sections for differences).  One thing you may notice is ODL doesn't have as many delimiters, but we're just getting started.  ODL only requires delimiters where it will make the data ambiguous.  This means it requires delimiters around "objects" and "lists" but not to separate their fields/values.  So the commas in the previous example can actually be omitted.  Let's look at the exact same data written a little more concisely:
```apacheconf
# The exact same data
menu file {
    value File
    popup {
        menuitem [
            New CreateNewDoc();
            Open OpenDoc();
            Close CloseDoc();
        ]
    }
}
```
The first thing you'll notice is that the `id file` field now appears before the open curly brace with it's name `id` omitted.  Sometimes objects have special fields that don't need to be tagged with a name so ODL supports moving these fields outside the curly brace name/value section.  ODL also supports non-quoted strings so this second example has removed all the quotes to demonstrate this.  The next change was all the objects inside the `menuitem` list have moved all of their fields out of the name/value section and replaced the section with semi-colons.

Note that when an object is written with some of its fields moved out of the name/value section and their names omitted, it can be harder for a human to interpret the data.  If the ODL is meant to be maintained by humans (not just as a data format for machine serialization) then many times it makes sense to be a little more verbose for the sake of maintainability. ODL leaves this decision up to the developer but it is recommended that the developer take this into consideration.

ODL is also "whitespace insensitive" so the same data can also be written as:
```apacheconf
menu file{value File popup{menuitem[New CreateNewDoc();Open OpenDoc();Close CloseDoc();]}}
```


### Quick Tutorial

ODL is designed to represent objects (name-value pairs) and lists which are sequences of values, objects, or other lists. For this tutorial let's define a simple object to represent in our ODL.

```D
struct Person {
	string name;
	int birthYear;
	string favoriteColor;
	Person[] children;
}
```

Let's look at an example:

```D
    {name "Queen Elizabeth II"}
```

Even though this object is missing some fields the example is still valid because:
> Rule 1: All fields are optional by default.

If we indicated that any missing field was required we would get a nice error message saying that the object was missing that field.

The second thing you may notice are the "curly braces" around the object.  Every object surrounds its "named fields" with "curly braces" (we'll get to "NoName" fields in a minute). However, if an ODL file only represents a single object then the "curly braces" aren't necessary:
> Rule 2: The "root level" object may omit its curly braces.

```D
    // No need for the "curly braces" because this file only represents
    // one person and is therefore a root level object.
	name "Queen Elizabeth II"
	favoriteColor blue
```

If the file is representing a list of objects then there is no root-level object so the curly braces could not be omitted.  Note that even though the `favoriteColor` is a string like `name`, it's value has no quotes around it.
> Rule 3: A string can omit its quotes if it contains no whitespace and no control characters. (see grammar section for a list of control characters)

Now if the application knows that the file could have multiple `Person` objects it could look like this:

```D
    // File that represents multiple person objects
	// Note: the curly braces cannot be omitted now since
	//       the objects are no longer at "root-level"
	[
	    {name "Queen Elizabeth II"}
		{name "President George W. Bush"}
	]
```
	
The `'['` character is used to delimit the start/end of any `list`.  A list can be any native data type specific to the language that holds multiple elements.  However, like the rule for omitting the root-level curly braces, the "square brackets" of a root-level list can also be ommitted.

```D
// No need for the "square brackets" because the application
// knows that this ODL represents a list of Person objects
{name "Queen Elizabeth II"}
{name "President George W. Bush"}
```

Now let's look at something more complex, something with multiple levels of nesting.

```D
    name "Queen Elizabeth II"
	birthYear 1926
	children [
	    { name "Princess Anne" birthYear 1950 }
		{ name "Prince Andrew" birthYear 1960 children [
		    { name "Princess Eugenie of York" birthYear 1990 }
			{ name "Princess Beatrice of York" birthYear 1988 }
		]}
	]
```
	
That's great but some may think that the data is a little "verbose".  Let's modify our Person object now to let the parser know more about it.

```D
object Person {
	@(Required, NoName(0))
	string name;
	
	@(NoName(1))
	int age;
	
	string favoriteColor;
	
	@(NoName(2))
	Person[] children;
}
```

The `Required` annotation doesn't make the syntax shorter but it does tell the parser to throw a nice error message if it finds a person without a name.  However, the `NoName(n)` annotation will help make the data more concise.  It indicates that the field can appear before the objects "curly braces" without a name, and if it does will appear as the argument at index n.  Let's rewrite the same data now with our new `Person` object.

```D
    "Queen Elizabeth II" 1926 [
	    "Princess Anne" 1950;
		"Prince Andrew" 1960 [
		    "Princess Eugenie of York" 1990;
			"Princess Beatrice of York" 1988;
		]
	]
```

Notice that the objects now end with semi-colons.
> Rule 4: Any object that omits its curly brace section must end with a semi-colon. (Except the root level object of course)


Note: Even if a parameter has the `NoName(n)` attribute, it can still appear as a named field inside the "curly braces" section.

### Lists

When inside an object's name/value section, a list field of that object can either be represented using square brackets `[` and `]`, or you can annotate the list field with a `SingularName`.  Let's annotate the `children` field of the previously defined `Person` object with `@SingularName("child")`.  Then the following would be valid:
```D
name "Queen Elizabeth II"
birthYear 1926
child "Princess Anne" 1950;
child "Prince Andrew" 1960 {
    child "Princess Eugenie of York" 1990;
    child "Princess Beatrice of York" 1988;
}
```

### Dictionary/Hash Map/Associative Array or whatever you call it

For the sake of brevity we'll call this data structure a "map".
A map uses the same syntax as an object.

```D
// Key type is string, Value type is string
{
  apple fruit
  orange fruit
  celery veggie
}
// Key type is number, Value type is string
{
  0 TheFirst
  1 Second
  100 TheLast
}
```

### What ODL doesn't do

ODL tries not to do too much.  Instead of embedding application specific information in the ODL, this language takes the approach of leaving that information in the application and only using ODL for the data itself.  This is why ODL does not support namespaces.  It leaves the job of determining the context of a field name up to the application.  This approach seems to make more sense as application knows what context the ODL exists in anyway.

As of right now ODL does not support types.  This may change in the future but only for complex types.  The reason for this is so that if different organizations would like to share ODL files that contain complex literals such as date times, then instead of them having to agree upon a common format, they can use an already existing format.  However, maybe it would be better if ODL stayed out of trying to define common types and just left it up to the application and organizations to choose an already existing format.  I'll have to think about this and maybe add some common types later.

### ODL Compared with Json

ODL and JSON are both used to represent objects/lists.  ODL just uses a different syntax. Here are the differences

* ODL supports comments.
```
    JSON: <no support for comments>
    ODL: # A comment
         // Another comment
         /* A multiline
             comment
         */
```
* The name on an object's name/value pair needs no quotes (but could be inserted if desired), and the 'colon' after the name is omitted.
```
    JSON: { "name": <value> }
    ODL:  { name <value> }
```
* ODL supportes non-quoted strings.
```
    JSON: { "name": "Luke" }
    ODL:  { name Luke }
```
* The commas between elements of a list or name/value pairs of an object may be omitted.
```
    JSON: [1,2,3,4]
    ODL:  [1 2 3 4]
    JSON: {number:1234, string:"hello world"}
    ODL:  {number 1234 string "hello world"}
```
* A file does not have to represent a single object, but can represent a list of objects and the root level braces/brackets are optional.
```
    // A file representing one object
    JSON: { <name-value-pairs> }
    ODL:  <name-value-pairs>
	
    // A file with multiple objects
    JSON: { objects : [ { <name-value-pairs> }, { <name-value-pairs> } ] }
    ODL:  { <name-value-pairs> } { <name-value-pairs> }
```
* Depending on the object, some of it's name/value pairs can optionally be moved to outside of the "curly-brace" section.
```
    JSON: { name: "Jimmy", age: 32, namesOfPets: [ "Paddy", "Sparky" ] }
    ODL:  "Jimmy" 32 { namesOfPets ["Paddy" "Sparky"] }
          // or even more concise
          "Jimmy" 32 ["Paddy" "Sparky"];
```

###### ODL advanatages over JSON

1. Represents the same data with less characters
2. Supports comments
3. Easier to write (easier to read is probably more of an opinion)
4. No problems with the last comma in an object or list

###### JSON advantages of ODL

1. Already in use, and highly supported


### ODL Compared with XML

_fill in section later_

### ODL Compared with SDL

_fill in section later_

### Control Characters

Characters | Description
-----------|----------------------------------
{  and }   | Used to delimit an object's "named fields"
[  and ]   | Used to delimit a list
;          | Used to mark the end of an object without a curly braces section
,          | Used to optionally separate object fields or list elements
"  and '   | Used to denote double-quoted and single-quoted strings
\          | Used for escape sequences inside double quoted strings
#  and //  | Single line comments
/* and */  | Multiline comments
< and >    | These may or may not be control characters (depends on if the language supports XML-like objects)

Supports single-quoted and double-quoted strings.  You can put quotes around any name (even an object field's name) and they will get removed by the parser.  The quotes allow the user to specify fields with control characters or whitespace in them.  Any character can go inside a double-quoted string except an unescaped double quote.  Double-quoted strings also supports regular JSON escape sequences. Any character can go inside a single-quoted string except a single-quote.  To put a single-quote inside a single-quoted string use two-consecutive single-quotes.



### Grammar
Note: This format is NOT whitespace sensitive, even to newlines.

```
object ::= simple_value* ( ';' | '{' ( name value(','? name value)* )? '}')

list   ::= '[' (value( ','? value)*)? ']'

table  ::= '<' (name(','? name)*)? '>' list

simple_value ::= list | table | name

value ::= simple_value | object

name   ::= any_non_whitespace_or_control_character+ |
          '"' ( ( any_char_except_quote_or_backslash )* |
                  '\' (["\/bfnrt]|u FourHexDigits) ) '"'

control_character ::= '{' | '}' | '[' | ']' | '<' | '>' | ';' | ',' |
                      '"' | "'" | '\' | '#' | '/' | '*'
```	

##### object
![Object Grammar Rule](http://marler8997.github.io/images/object.png)
##### list
![Object Grammar Rule](http://marler8997.github.io/images/list.png)
##### table
![Object Grammar Rule](http://marler8997.github.io/images/table.png)
##### simple_value
![Object Grammar Rule](http://marler8997.github.io/images/simple_value.png)
##### value
![Object Grammar Rule](http://marler8997.github.io/images/value.png)
##### name
![Object Grammar Rule](http://marler8997.github.io/images/name.png)
##### control_character
![Object Grammar Rule](http://marler8997.github.io/images/control_character.png)



### Corner Cases and Odd Rules

If an object has another object as a field (not a list of objects), then that field cannot be a `NoName` field.  This is to prevent ambiguity from knowing if the open curly brace is the start of the `NoName` field's "named fields" or the object's own "named fields".

### Ideas

###### XML-Like tags for large objects
Maybe support `XML-like` tags so people can delimit large objects.  For example in Apache the virtual hosts could be an array of objects inside the big configuration object.  In those cases a big delimiter would make sense.
```D
<VirtualHost>
    ...
</VirtualHost>
```

###### Tabular Data (Lists of Objects)
Many times a user wants to represent a list of objects, or tabular data.  When this list is long, it seems like a waste to need to rewrite the same field names over and over.  ODL should support writing the field name order once and then allow the data to just list the field values in the same order.  This would look like writing a table's column header's once and then filling in the rows below.  I'll need to come up with a syntax for this. Here's some ideas:
```D
// Syntax 1
myobjects <name age> ["Jim" 32 "Jamie" 24]
// Syntax 2
myobjects <name age> "Jim" 32 "Jamie" 24;
```

###### Use `validateObject` callback in parser implementation.
There may be objects where the fields are not simply optional or required. For the more complex cases it may be best to provide a way for the application to pass a callback function that verifies the object has been created correctly.  This function should only be called after all previous validation has occurred. An example of a scenario where this may be necessary is when some fields are required as groups, meaning, field `a` is only required if field `b` exists.  Maybe these situations could be handled by creating `required groups`, but this may not cover all cases.  If it doesn't then passing a callback function will cover all cases and would not require the extra code to support `required groups`.

### Dub Package Files Example

```D
struct Dependency
{
    @(Required, NoName(0)) 
    string name;
    @(Required, NoName(1)) 
    string version;
    @(NoName(2)) 
    string path;
}
struct Configuration
{
    @(Required, NoName(0)) 
    string name;
	
    string targetType;
	
    // This type of option may not be necessary
    @(SingularName("version"))
    string[] versions;
}
struct PackageDescription {
    @(Required)
    string name	
    string description;
	
    @(SingularName("dependency"))
    Dependency[] dependencies;
	
    @(SingularName("configuration"))
    Configuration[] configurations;
}
```

Examples
```D
name my-package
description "A package for demonstration purposes"

// The following are all the same
dependency vibe-d  >=0.7.13;
dependency vibe-d {version >=0.7.13}
dependency {name vibe-d version >=0.7.13}

// The following are all the same
dependency sub-package  ~master ./sub-package;
dependency sub-package  ~master {path ./sub-package}
dependency sub-package  {version ~master path ./sub-package}
dependency {name sub-package  version ~master path ./sub-package}


dependencies [
    other-package >=1.0.0;
	another       ~master
]

configuration "console" {
	targetType executable
	version ConsoleApp
	version AnotherVersion
	versions [ YetAnotherVersion lastversion ]
	configuration "This not ambiguous because we are inside curly braces"
}
```

### Notes to Self

Note: in the parser implementation, to check if a field has already appeared use this technique.
  1. Find out the maximum number of fields in any object.
  2. Create a bitfield that can hold that number of bits.  This should be
     allocated on the stack and a reference to it should be passed to the other
	 functions...or the other functions should be nested functions that have access
	 to this bitfield.
  3. Every time a new object is started this bitfield is cleared.  Every field in every
     object will have a compile-time mapping to a bit that can be set in this field.
	 Note that this can be used to tell when a new object is started but also can be
	 used to find fields that shouldn't be duplicated.