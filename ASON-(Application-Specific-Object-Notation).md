ASON is an extension of [JSON](http://json.org). Both formats are used to represent objects (groups of name/value pairs) and lists.  Both are also designed to be concise and easy to read/write by humans and machines.

ASON is a superset of JSON so every JSON file is also a valid ASON file.  ASON supports the following extra features:

1. Comments (single-line comments: `#` and `//`, multi-line comments:`/*` `*/`)
2. Non-Quoted strings and Single-Quoted strings
3. Optional colon/comma delimiters
4. An ASON file can be an object or a list
5. A root level ASON object can omit it's braces, and a root level ASON list can omit it's square brackets
6. Singular Name Elements (explained later)
7. Nameless Object Fields (explained later)
8. Tables (a concise way for representing a list of objects)

### ASON advanatages over JSON

1. Represents the same data with less characters
2. Supports comments
3. Easier to write (easier to read is probably more of an opinion)
4. No problems with the last comma in an object or list

### Examples

Here's an example taken from [http://json.org/example](http://json.org/example):
```json
{"menu": {
  "id": "file",
  "value": "File",
  "popup": {
    "menuitem": [
      {"value": "New", "onclick": "CreateNewDoc()"},
      {"value": "Open", "onclick": "OpenDoc()"},
      {"value": "Close", "onclick": "CloseDoc()"}
    ]
  }
}}
```
This JSON data is also valid ASON.  Let's use extra features 1 through 5 (see above) to make this data a little more concise:
```apacheconf
menu {
  id file
  value File
  popup {
    menuitem [
      {value New, onclick "CreateNewDoc()"}
      {value Open, onclick "OpenDoc()"}
      {value Close, onclick "CloseDoc()"}
      // {value Refresh, onlick "RefreshDoc()"} might add later
    ]
  }
}
```
ASON only requires delimiters that prevent ambiguity.  It requires `{curly braces}` around objects and `[square brackets]` around lists but does not require colons/commas to separate their fields/values.  Like JSON, ASON maintains an insensitivity to whitespace.  Also, note that the commas between the fields in the `menuitem` objects are optional, but were included because "one-line" objects can be hard to read without any delimiters.

#### Singular Name Elements

When inside an object's name/value section, a list field of that object can be represented using square brackets `[` and `]`, or each element can be listed separately using the `SingularName` of that list field.  Let's use the following object to see an example:
```D
object Person {
    string name;
    int age;
    @SingularName("child")
    Person[] children;
}
```
Then the same data could be written using the square brackets:
```D
name "Queen Elizabeth II"
birthYear 1926
children [
    {name "Princess Anne" birthYear 1950}
    {name "Prince Andrew" birthYear 1960
        children [
            {name "Princess Eugenie of York" birthYear 1990}
            {name "Princess Beatrice of York" birthYear 1988}
        ]
    }
]
```
or using the SingularName:
```D
name "Queen Elizabeth II"
birthYear 1926
child {name "Princess Anne" birthYear 1950}
child {name "Prince Andrew" 1960
    child {name "Princess Eugenie of York" birthYear 1990}
    child {name "Princess Beatrice of York" birthYear 1988}
}
```
#### Nameless Object Fields

In some situations there are special fields in a object that don't need to be named.  These special fields can optionally appear before the curly-brace section of an object without their field name and become "nameless".  Here's an example:
```D
// object Person { string name; int age; string occupation;
//                 Person[] children;}
// Assume that name/age/occupation are nameless fields in that order

// The following are all the same
"Jim" 42 "Banker";
"Jim" {age 42 occupation "Banker"}
{name "Jim" age 42 occupation "Banker"}
```

The first representation of `"Jim"` had no curly brace section because all of it's fields were written as nameless.  Instead of a curly-brace section, it used a semi-colon to mark the end of the object.
> In a list of objects, every object must have a curly-brace section, unless it is ended with a semi-colon or is the last object in the list.

ASON does allow objects that don't appear in a list to omit their ending semi-colon as long as all their nameless fields have been specified.  However, in some cases it still makes sense to use the semi-colon for clarity, this is up to the developers discretion. Let's assume that the `children` field has a singular name of `child` and see some examples:

```D
name "Jim"
age 42
occupation "Banker"
child "Barbara" 19 "Student" // no need for the semi-colon because "Barbara"
                             // is not in a list and all her nameless fields
                             // have been included.
child "Joe" 16 null          // "Joe" also doesn't need a semi-colon because
                             // null still counts as a nameless field.
child "Sally";               // "Sally" needs a semi-colon because she's
                             // missing some nameless fields.
children [
    "Arthur" 24 "Fireman";   // Needs the semi-colon because "Arthur" is
                             // inside a list.
    {name "Oliver"}          // Demonstrates why list objects must have a
                             // semi-colon. If "Arthur" did not have a
                             // semi-colon, then this curly brace would be
                             // the start of "Arthur"'s curly-brace section
                             // instead of another child object.
    "Edgar"                  // Doesn't require a semi-colon because it
                             // is the last object in the list, but it is
                             // still recommended to include it anyway for
                             // consistency and in case the order is
                             // changed. This optional semi-colon is more
                             // useful for one-line object lists.
]
```

Keep in mind that the purpose of the optional semi-colon is for convenience.  If knowing when to end an object with a semi-colon is confusing/inconvenient, then just make sure every object ends with a curly-brace or a semi-colon.

Note: When an application indicates to the parser that a field is nameless, it is now required by default.  The application must explicitly tell the parser if a nameless field is optional.  This is because when nameless fields are optional, some objects will require a semi-colon and some will not.  It is better if a particular ASON object either requires all objects to have a semi-colon, or none of them.

> Warning: Take special care when deciding if a field is special enough to be written as nameless.  In some cases Nameless fields are harder for a human to interpret.  If the ASON you are writing is meant to be maintained by humans then keep in mind that a little more verbosity is ok if it means the data is easier to understand. However, every case is unique so ASON leaves this decision up to the developer to determine for their own application.

For the sake of demonstration, let's take this concept to the extreme.  Let's rewrite the original example assuming that every object field is special enough to become a nameless field.
```apacheconf
menu file File {
  popup [
    New "CreateNewDoc()"
    Open "OpenDoc()"
    Close "CloseDoc()"
  ]
}
```
Notice that the `popup` field isn't nameless.  This is because the popup field is itself an object, and ASON disallows child objects from becoming nameless to prevent ambiguity of the first open brace.  If a child object was nameless, the open brace could belong to the object or its child.

This example looks much different than the original JSON, however, remember that this is an extreme example.  If this was a real data structure, it likely wouldn't make sense to write any of the fields as nameless. However, making all the fields nameless has compressed the data a fair amount, and does especially well with long list of objects (Or a table could be used, see below).  Additionally, since ASON is whitespace insensitive, the data in its smallest form would be:
```apacheconf
menu file File{popup[New:CreateNewDoc(),Open:OpenDoc(),Close:CloseDoc]}
```

#### Quoted Strings

Both single and double quoted strings allow a user to write a single value that contains whitespace or control characters.  Double quoted strings support common escape sequences like JSON, and single quoted strings support any character between them (including newlines) and 2 escape sequences: `\\` and `\'`.

#### Tables

When representing an array of objects it can be cumbersome to rewrite the field names over and over.  Nameless fields could be used but can result in ASON that is hard to read.  Instead, a table could be used. Here's an example:
```D
// List of objects
[
{FirstName:"Jim"   ,LastName:"White" ,Occupation:"Banker" ,Age:28},
{FirstName:"Lisa"  ,LastName:"Miller",Occupation:"Cashier",Age:42},
{FirstName:"Bob"   ,LastName:"Jones" ,Occupation:"Manager",Age:35},
{FirstName:"Ashley",LastName:"Brown" ,Occupation:"Teacher",Age:32}
]
// Rewritten using the table syntax
<FirstName LastName Occupation Age> [
 "Jim"     "White"  "Banker"   28
 "Lisa"    "Miller" "Cashier"  42
 "Bob"     "Jones"  "Manager"  35
 "Ashley"  "Brown"  "Teacher"  32
]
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

### What ASON doesn't do

As of right now, ASON does not support special types.  This may change in the future but only for complex types.  The reason for this is so that if different organizations would like to share ASON files that contain complex literals such as date times, then instead of them having to agree upon a common format, they can use an already existing format.  However, maybe it would be better if ASON didn't try to define its own common types and just left it up to the application and organizations to choose an already existing format.  I'll have to think about this.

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
< and >    | Used for tables
=          | Not currently used but is reserved as a control character anyway

### Grammar
Note: This format is NOT whitespace sensitive, even to newlines.

```
ason ::= '{'? name_values '}'? | '['? (value ','?)* ']'?

object ::= (simple_value ','?)* ( ';' | '{' name_values '}' )

name_values ::= ( string ':'? value ','?)*

list   ::= '[' (value ','?)* ']'

table  ::= '<' (string ','?)* '>' list

simple_value ::= list | table | string

value ::= simple_value | object

string   ::= any_non_whitespace_or_control_character+ |
           "'" ( any_char_except_single_quote_or_backslash |
		         '\' ['\] )* "'" |
          '"' ( ( any_char_except_quote_or_backslash )* |
                  '\' (["\/bfnrt]|u FourHexDigits) ) '"'

control_character ::= '{' | '}' | '[' | ']' | '<' | '>' | ';' | ',' |
                      '"' | "'" | '\' | '#' | '/' | '*'
```	

##### ason
![Object Grammar Rule](http://marler8997.github.io/images/ason.png)
##### object
![Object Grammar Rule](http://marler8997.github.io/images/object.png)
##### name_values
![Object Grammar Rule](http://marler8997.github.io/images/name_values.png)
##### list
![Object Grammar Rule](http://marler8997.github.io/images/list.png)
##### table
![Object Grammar Rule](http://marler8997.github.io/images/table.png)
##### simple_value
![Object Grammar Rule](http://marler8997.github.io/images/simple_value.png)
##### value
![Object Grammar Rule](http://marler8997.github.io/images/value.png)
##### string
![Object Grammar Rule](http://marler8997.github.io/images/string.png)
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
###### Use `validateObject` callback in parser implementation.
There may be objects where the fields are not simply optional or required. For the more complex cases it may be best to provide a way for the application to pass a callback function that verifies the object has been created correctly.  This function should only be called after all previous validation has occurred. An example of a scenario where this may be necessary is when some fields are required as groups, meaning, field `a` is only required if field `b` exists.  Maybe these situations could be handled by creating `required groups`, but this may not cover all cases.  If it doesn't then passing a callback function will cover all cases and would not require the extra code to support `required groups`.

### Dub Package File Example
```D
name "my-package"
description "A package for demonstration purposes"

dependency "vibe-d"       {version ">=0.7.13"}
dependency "sub-package"  {version "~master" path "./sub-package"}

// command line version
configuration "console" {
    targetType "executable"
    versions ["ConsoleApp"]
    lib-windows ["gdi32" "user32"]
}

// Win32 based GUI version
configuration "gui" {
    targetType "executable"
    versions ["UseWinMain"]
    lib-windows ["gdi32" "user32"]    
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

#### How to handle a list of objects with no curly brace section

There is a special case where an ambiguity can occur in a list of objects.  If an object decides to omit its curly brace section, and the next item starts with a curly brace, then the parser does not know if that curly brace belongs to the previous object or the next object.  Here's some ways to fix this:

Idea 1. In a list of objects, an object with no curly brace section must use a comma
  * If the parser sees the object has ended and sees no curly brace or comma (or `]`), then it can throw an error saying that it should use a comma to prevent ambiguity.

Idea 2. If any object in the list has any nameless fields, then every object must have at least 1 nameless field.  This solves the ambiguity because when every object has at least one nameless field, if a curly brace is encountered then it belongs to the current object whose nameless fields were just written.
  * The parser can implement this by checking the first object in the list.  If it has any nameless fields, then every object in the list must have at least 1 nameless fields, it it doesn't have any, then every object must have no nameless fields.

#### Note
Need to remove the comma from the nameless values to allow objects with no curly brace section to be ended with commas, or use semi-colons instead.