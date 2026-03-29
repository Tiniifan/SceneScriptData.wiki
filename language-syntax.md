# Scene Script Data Language Syntax

## Overview

Scene Script Data (SSD) is a domain-specific scripting language used in Inazuma Eleven games. This document describes the syntax and structure of the decompiled SSD language, which is designed to be human-readable while maintaining compatibility with the original binary format.

## Language Characteristics

The SSD language follows a C-like syntax with some unique characteristics:

- **C-style braces**: Uses `{` and `}` for block delimiters
- **Semicolons**: Statements terminated with semicolons
- **Dynamic typing**: Similar to Python and Squirrel
- **Function-oriented**: Heavy use of function calls
- **Local variables**: All variables are function-local by default

## Basic Syntax Elements

### Comments

Single-line comments use C++ style:

```ssd
// This is a comment
local var = 42;  // End-of-line comment
```

### Identifiers

Identifiers follow typical programming language rules:
- Can contain letters, numbers, and underscores
- Must start with a letter or underscore
- Case-sensitive
- No length restriction (practical limits apply)

```ssd
local validVariableName = 1;
local _underscorePrefix = 2;
local camelCase = 3;
```

### Keywords

The language includes several reserved keywords:

- `function` - Function declaration
- `local` - Variable declaration
- `if` - Conditional statement
- `while` - Loop statement
- `else` - Alternative branch
- `requires` - Function guard condition

## Variable Declaration and Usage

### Local Variables

All variables are declared using the `local` keyword:

```ssd
local variableName = initialValue;
local anotherVar;  // Initialized to default value
```

### Variable Naming

Variables use a specific naming convention in decompiled output:
- Function parameters: `var_0x20001`, `var_0x20002`, etc.
- Local variables: `var_0x20003`, `var_0x20004`, etc.
- The hex suffix indicates the variable ID used in the binary format

### Variable Assignment

Variables can be assigned values of any type:

```ssd
local number = 42;
local text = "Hello World";
local result = someFunction();
```

## Function Declaration

### Basic Function Syntax

Functions are declared with the `function` keyword:

```ssd
function func_0x2000(param1, param2, param3)
{
    // Function body
}
```

### Function Naming

In decompiled code, functions follow the pattern:
- `func_0xXXXX` where `XXXX` is the hexadecimal function ID
- The ID corresponds to the opcode used to call the function

### Function Parameters

Parameters are automatically declared as local variables:
- First parameter: `var_0x20001`
- Second parameter: `var_0x20002`
- Third parameter: `var_0x20003`
- And so on...

```ssd
function func_0x2000()
{
    local var_0x20003 = someValue;  // Local variable
}
```

## Control Flow

### Conditional Statements

If statements use C-style syntax:

```ssd
if (condition)
{
    // then block
}
else
{
    // else block
}
```

Conditions can be function calls or variable comparisons:

```ssd
if (checkCondition())
{
    doSomething();
}

if (var_0x20003 == 42)
{
    handleSpecialCase();
}
```

### Loop Statements

While loops follow standard syntax:

```ssd
while (condition)
{
    // loop body
}
```

Example with a function call as condition:

```ssd
while (gameIsRunning())
{
    updateGameState();
}
```

## Function Calls

### Basic Function Call Syntax

Functions are called using parentheses:

```ssd
functionName(arg1, arg2, arg3);
```

### System Functions

Built-in system functions use various naming conventions:

```ssd
print("Debug message: %d", value);
createCharacter(characterId, x, y);
playSoundEffect(soundId);
```

### Function Return Values

Functions can return values that can be assigned to variables:

```ssd
local result = calculateSomething();
local position = getCharacterPosition(characterId);
```

### Nested Function Calls

Functions can be nested as arguments:

```ssd
local result = outerFunction(innerFunction(param1), param2);
```

## The `requires` Keyword

### Purpose

The `requires` keyword is a special feature that adds a guard condition to function execution. It must appear immediately after a function declaration.

### Syntax

```ssd
function func_0x2000()
requires (condition)
{
    // Function body
}
```

### Behavior

- The function will only execute if the condition is true
- If the condition is false, the function call is skipped
- The condition is evaluated each time the function is called
- This is different from a regular `if` statement inside the function

### Examples

```ssd
function func_0x2000()
requires (playerHasRequiredItem())
{
    giveReward();
}

function func_0x2001()
requires (gameTime > 1000)
{
    activateNightMode();
}
```

## Expressions and Operators

### Comparison Operators

```ssd
if (var_0x20003 == 42)        // Equality
if (var_0x20003 != 0)         // Inequality
```

### Assignment Operators

```ssd
local var = value;            // Simple assignment
var = newValue;               // Reassignment
```

### Function Call Expressions

Function calls can be used as expressions:

```ssd
local result = someFunction() + 5;
if (checkCondition() == true)
{
    // do something
}
```

## String Formatting

### Print Function

The `print` function supports formatted output:

```ssd
print("Simple message");
print("Formatted: %d", number);
print("Multiple: %s %d", string, number);
```

### Format Specifiers

- `%d` - Decimal integer
- `%s` - String
- `%x` - Hexadecimal number
- `%f` - Floating point number

## Block Structure

### Nested Blocks

Blocks can be nested to any depth:

```ssd
function func_0x2000()
{
    local var = 1;
    
    if (var == 1)
    {
        local innerVar = 2;
        
        while (innerVar < 10)
        {
            doSomething();
            innerVar = innerVar + 1;
        }
    }
}
```

### Variable Scope

Variables are scoped to their containing block:

```ssd
function func_0x2000()
{
    local outerVar = 1;
    
    {
        local innerVar = 2;  // Only visible in this block
        outerVar = innerVar; // Can access outer variables
    }
    
    // innerVar is not accessible here
}
```

## Type System

### Dynamic Typing

The language uses dynamic typing similar to Python:
- Variables can hold any type
- Type checking happens at runtime
- No explicit type declarations required

### Common Types

- **Integers**: Numeric values
- **Strings**: Text data
- **Booleans**: True/false values
- **Function References**: Opcodes for function calls

### Type Conversion

Implicit type conversion may occur:

```ssd
local number = 42;
local text = "Value: " + number;  // Number converted to string
```

## Special Considerations

### Variable Restrictions

Unlike some languages, SSD has specific variable handling:
- All variables are local to their function
- No global variables (in the traditional sense)

### Function Limitations

- Return values are limited to single values
- Function IDs must be unique within the program

### Performance Considerations

- Function calls have overhead
- Variable access is optimized by ID
- String operations may be expensive
- Control flow affects execution speed

## Best Practices

### Code Organization

- Keep functions small and focused
- Use descriptive variable names when possible
- Organize code logically with proper indentation
- Add comments for complex logic

### Performance

- Minimize nested function calls
- Avoid excessive string operations
- Use appropriate control structures
- Consider variable access patterns

### Maintainability

- Follow consistent naming conventions
- Use meaningful function names
- Document complex algorithms
- Test thoroughly after modifications

## Compilation Considerations

### Binary Compatibility

When writing SSD code that will be compiled:
- Ensure all function calls use valid opcodes
- Verify variable IDs are within valid ranges
- Check that all required parameters are provided
- Validate control flow structures

### Error Handling

The compiler may check for:
- Undefined function calls
- Invalid variable references
- Mismatched block delimiters
- Missing required parameters

### Optimization

The compiler may optimize:
- Variable access patterns
- Function call overhead
- String literal storage
- Control flow efficiency
