## Expansion
- Each time typing a command and press the ENTER key, `bash/ zsh` performs several substitutions upon the text before it carries out command. 
- \* can have a lot of meaning to the shell. 
	- The process that makes this happen is called **expansion**.
	- With expansion, entering something, and it is expanded into something else before the shell acts upon it. 
## Pathname Expansion
- The mechanism by which wildcards work is called **pathname expansion**. 
## tilde Expansion

## Arithmetic Expansion 
- The shell allows a arithmetic to be performed by expansion. 
```zsh 
echo $((2+ 2))
```
- Arithmetic expansion uses the following form:
	- `$((expression))`
	- `expression` is an arithmetic expression consisting of values and arithmetic operators. 
## Brace Expansion
- With it, you can create multiple text strings from a pattern containing braces. 
```zsh
echo Front-{A,B,C}-Back
```
- patterns to be brace expanded may contain a leading portion called a **preamble** and a trailing portion called a **postscript**. 
- Brace expansions may be nested 
```zsh
echo a{A{1,2},B{3,4}}
```

## parameter Expansion 
- it's a feature that is more useful in shell scripts than directly on the command line. 
```zsh
$ echo $USER
```

## Command Subsitution
- Command substitution allows us to use the output of a commnd as an expansion. 
```zsh
$ echo $(ls)
```
- There is an alternate syntax for command substitution in older shell programs that is also supported in bash/zsh. 
	- It uses backquotes 

## Quoting
```zsh
$ echo this is a       test
# => this is a test
```
- Word splitting by the shell removed extra whitespace from the `echo`command's list of arguments. 
### Double Quotes
- If place text inside double quotes, all the special characters used by the shell lose their special meaning and are treated as ordinary characters. 
- using double quotes, we can cope with filenames containing embedded spaces. 
- parameter expansion, arithmetic expansion, and command substitution still take place within double quotes. 
- unquoted VS Double Quotes
	- By default, word splitting looks for the presence of spaces, tabs, and newlines and treats them as delimiters between words. 
	- This means unquoted spaces, tabs, and newlines are not considered the words to be part of the text. They serve only as separators. 
```zsh
$ echo "this is a    test"
# -> this is a    test
```
- word splitting is suppressed and the embedded spaces are not treated as delimiters; they become part of the argument. 
- once the double quotes are added, our command line contains a command followed by a single argument. 

### single Quotes
- if we need to suppress all expansions, we use single quotes.
```zsh
$ echo 'text ~/*.txt {a,b} $(echo foo) $((23+23)) $USER'
# -> text ~/*.txt {a,b} $(echo foo) $((23+23)) $USER
```
- sometimes we want to quote only a single character. 
	- To do this, we can precede a character with a backslash, which in this context is called the **escape character**. 
```zsh
$ echo "The balance for user $USER is : \$5.00"
# -> The balence for user sooengine is: $5.00
```
- it is common to use escaping to eliminate the special meaning of a character in a filename.
```zsh
$ mv bad\&filename good_filename
```

### Backslash Escape Sequences
- The backslash is used as part of a notation to represent certain special characters called **control codes**. 
- The idea behind this representation using the backslash originated in the C programming language and has been adopted by many others, including the shell. 