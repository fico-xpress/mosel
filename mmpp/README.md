# *mmpp* macro processor

The *mmpp* Mosel program is a general purpose macro processor.
A macro preprocessor operates as a text-replacement tool: it is employed to re-use text templates, typically in computer programming applications, but also in text editing and text-processing applications.
 The main features of *mmpp* include:
 * single and multi-line macros
 * macros with fixed-number  and variable number of parameters
 * overloading (depending on the number of parameters)
 * recursive macro expansion
 * file inclusion
 * conditional evaluation
 * bounded loops
 * arithmetic and textual expressions

## Running *mmpp*
The program expects a file name as input: it will process this file and write the result to the standard output. Use the file name '-' to process the standard input and option '-o' to select an output file.
For instance, the following command will process its standard input and save the result into 'myfile.mos':
```text
mmpp -o myfile.mos -
```
The following options are supported:
Option | Effect
------- | ---------
 `-V` | display banner and exit
 `-h` | display help and the list of supported predefined operators then exit
 `-Idir` |  add 'dir' to the list of paths for inclusion
 `-Dname[=val]` | define macro 'name' with value 'val' (default: empty)
 `-Uname` | undefine macro 'name'
 `-s`  |    generate '#line NUM "FILE"' lines
 `-L lim`  | set nesting limit to 'lim' (default:100)
 `-LS lim` | set macro stack limit to 'lim' (default:1000)
 `-LR lim` | set maximum size for lists to 'lim' (default:100)
 `-r file` | process file 'file' before input (no output)
 `-o file` | save output to 'file' (default: output stream)

## Using *mmpp* with *mosel*
The Mosel compiler will process its source file with *mmpp* before compilation
when option _-m_ is stated.
From the command line tool, 3 compiler options are dedicated to the preprocessor (using any of them implies _-m_):
Option | Effect
------- | ---------
 `-mI dir` |  add 'dir' to the list of paths for inclusion
 `-mD name[=val]` | define macro 'name' with value 'val' (default: empty)
 `-mU name` | undefine macro 'name'

For instance, to process _mysrc.mos_ with *mmpp* and define the macros _DOIT_ (as an empty string) and _ThisVal_ (with value 456):
```text
mosel compile -mD DOIT -mD ThisVal=456 mysrc.mos
```
Note that the compiler will automatically define the macro _MC_DEBUG_ when the
file is compiled with debug information (compiler options _-g_ or _-G_)

## Macro definition
Macros can be defined either on the command line using the _-D_ option (e.g. _-Dmymacro=10_), or with the _$def_ (for single line macro) and _$define_ (for multi-line macros) constructs in the input file.
A single line macro is defined with the following syntax (_macroname_ is the name of the macro, it follows the conventions of Mosel identifiers):
```text
$def(macroname[,nba]) value
```
For a multi-line macro:
```text
$define(macroname[,nba])
 value
$end(define)
```
The optional parameter _nba_ is the number of parameters required by the macro (the macro does not take any parameter if it is not specified). The value _nba_ must
be a non-negative integer possibly followed by the + sign that indicates that the
macro can take at least _nba_ parameters (otherwise it is exactly the specified number). The same macro might be defined several times with different numbers
of parameters and the processor will select the actual macro depending on the
number of parameters provided.
The constructs _$def_ and _$define..$end(define)_ are replaced by empty strings in the result file.

In the body of the macro the parameters are referenced using _$n_ where _n_ is the order number of the parameter (i.e. _$1_ for first parameter, _$2_ for second parameter etc.). The total number of parameters is given by _$#_ and all parameters (separated by spaces) is the result of the expansion of _$*_.
The following example defines 2 versions of the same macro:
```text
$def(info) I got no parameter
$define(info,1+)
I have $# parameters
The first parameter is "$1"
All their values are $*
$end(define)
```

The constructs _$redef_ and _$redefine_ are similar to _$def_ and _$define_ except that an existing definition of the target macro is replaced by the new value (_$def_ and _$define_ will fail if a definition already exists).

The constructs _$Def_, _$Define_, _$Redef_ and _$Redefine_ are similar to the constructs with a name without a first capital letter except that the body of the macro is expanded before creating the macro (by default the body of the macro is saved unchanged). This makes it possible to extend the content of a macro as in the following example:
```text
$def(mylist) 1 2
$Redef(mylist) $(mylist) 3 4
```
Indeed, using _$redef_ instead of _$Redef_ would result in an infinite loop here.

The definition of a macro can be removed using _undef_:
```text
$undef(info)
```
Note that if no number of parameters is specified (like in the above example), all
versions of the macro are removed. Deleting only the definition without any
parameters would be written ``$undef(info,0)``

The construct _$conddef_ works like _$def_ except that the definition will
be executed only if it does not exist yet.
```text
$conddef(info,1+) some default value
```



## Macro expansion
In the input file, expanding macro _mymacro_ will be achieved using either
_$(mymacro)_ or _$mymacro_. When the macro requires parameters the syntax
becomes _$(mymacro,param1,param2)_ or _$mymacro(param1,param2)_.
The actual expansion consists in processing each parameter individually, replacing
each occurrence of these parameters in the macro body by the corresponding
values and then replacing the macro reference itself (e.g. _$mymacro(param1,param2)_)
by this updated block of text. When the expansion fails (e.g. the macro does not exist) the macro reference is copied unchanged to the output file and an error message is emitted.
For instance, assuming the definitions of the preceding sections are active, the following text:
```text
$info
$info(a,b,c)
```
will result in:
```text
I got no parameter
I have 3 parameters
The first parameter is "a"
All their values are a b c
```
All predefined operators of *mmpp* are introduced by the _$_ symbol and can be seen as predefined macros.

