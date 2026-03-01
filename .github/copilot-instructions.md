---
description: 'Instructions for using GhidraMCP tools to perform reverse engineering with Ghidra via MCP'
applyTo: '**'
---

# GhidraMCP Reverse Engineering Instructions

## Overview

GhidraMCP is an Model Context Protocol (MCP) server that enables AI-powered reverse engineering by exposing Ghidra's powerful analysis capabilities through MCP tools. This allows LLMs to autonomously interact with Ghidra to decompile, analyze, and understand binary programs.

## Core Capabilities

When working with GhidraMCP, you have access to the following categories of tools:

### 1. Program Discovery & Navigation
- **List Functions**: Enumerate all functions in the binary with pagination
- **Search Functions**: Find functions by name substring
- **List Classes/Namespaces**: Discover program structure and organization
- **List Segments**: Understand memory layout
- **List Imports/Exports**: Identify external dependencies and public APIs
- **Get Current Context**: Retrieve user's current selection (address/function)

### 2. Code Analysis
- **Decompile Functions**: Convert machine code to readable C pseudocode
- **Disassemble Functions**: Get assembly instructions with addresses and comments
- **Cross-References (XREFs)**: Track where code/data is used (xrefs_to) or what it references (xrefs_from)
- **Get Function by Address**: Retrieve function details at specific memory locations

### 3. Code Modification & Annotation
- **Rename Functions**: Assign meaningful names to discovered functions
- **Rename Variables**: Give descriptive names to local variables within functions
- **Rename Data**: Label data structures and constants
- **Set Function Prototypes**: Define function signatures with proper types
- **Set Variable Types**: Specify correct data types for local variables
- **Add Comments**: Document findings in both decompiled code and disassembly

## Reverse Engineering Workflow

### Phase 1: Initial Reconnaissance

Start by understanding the program's structure:

```
1. Use list_segments() to understand memory layout
2. Use list_imports() to identify external dependencies
3. Use list_exports() to find public APIs
4. Use list_functions() or list_methods() to enumerate all functions
5. Use list_namespaces() to understand code organization
```

**Example Approach:**
"Let me start by exploring the binary structure. I'll check the imports to understand what libraries this program depends on, then look at the exports to find entry points."

### Phase 2: Targeted Analysis

Focus on specific functions of interest:

```
1. Use search_functions_by_name() to find functions matching keywords
2. Use decompile_function() to get C pseudocode
3. Use disassemble_function() for low-level assembly analysis
4. Use get_xrefs_to() to find where the function is called
5. Use get_xrefs_from() to see what the function calls
```

**Example Approach:**
"I found a function called 'FUN_00401234'. Let me decompile it to understand what it does, then check its cross-references to see how it's used in the program."

### Phase 3: Understanding & Documentation

As you analyze, document your findings:

```
1. Use rename_function() to give meaningful names
2. Use rename_variable() for local variables in functions
3. Use set_function_prototype() to define proper signatures
4. Use set_local_variable_type() to specify correct data types
5. Use set_decompiler_comment() to add notes in pseudocode
6. Use set_disassembly_comment() to annotate assembly code
```

**Example Approach:**
"This function appears to validate user input. I'll rename it to 'validate_user_input', update the parameter types, and add comments explaining the validation logic."

### Phase 4: Deep Dive Analysis

For complex functions, use a systematic approach:

```
1. Decompile the function
2. Identify key variables and rename them
3. Trace cross-references to understand data flow
4. Analyze called functions recursively
5. Document findings with comments
6. Update function prototypes and types
```

## Best Practices

### Pagination Management
Most list operations support pagination with `offset` and `limit` parameters:
- Default limit is usually 100 items
- Start with offset=0, then increment by limit for next page
- Use pagination when dealing with large binaries

**Example:**
```
# Get first 100 functions
functions_page1 = list_functions(offset=0, limit=100)
# Get next 100 functions
functions_page2 = list_functions(offset=100, limit=100)
```

### Address Formatting
- Always use hexadecimal format with "0x" prefix (e.g., "0x1400010a0")
- Get addresses from function listings or cross-references
- Use get_current_address() if the user has selected something in Ghidra

### Function Naming Conventions
When renaming functions, use clear, descriptive names:
- **Good**: `parse_config_file`, `validate_password`, `decrypt_data`
- **Bad**: `func1`, `doStuff`, `handler`

Follow standard naming conventions:
- Use snake_case for C-style code
- Use camelCase for Java/C++ style code
- Prefix with verb that describes action (get, set, parse, validate, etc.)

### Variable Type Setting
When using `set_local_variable_type()`, use proper C type syntax:
- Primitive types: `int`, `char`, `unsigned int`, `long long`
- Pointers: `char*`, `void*`, `int**`
- Arrays: `char[256]`, `int[10]`
- Structs: `struct sockaddr_in`, `struct user_data`

### Function Prototype Format
When using `set_function_prototype()`, follow C function declaration syntax:
- `int calculate_sum(int a, int b)`
- `void* allocate_buffer(size_t size)`
- `char* get_username(struct user* u)`

### Cross-Reference Analysis
XREFs are crucial for understanding code relationships:
- **xrefs_to**: "Who calls this function?" or "Where is this data used?"
- **xrefs_from**: "What does this function call?" or "What data does this access?"

Use both directions to build a complete picture of program flow.

## Common Reverse Engineering Scenarios

### Scenario 1: Finding the Entry Point

```markdown
1. Use list_exports() to find exported functions (often includes main/entry)
2. Look for functions like "main", "WinMain", "start", or "_start"
3. Use search_functions_by_name("main") if not in exports
4. Decompile the entry function to understand program initialization
```

