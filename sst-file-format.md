# SSD File Format

## Overview

SSD (Scene Script Data) files are compiled scripts used in Inazuma Eleven games on Nintendo DS. This document describes the binary format and structure of SSD files based on the `SSDReader` implementation.

## File Structure

### Header

Every SSD file begins with a **32-byte (0x20)** header. All values are stored in **Little-Endian**.

| Offset | Size | Field | Description |
| :--- | :--- | :--- | :--- |
| 0x00 | 4 | Magic | "SSD\0" (0x53, 0x53, 0x44, 0x00) |
| 0x04 | 4 | Version | File version (typically 0x00030000) |
| 0x08 | 4 | FileSize | Total file size in bytes |
| 0x0C | 2 | InstCount | Number of instructions (int16) |
| 0x0E | 2 | TextCount | Number of text entries (int16) |
| 0x10 | 4 | InstSize | Total size of the instruction block |
| 0x14 | 4 | TextSize | Total size of the text block |
| 0x18 | 4 | Pad0 | Padding / Reserved |
| 0x1C | 4 | Pad1 | Padding / Reserved |

### Instruction Block

The instruction block starts at offset **0x20**. Unlike many formats, instructions in SSD files are **variable-length**.

Each instruction follows this internal structure:

| Offset | Size | Field | Description |
| :--- | :--- | :--- | :--- |
| 0x00 | 2 | ID | Instruction ID (int16) |
| 0x02 | 2 | Size | Total size of this instruction in bytes (int16) |
| 0x04 | 2 | Type | Instruction type/category (uint16) |
| 0x06 | 1 | ArgsCount | Number of arguments (uint8) |
| 0x07 | 1 | Unknown | Unknown/Padding byte (uint8) |
| 0x08 | Var | ArgTypesRaw | Packed argument types (see below) |
| Var | Var | Arguments | Array of 32-bit argument values |

#### Argument Types Packing (ArgTypesRaw)
The argument types are stored as packed nibbles. The size of this field is calculated as:
`Size = 4 * Math.ceil(ArgsCount / 8)` bytes.

#### Arguments Data
Immediately following the `ArgTypesRaw` field, the arguments are stored as a sequence of **32-bit values** (uint32). The number of values is equal to `ArgsCount`.

## Instruction Encoding

### Argument Nodes (ArgType)

Chaque argument est associé à un type permettant d'interpréter sa valeur 32-bit. Ces types sont extraits du champ `ArgTypesRaw` :

| Valeur (Hex) | Nom | Description |
| :--- | :--- | :--- |
| 0x0 | **None** | Aucun type associé. |
| 0x1 | **Int** | Valeur entière immédiate. |
| 0x2 | **HalfFloat** | Valeur à virgule flottante (Half-precision). |
| 0x3 | **String** | Référence à une chaîne de caractères par ID (résolue via le fichier SST ou le Text Block). |
| 0x4 | **Instruction** | Référence à l'index d'une autre instruction (utilisé pour les sauts/jumps). |
| 0x5 | **Variable** | Référence à une variable (Global/Local). |
| 0x6 | **Variable2** | Forme alternative de référence à une variable. |
| 99 | **Unknown** | Valeur sentinelle pour les arguments non reconnus. |

## Text Encoding

Strings in SSD files are primarily managed through external **.sst (Scene String Table)** files. The relationship between the two files is as follows:

- **Encoding**: Strings are encoded in **Shift-JIS**, supporting standard Japanese characters, Latin characters, accented characters, and punctuation.
- **External Reference**: SSD instructions do not usually store raw text. Instead, they contain reference IDs (typically via **ArgType 0x3**) that point to specific entries within the corresponding `.sst` file.
- **Synchronization**: There is a direct mapping between the SSD logic and the SST string table to ensure the correct text is displayed during script execution.

## Function Structure

Functions in SSD files follow this pattern:

1. **Function Declaration** (opcode 0x3001)
   - Ordinal number
   - Function ID
   - Parameter list (optional)

2. **Guard Condition** (optional, opcode 0x6012)
   - Condition reference
   - Must immediately follow function declaration

3. **Function Body**
   - Block opening (opcode 0x6001)
   - Instructions
   - Block closing (opcode 0x6002)

## Control Flow

### Blocks

Blocks are defined by paired instructions:

- **Open Block** (0x6001): Marks block start
- **Close Block** (0x6002): Marks block end

### Conditional Statements

If statements use the following structure:

```
if (condition) {
    // then block
} else {
    // else block
}
```

Corresponding instructions:
- If condition (0x6008)
- Then block (0x6001/0x6002)
- Else instruction (0x600C)
- Else block (0x6001/0x6002)

### Loops

While loops follow this pattern:

```
while (condition) {
    // loop body
}
```

Corresponding instructions:
- While condition (0x6009)
- Loop block (0x6001/0x6002)

## Variables

### Variable Declaration

Local variables are declared with:

- **Create Variable** (0x7001)
  - Variable ID
  - Initial value (optional)

### Variable IDs

Variable IDs follow a specific pattern:
- Function parameters: 0x20001, 0x20002, etc.
- Local variables: 0x20003, 0x20004, etc.

## Special Instructions

### Function Calls

Function calls use opcodes in the 0x1000-0xFFFF range:
- System functions (print)
- User functions (custom function)
- Game-specific functions (rotateCharacter, ...)

### Operators

Comparison and arithmetic operations:
- Equality (0x7003): `==`
- Assignment (0x7002): `=`
- Other operations as defined in the registry

## Tools and Utilities

The SSDKit provides tools for:

- **Parsing**: Read and analyze SSD files
- **Decompilation**: Convert to human-readable format
- **Compilation**: Convert back to binary format
- **Validation**: Check file integrity
- **Visualization**: Generate AST representations

## Version Compatibility

Different game versions may use:
- Different instruction sets
- Modified opcode mappings
- Additional instruction types
- Changed argument formats

Always verify compatibility with the target game version when working with SSD files.