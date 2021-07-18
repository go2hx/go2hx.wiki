# Intro

go2hx uses a somewhat sophisticated renaming system to turn Go styled identifiers into Haxe style and comply with the spec. The major reason for the difference in naming is how Go does [export identifiers](https://golang.org/ref/spec#Exported_identifiers) with upper case titles. Haxe uses conventional public/private and static keywords to handle access.

Reserved names when found by the compiler are replaced.

# Renaming

### Structures: 

* field.Data -> field.data
* field.data -> field._data
### Types: 
* type Data -> class Data
* type data -> class Data

### Name conflict
*adds trailing underscore when conflict is found*
* field.name -> field.name_
* type data -> class Data_

# Reserved names
### Names
```haxe
final reserved = [
	"switch", "case", "break", "continue", "default", "is", "abstract", "cast", "catch", "class", "do", "function", "dynamic", "else", "enum", "extends",
	"extern", "final", "for", "function", "if", "interface", "implements", "import", "in", "inline", "macro", "new", "operator", "overload", "override",
	"package", "private", "public", "return", "static", "this", "throw", "try", "typedef", "untyped", "using", "var", "while", "construct", "null",
];
```
### Class names
```haxe
final reservedClassNames = [
	"Class",
	"T",
	"K",
	"S",
	"Single", // Single is a 32bit float
	"Array",
	"Any",
	"AnyInterface",
	"Dynamic",
	"Null",
	"Reflect",
	"Date",
	"ArrayAccess",
	"DateTools",
	"EReg",
	"Enum",
	"EnumValue",
	"IntIterator",
	"Iterable",
	"Iterator",
	"KeyValueIterable",
	"KeyValueIterator",
	"Lambda",
	"List",
	"Map",
	"Math",
	"Std",
	"Sys",
	"StringBuf",
	"StringTools",
	"SysError",
	"Type",
	"UnicodeString",
	"ValueType",
	// "Void",
	"Xml",
	"XmlType",
	"GoArray",
	"GoMath",
	"Go",
	"Slice",
	"Pointer",
];
```
### Reserved
* __toInterface__
* __blank__ (at start)
* __init__
* __copy__
* __underlying__
* __tmp__
* __block__
* __extension (at end)
* __t__
* __elem__

* __postDec
* __postInc
* __get
* __set