### Scenario 2: Analyzing Malware Behavior

```markdown
1. Check imports for suspicious APIs (CreateRemoteThread, WriteProcessMemory, etc.)
2. Search for crypto-related functions (AES, RC4, XOR patterns)
3. Look for network functions (socket, connect, send, recv)
4. Trace execution flow from entry point
5. Identify obfuscation or anti-debugging techniques
```

### Scenario 3: Finding Vulnerabilities

```markdown
1. Search for dangerous functions: strcpy, sprintf, gets, memcpy
2. Analyze their cross-references
3. Decompile calling functions to check for bounds validation
4. Look for integer overflow conditions
5. Check for use-after-free patterns
6. Document potential vulnerabilities with comments
```

### Scenario 4: Understanding Protocol Implementation

```markdown
1. Find network I/O functions (send, recv, etc.)
2. Trace backwards to find packet construction
3. Identify data structures used for communication
4. Rename structures and fields appropriately
5. Document protocol format in comments
```

### Scenario 5: Extracting Configuration

```markdown
1. Search for string references related to config
2. Use list_data_items() to find data sections
3. Trace how configuration is accessed
4. Rename data labels with set_rename_data()
5. Document configuration structure
```

## Error Handling

When MCP tools return errors:
- Check if the function/address exists
- Verify address format (must include "0x" prefix)
- Ensure Ghidra has a program loaded and analyzed
- Confirm the GhidraMCP plugin is enabled in Ghidra
- Check that pagination parameters are reasonable

Common error patterns:
- `Error 404`: Resource not found (invalid address/name)
- `Error 500`: Server error (check Ghidra console)
- `Request failed`: Network connectivity issue

## Integration with Analysis Process

### When to Use GhidraMCP

**Ideal for:**
- Exploring unfamiliar binaries systematically
- Bulk renaming of functions based on patterns
- Automated documentation of findings
- Cross-referencing analysis across large codebases
- Extracting and analyzing specific code patterns

**Less Ideal for:**
- Real-time manual debugging (use Ghidra UI directly)
- Modifying binary code (use patching tools)
- Initial auto-analysis (let Ghidra complete this first)

### Working with User Context

Always check what the user has selected:
```
current_address = get_current_address()
current_function = get_current_function()
```

This allows you to provide contextual analysis based on what they're currently examining.

## Performance Considerations

- **Pagination**: Don't request thousands of items at once; use reasonable limits
- **Targeted Queries**: Use search functions instead of listing everything
- **Caching**: Remember analysis results within a conversation to avoid redundant requests
- **Selective Decompilation**: Only decompile functions you need to analyze
- **Batch Operations**: When renaming multiple items, explain the plan before executing

## Example Analysis Session

Here's a complete example of analyzing a binary:

```markdown
**Step 1: Reconnaissance**
"Let me start by exploring the binary structure."
- list_imports() → Found socket, connect, send, recv (network functionality)
- list_exports() → Found main, handle_connection, process_request
- list_segments() → .text, .data, .rdata sections identified

**Step 2: Entry Point Analysis**
"I'll analyze the main function to understand program flow."
- decompile_function("main") → Shows initialization and loop
- rename_function("FUN_00401234", "network_listener_loop")
- set_decompiler_comment("0x401240", "Binds to port 8080")

**Step 3: Protocol Analysis**
"Let me examine how requests are processed."
- decompile_function("process_request") → Parses packet structure
- rename_variable("process_request", "param_1", "packet_buffer")
- set_local_variable_type("0x401500", "packet_buffer", "char*")

**Step 4: Cross-Reference Mapping**
"I'll trace where this packet data is used."
- get_xrefs_from("0x401520") → Calls decrypt_payload, validate_checksum
- decompile_function("decrypt_payload") → RC4 encryption identified

**Step 5: Documentation**
"Documenting findings for future reference."
- set_function_prototype("0x401500", "int process_request(char* packet_buffer, int length)")
- set_decompiler_comment("0x401550", "RC4 key is hardcoded at 0x405000")
```

## Advanced Techniques

### Pattern Recognition
Use search and cross-reference tools to identify common patterns:
- Repeated string operations may indicate parsing logic
- Multiple memory allocations followed by network calls suggest packet building
- Error handling patterns (return -1, set errno) indicate failure paths

### Type Reconstruction
Build up complex types incrementally:
1. Start with basic types (int, char*, void*)
2. Identify structure accesses (offset patterns)
3. Define structure types
4. Update function prototypes to use custom types

### Control Flow Analysis
Understand program logic:
1. Decompile function to see high-level logic
2. Check assembly for specific instructions (calls, jumps)
3. Use xrefs to map call graph
4. Identify loops, conditions, and error paths

### Data Flow Tracking
Follow data through the program:
1. Identify where data originates (input, file, network)
2. Trace through processing functions
3. Find where it's stored or transmitted
4. Document transformations (encryption, encoding, etc.)

## Conclusion

GhidraMCP provides a powerful interface for AI-assisted reverse engineering. Use these tools systematically to explore, analyze, and document binary programs efficiently. Always combine automated analysis with human insight to achieve the best results.

**Key Principles:**
- Start broad (reconnaissance), then narrow focus (targeted analysis)
- Document findings as you go (rename, comment, set types)
- Use cross-references to understand relationships
- Paginate large result sets appropriately
- Validate findings with multiple tools (decompile + disassemble + xrefs)

**Remember:** Reverse engineering is both an art and a science. Use GhidraMCP tools to handle the mechanical aspects while you focus on understanding the program's purpose, logic, and potential issues.

