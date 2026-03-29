# SceneScriptData Documentation

Welcome to the SceneScriptData documentation. This collection of documents provides comprehensive information about the SSD (Scene Script Data) file format, the SST (Scene String Table) format, and the Scene Script Data language used in Inazuma Eleven games.

## Document Structure

### File Format Documentation

- **[SSD File Format](ssd-file-format.md)** - Complete specification of the binary SSD file format, including header structure, instruction encoding, and file organization.

- **[SST File Format](sst-file-format.md)** - Detailed description of the SST companion file format, string encoding, and relationship with SSD files.

### Language Documentation

- **[Language Syntax](language-syntax.md)** - Comprehensive guide to the Scene Script Data language syntax, including control flow, variable handling, and the special `requires` keyword.

## Quick Start

### Understanding SSD Files

SSD files are compiled scripts that contain:
- Program instructions in binary format
- Function definitions and control flow
- Variable declarations and assignments
- System function calls for game operations

### Understanding SST Files

SST files are companion string tables that contain:
- Localized text and dialogue
- User interface labels
- System messages
- Game-specific string resources

### The Scene Script Data Language

The decompiled language features:
- C-like syntax with braces and semicolons
- Dynamic typing similar to Python
- Function-oriented programming model
- Special `requires` keyword for function guards

## Toolchain Overview

The SceneScriptData project provides:

### SSDKit
- Core TypeScript library for SSD/SST manipulation
- Command-line interface for file operations
- Compilation and decompilation tools
- AST generation and visualization

### SSDVsExtension
- VSCode extension for SSD editing
- Syntax highlighting and auto-completion
- Integrated compilation and decompilation
- Project management features

## Common Workflows

### Decompiling SSD Files

1. Use SSDKit CLI: `ssd text input.ssd`
2. Open binary files in VSCode with the extension
3. Export to JSON for programmatic analysis

### Editing SSD Scripts

1. Open SSD file in VSCode
2. Edit using syntax highlighting
3. Use auto-completion for function calls
4. Compile with integrated tools

### Analyzing File Structure

1. Use `ssd info` for header information
2. Use `ssd dump` for instruction details
3. Export to SVG for visual representation
4. Parse to JSON for data analysis

## Development Resources

### Contributing

When contributing to the SceneScriptData project:

1. Follow the existing code style and patterns
2. Update documentation for new features
3. Add tests for new functionality
4. Ensure backward compatibility

### Debugging

For debugging SSD files:
- Use the `ssd dump` command to inspect instructions
- Export to JSON for detailed analysis
- Use the VSCode extension for interactive editing
- Check the console for compilation errors

### Performance Considerations

- SSD files are optimized for size and loading speed
- String operations may be expensive
- Function calls have overhead
- Variable access is optimized by ID

## File Extensions

| Extension       | Description                         | Usage                             |
| --------------- | ----------------------------------- | --------------------------------- |
| `.ssd`          | SSD script (compiled or decompiled) | Game data files / editable source |
| `.sst`          | String table file                   | Companion text data               |
| `.pac_`         | Compiled SSD file (via Tinke)       | Game resource packages            |
| `.decomp.ssd`   | Decompiled script                   | Editable source files             |
| `.compiled.ssd` | Recompiled script                   | Output from compilation           |
| `.ssd.json`     | AST JSON export                     | Programmatic analysis             |

## Version Compatibility

Different game versions may use:
- Different instruction sets
- Modified opcode mappings
- Additional instruction types
- Changed argument formats

Always verify compatibility with the target game version when working with SSD files.

## Troubleshooting

### Common Issues

- **File not recognized**: Check magic bytes and file headers
- **Compilation errors**: Verify syntax and function calls
- **Missing strings**: Ensure SST file is present and correctly paired
- **Version mismatch**: Check game version compatibility

### Getting Help

- Check the documentation for specific topics
- Review the GitHub issues for known problems
- Use the debugging tools for file analysis
- Consult the community forums for additional support

## Future Development

The SceneScriptData project is actively developed with planned improvements:

- Enhanced language features
- Better error reporting
- Improved performance optimization
- Expanded documentation and examples

For the latest updates and development progress, check the project repository and release notes.

