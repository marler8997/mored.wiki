ASON is an extension of [JSON](http://json.org). Both formats are used to represent objects (groups of name/value pairs) and lists.  Both are also designed to be concise and easy to read/write by humans and machines.

ASON is a superset of JSON so every JSON file is also a valid ASON file.  ASON supports the following extra features:

1. Comments
2. Non-Quoted strings
3. Optional commas
4. Trailing commas
5. Optional root level curly-braces
6. Multiple root level objects in a file
7. A syntax to write list elements individually
8. A syntax to write a list of common objects more concisely (called Tables)

### ASON vs JSON

JSON is great if you need a simple format for serializing data structures.  It falls short when it's used for dynamic content that is maintained by humans.  The lack of support for comments makes this use-case unnecessarily difficult.  It's  also very strict and a bit verbose with things like requiring keys to be quoted and not allowing trailing commas.  ASON attempts to remedy these problems, making it ideal for these types of use-cases.

### Examples

Here's an example json file taken from [http://json.org/example](http://json.org/example):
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
menu : {
  id: file
  value: File
  popup: {
    menuitem: [
      {value: New, onclick:"CreateNewDoc()"}
      {value: Open, onclick:"OpenDoc()"}
      {value: Close, onclick:"CloseDoc()"}
      // {value Refresh, onlick "RefreshDoc()"} might add later
    ]
  }
}
```
Like JSON, ASON uses `{curly braces}` around objects and `[square brackets]` around lists but does not require commas to separate their values.  It also maintains an insensitivity to whitespace.  Also, note that the commas between the fields in the `menuitem` objects are optional, but were included because "one-line" objects can be hard to read without any delimiters.

#### Strings

Since ASON supports non-quoted strings, it has no need to specify a syntax for numbers.  If an invalid number is used, the parser will throw an exception when it becomes aware that the field is supposed to be a number.  If the application passes this information to the parser, this will be done immediately, otherwise, it will be done when then application queries some data structure representation of the ASON for the number.

Both single and double quoted strings allow a user to write a single value that contains whitespace or control characters.  Double quoted strings support common escape sequences like JSON, and single quoted strings support any character between them (including newlines) and 2 escape sequences: `\\` and `\'`.

#### A syntax to write list elements individually

The reason for this feature is to provide a mechanism to alleviate excessive indentation.  Lists are normally denoted using the square brackets `[` `]`.  However, if the list is a value of an object you can use the `+` character to indicate you want to include an element in that list.  So the following can be represented in the traditional syntax:
```
{
  shapes:[
    circle
    square
    rectangle
  ]
}
```
or using the new syntax:
```
{
  shapes + circle
  shapes + square
  shapes + rectangle
}
```
You can also use both
```
{
  shapes : [circle, square]
  shapes + rectangle
}
```
even in the wrong order
```
{
  shapes + rectangle
  shapes : [circle, square]
}
```
It's not highly recommended to use both, because using the traditional syntax more then once results in overriding the key with the new values.
```
{
  shapes + rectangle
  shapes : [circle, square] // shapes is [rectagle, circle, square]
  shapes + triangle         // shapes is [rectagle, circle, square, triangle]
  shapes : [octagon]        // shapes is [octagon]
  shapes + [pentagon]       // shapes is [octagon, pentagon]
}
```

#### Tables

A table is a an array of common objects.  Such an array can be represented like this
```D
// List of objects
[
{FirstName:"Jim"   ,LastName:"White" ,Occupation:"Banker" ,Age:28},
{FirstName:"Lisa"  ,LastName:"Miller",Occupation:"Cashier",Age:42},
{FirstName:"Bob"   ,LastName:"Jones" ,Occupation:"Manager",Age:35},
{FirstName:"Ashley",LastName:"Brown" ,Occupation:"Teacher",Age:32}
]
```
However ASON provides a syntax to represent this type of data without having to include the same field names for every object.
```
// Rewritten using the table syntax
<FirstName LastName Occupation Age> [
 "Jim"     "White"  "Banker"   28
 "Lisa"    "Miller" "Cashier"  42
 "Bob"     "Jones"  "Manager"  35
 "Ashley"  "Brown"  "Teacher"  32
]
```

#### Nameless Object Fields

This last feature is not considered standard ASON.  If used, you are now using ASONE (ASON Extended) and your `.ason` file should be renamed to `.asone`. This feature is not included in standard ASON because it makes ASON files ambiguous unless you have a schema.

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

ASON does allow objects that don't appear in a list to omit their ending semi-colon as long as all their nameless fields have been specified.  See (Odd Corner Cases section for examples). However, in some cases it still makes sense to use the semi-colon for clarity, this is up to the developers discretion.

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

### What ASON doesn't do

As of right now, ASON does not support special types.  This may change in the future but only for complex types.  The reason for this is so that if different organizations would like to share ASON files that contain complex literals such as date times, then instead of them having to agree upon a common format, they can use an already existing format.  However, maybe it would be better if ASON didn't try to define its own common types and just left it up to the application and organizations to choose an already existing format.  I'll have to think about this.

### Control Characters

Characters | Version | Description
-----------|---------|-------------------------
{  and }   |  ASON   | Used to delimit an object's "named fields"
[  and ]   |  ASON   |  Used to delimit a list
,          |  ASON   |  Used to optionally separate object fields or list elements
"  and '   |  ASON   |  Used to denote double-quoted and single-quoted strings
\          |  ASON   |  Used for escape sequences inside double quoted strings
//         |  ASON   |  Single line comments
/* and */  |  ASON   |  Multiline comments
< and >    |  ASON   |  Used for tables
+          |  ASON   |  Used to add an item to an array
;          |  ASONE  |  Used to mark the end of an object without a curly braces section
=          |  NONE   |  Not currently used but is reserved as a control character anyway

### Grammar
Note: This format is NOT whitespace sensitive, even to newlines.
This grammar handles ASONE:
```
ason ::= '{'? name_values '}'? | ('{' name_values '}' ','?)*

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


This grammas should be sufficient for ASON:
```
ason ::= '{'? name_values '}'? | ('{' name_values '}' ','?)*

object ::= '{' name_values '}'

name_values ::= ( string ':' value ','?)*

list   ::= '[' (value ','?)* ']'

table  ::= '<' (string ','?)* '>' list

value ::=  list | table | string | object

string   ::= any_non_whitespace_or_control_character+ |
           "'" ( any_char_except_single_quote_or_backslash |
                 '\' ['\] )* "'" |
          '"' ( ( any_char_except_quote_or_backslash )* |
                  '\' (["\/bfnrt]|u FourHexDigits) ) '"'

control_character ::= '{' | '}' | '[' | ']' | '<' | '>' | ';' | ',' |
                      '"' | "'" | '\' | '#' | '/' | '*' | '+'
```

### ASON to JSON Converter
If the ASON does not use any nameless fields, then it can easily be converted to JSON.

If an ASON file does have nameless fields then it will need to know the names of those fields to reproduce the original JSON.  Otherwise, it can include the nameless fields by assigning them to the index they appeared in, i.e.
```D
ASON: person "Jim" 42 "Banker"
JSON: "person": {"0":"Jim", "1":42, "2":"Banker"}
```

##### Determining if ASON is an object or a list
Every JSON tree is a single JSON object.  An ASON tree can be an object or a list of objects. It also supports omitting the root level curly-braces if there is only one object.

If the ASON tree is a single object then it's a one-to-one mapping to JSON.  If it is a list of objects, then ASON must give a name to the list.  By default this is an empty name:
```D
{"":[ list_of_objects ]}
```

### Corner Cases and Odd Rules

If an object has another object as a field (not a list of objects), then that field cannot be `Nameless`.  This is to prevent ambiguity from knowing if the open curly brace belongs to the child object or the object itself.

Also, note that a root level ASON object cannot write any of it's fields as "nameless", that's just weird.

##### When semi-colons are required for objects with no curly-braces

Keep in mind that the purpose of the optional semi-colon is for convenience.  If knowing when to end an object with a semi-colon is confusing/inconvenient, then just use the semi-colon every time an object doesn't have a curly-brace section.  There are some cases where omitting the semi-colon makes sense, but in most cases, using the semi-colon makes the ASON easier to read anyway.  Having said that, here are some examples that demonstrate when a semi-colon is necessary and why it is necessary.

Assume this file represents a `person` object with 3 nameless fields, `name/age/occuption` in that order, and an array of person objects called `children` with a singular name of `child`.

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

Note: The Nameless Field feature changes quite a few things about ASON.  I should probably distinguish normal ASON and ASONextended using ".ason" and ".asone".  ASONextended can be quite useful for some application specific formats but for general use it can make things more confusing.  Any normal ASON file can be converted to JSON without any ambiguity.