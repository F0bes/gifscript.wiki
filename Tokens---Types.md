The first step of the gifscript process (once the input has been read) is tokenization.

## Comments
gifscript supports C style and C++ style comments.
```
/*
  all of this will be ignored by the tokenizer
  even this line
*/
// And this line too!
```

## Commands
<sub>I was originally going to do away with using line ending 'command' characters, but it proved to be difficult when writing the tokenizer.</sub>  
To end a line, you must put a semicolon ';'
```
xyz2 123,456,789   // malformed
xyz2 123,456,789;  // correct
```

## Registers
To keep from duplicating information, I'll keep this section simple. A register token is simply the register name.

## Modifiers
To also keep from duplicating information, please refer to the register information page for modifier tokens.

## Vectors
Vectors are simple, too simple actually. Currently float support and hexadecimal is lackluster (or non-existent) so for now, vectors are decimal only.

`vec2` -> `123,456`  
`vec3` -> `123,456,789`  
`vec4` -> `123,456,789,012`  

```
SCISSOR 200,300,100,200 // Pushes a vec4 to SCISSOR
```

## Constants
Integer and hexadecimal constants are supported.

```
// Both are correct
LABEL 0x1234
SIGNAL 5432
```

## Block Controls
Blocks and packets may be terms used interchangeably. A block is simply a list of commands that form a GIF packet.  
There are currently two types of blocks, macro and emitting / drawing blocks.
To start and end either type of block, use the curly brackets characters

```
my_block { // starts block

} // ends block
```

## Macro controls
Macros will be documented on a separate page.  
The token for macro controls is simply `macro`
```
macro my_macro_block { // Starts macro block

  macro my_second_macro_block; // Nests the second macro block into this one

} // Ends macro block
```

## Identifiers
Used for block or macro names. They are case sensitive strings that must start with a letter or underscore. Underscores (_) are the only special character permitted in an identifier. They are tokenized as such 
`[a-zA-Z_][a-zA-Z0-9_]*`