## File inclusion
Switching to a different file is obtained with the following syntax:
```text
$include filename
```
Where _filename_ results from the expansion of the end of the line, the processing continues with the content of this file.
Inline file expansion can be achieved with:
```text
$include(filename[,sep])
```
In this case the file _filename_ is read, its lines are concatenated and separated by spaces (or the provided separator _sep_), and the _include_ statement is then
replaced by the resulting block of text.

Files are searched in a list of directories defined via the _-I_ command line option (each occurrence of this option adds a new directory to the list).
Additional entries can also be appended using the _$addpath_ construct:
```text
$addpath some/path
$addpath another/one
```


## Expression evaluation
*mmpp* embeds a basic expression evaluator working on numerical values (encoded
as Mosel real numbers) and text strings. It supports the arithmetic operators _+_,_-_,_\*_ and _/_; the comparators _<_,_>_,_<>_,_=_,_>=_ and _<=_; and the logical operators _and_,_or_ and _not_. The usual order of evaluation is respected and subexpressions might be grouped using parentheses. Any sequence of characters that is not a numerical constant is interpreted as a text string, but it is
also possible to quote a text string using _\`\`_ and _''_ (e.g. an empty string
is noted _\`\`''_). The value of a logical operation is the constant _0_ (false) or _1_ (true); the logical value of a text string is 'false' if it is empty and 'true' otherwise.
The builtin macro _eval_ expands to the evaluation of its parameter (after this parameter has been itself expanded).
For instance:
```text
$def(b) 3
$b+3=$eval($b + 3) and $b>0? $eval($b>0)
```
Is expanded to:
```text

3+3=6 and 3>0? 1
```

## Conditional expansion
The _$if_ construct allows developers to select blocks of text:
```text
$if cond1
 value1
[$elif cond2
 value2
...]
[$else
 valuen]
$end(if)
```
The first condition is expanded and evaluated using the evaluator of the previous section: if it is true (i.e. it is a non-zero numerical value or a non-empty text string), the expansion of the entire
block is replaced by _value1_; otherwise the second condition is tested etc.
If no condition is validated, the _valuen_ will replace the entire block. If
no _$else_ value is defined the block is replaced by an empty string.

Inline conditions are also possible:
```text
$if(cond,value1,value0)
```
The expansion of this macro will be _value1_ if the condition is validated, _value0_ otherwise.

## Bounded loops
A loop is specified with the following construct:
```text
$forall(vname[,sep]) values
 body
$end(forall)
```
Where _vname_ is the name of a new macro that will take sequentially each of the values _values_ for which the block _body_ will be expanded.
Individual items of the _values_ list are separated by spaces (or the
specified separator _sep_). All of _vname_, _sep_ and _values_ are expanded before
the loop is executed.
For instance:
```text
$forall(i) 1 2 3
 i=$i
$end(forall)
```
Results in:
```text
 i=1
 i=2
 i=3
```

## Local definition
The constructs _$pushdef_ and _$popdef_ make it possible to redefine locally
a macro:
```text
$pushdef(macroname[,new_value])
...
$popdef(macroname)
```
the first operator saves all definitions of the specified macro and,
optionally, creates a new version of the macro with the specified value.
The second operator restores the definitions of the macro.
For instance:
```text
$def(nb) initial value
$nb
$pushdef(nb,new value)
$nb
$popdef(nb)
$nb
```
Gives:
```text

initial value

new value

initial value
```

## Other builtins
Syntax  | Expansion
------- | ---------
$char(c) | character corresponding to code point _c_
$defined(m) | _1_ if _m_ is a defined macro, _0_ otherwise
$dnl    | delete end of line
$dumpdef(m) | send the definition of macro _m_ to the error stream
$empty(m) | _1_ if _m_ is an empty string, _0_ otherwise
$env(var) | value of environment variable _var_
$error(m) | report error _m_
$file | current file name
$index(i,l) | _ith_ element of the list _l_ (items separated by spaces)
$line | current line number
$match(l,s[,o])| _1_ if expression _s_ is found in _l_ using "regmatch" (see mmsystem), _0_ otherwise. Flags _o_ can be 'e' (extended expression) and/or 'i' (case insensitive)
$message(m) | display message _m_ to the error stream (no error reported)
$noexp(value) | _value_ without macro expansion
$quote(l[,q]) | _l_ as a quoted string according to conversion _q_ (see mmsystem)
$range(l,u) | _l_ and _u_ being integer values with _l_ <=_u_ gives: _l_ _l+1_ _l+2_..._u_
$replace(l,s,r[,o])| replace _s_ by _r_ in _l_ using "regreplace" (see mmsystem). Flags _o_ can be '1' (once) and/or 'e' (extended expression) and/or 'i' (case insensitive)
$sysinfo(w) | system information (w=name,version,release,proc,arch,node,ram,endian,pid)
$version(m) | version number of module/package _m_

