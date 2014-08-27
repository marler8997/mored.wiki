GDS (General Data Syntax) is a syntax for representing data.  GDS allows developers to use a common syntax to represent the same data structures across multiple domains and applications.

GDS is built on two structures

* A set of name/value pairs.  This can represent an object, record, struct, dictionary, hash table, keyed list, or associative array.

* An ordered list of values. This can represent an array, vector, list, or sequence.

#### Name Value Pairs
![Object Grammar Rule](http://marler8997.github.io/gds/name_values.png)

A section of GDS name/value pairs delimited by `{` curly-braces `}` is called an "object".  The names can optionally be separated from their values using a colon and the name/value pairs can optionally be separated by commas.  GDS also supports a trailing comma after the name/value pairs.

#### List
![Object Grammar Rule](http://marler8997.github.io/gds/list.png)

A section of GDS values delimited by `[` square-brackets `]` is called a list.  The elements of the list can optionally be separated by commas.  GDS also supports a trailing comma after all the elements.

#### Table
![Object Grammar Rule](http://marler8997.github.io/gds/table.png)

When representing a list of name/value pairs (or a "Table") it can be cumbersome to rewrite the same names for every element.  GDS provides a syntax to write the names once followed by the values for every element of the list without needing to rewrite the names. Here's an example:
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

#### String
GDS supports 3 types of values.

1. Non-Quoted Strings
2. Double-Quoted Strings
3. Single-Quoted Strings

Since GDS supports non-quoted strings, there's no need to specify a syntax for number values.  The semantics of a number are restricted by the application/GDS based language.  This also applies to keyword values like `null`, `true`, or `false`.

#### Attribute
![Object Grammar Rule](http://marler8997.github.io/gds/attribute.png)

A GDS attribute is simply a string/value pair separated by the `'='` character.


### Control Characters

Characters | Description
-----------|----------------------------------
{  and }   | Used to delimit a set of name/value pairs.
[  and ]   | Used to delimit a list.
;          | Used to mark the end of a list with no square-brackets;
,          | Used to optionally separate name/value pairs or list elements.
"  and '   | Used to denote double-quoted and single-quoted strings
\          | Used for escape sequences inside double quoted strings
#  and //  | Single line comments
/* and */  | Multiline comments
< and >    | Used for tables
=          | Used for Attributes

### Grammar
Note: This format is NOT whitespace sensitive, even to newlines.

```
values ::= (value ','?)*

value ::= name_values | list | table | attribute | string
					  
name_values ::= '{' ( string ':'? values ','?)* '}'

list   ::= '[' values ']'

table  ::= '<' (string ','?)* '>' list

attribute ::= string '=' value

string   ::= any_non_whitespace_or_control_character+ |
           "'" ( any_char_except_single_quote_or_backslash |
		         '\' ['\] )* "'" |
          '"' ( ( any_char_except_quote_or_backslash_or_newline )* |
                  '\' (["\/bfnrt]|u FourHexDigits) ) '"'

control_character ::= '{' | '}' | '[' | ']' | '<' | '>' | ';' | ',' |
                      '"' | "'" | '\' | '#' | '/' | '*' | '='
```	

##### values
![Object Grammar Rule](http://marler8997.github.io/gds/values.png)
##### value
![Object Grammar Rule](http://marler8997.github.io/gds/value.png)
##### name_values
![Object Grammar Rule](http://marler8997.github.io/gds/name_values.png)
##### list
![Object Grammar Rule](http://marler8997.github.io/gds/list.png)
##### table
![Object Grammar Rule](http://marler8997.github.io/gds/table.png)
##### attribute
![Object Grammar Rule](http://marler8997.github.io/gds/attribute.png)
##### string
![Object Grammar Rule](http://marler8997.github.io/gds/string.png)
##### control_character
![Object Grammar Rule](http://marler8997.github.io/gds/control_character.png)

### Ideas

###### XML-Like tags for large objects
Maybe support `XML-like` tags so people can delimit large objects.  For example in Apache the virtual hosts could be an array of objects inside the big configuration object.  In those cases a big delimiter would make sense.
```D
<VirtualHost>
    ...
</VirtualHost>
```
