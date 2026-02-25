# Mini C Compiler - Complete Project Documentation

## Table of Contents
1. [Project Overview](#project-overview)
2. [Architecture](#architecture)
3. [Components](#components)
4. [Compilation Stages](#compilation-stages)
5. [GUI Features](#gui-features)
6. [Usage](#usage)
7. [Optimizations](#optimizations)
8. [Error Handling](#error-handling)
9. [Examples](#examples)
10. [Testing](#testing)

---

## Project Overview

The Mini C Compiler is a complete, production-ready compiler implementation for a simplified C programming language. It features a modern GUI with syntax highlighting, 8 different output modes, and advanced code optimizations. The compiler demonstrates all fundamental compiler concepts including lexical analysis, syntax analysis, semantic analysis, optimization, and code generation.

### Key Features ✅

- **8 Output Modes** - RUN, TOKENS, AST, SYMBOL TABLE, IR, IR (OPTIMIZED), PSEUDOCODE, ASSEMBLY
- **Live Syntax Highlighting** - Real-time code coloring as you type
- **Column-wise Output Formatting** - Professional, readable output display
- **Code Optimization** - Constant folding (AST + IR levels) and dead code elimination
- **Modern GUI** - GitHub-inspired dark theme with professional styling
- **Error Messages** - Meaningful error reports with exact line numbers
- **Complete Compiler Pipeline** - 8-stage compilation architecture

### Architecture Highlights

✅ Lexical Analysis (Lexer)
✅ Syntax Analysis (Parser)  
✅ Semantic Analysis & Type Checking
✅ AST-Level Optimization
✅ Intermediate Code Generation (TAC)
✅ IR-Level Optimization
✅ Code Generation (Pseudocode & Assembly)
✅ Interpretation & Execution

---

## Architecture

### System Design

```
┌─────────────────────────────────────────────────────────────┐
│                     Source Code (.c file)                   │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────────────────────┐
│         LEXER (Lexical Analyzer - lexer.py)                  │
│  Tokenizes input code, identifies keywords, operators, etc.  │
└──────────────────────┬──────────────────────────────────────┘
                       │ (Tokens)
                       ▼
┌──────────────────────────────────────────────────────────────┐
│         PARSER (Syntax Analyzer - parser.py)                 │
│  Builds Abstract Syntax Tree (AST) from tokens              │
└──────────────────────┬──────────────────────────────────────┘
                       │ (AST)
                       ▼
┌──────────────────────────────────────────────────────────────┐
│     SEMANTIC ANALYZER (semantic_analyzer.py)                 │
│  Type checking, variable validation, semantic verification  │
└──────────────────────┬──────────────────────────────────────┘
                       │ (Validated AST)
                       ▼
┌──────────────────────────────────────────────────────────────┐
│         OPTIMIZER (AST Level - optimizer.py)                 │
│  Constant folding, expression simplification at AST level    │
└──────────────────────┬──────────────────────────────────────┘
                       │ (Optimized AST)
                       ▼
┌──────────────────────────────────────────────────────────────┐
│    IR GENERATOR (Intermediate Code - ir_generator.py)        │
│  Generates Three-Address Code (TAC) from AST               │
└──────────────────────┬──────────────────────────────────────┘
                       │ (IR/TAC Code)
                       ▼
┌──────────────────────────────────────────────────────────────┐
│         IR OPTIMIZER (optimizer.py)                          │
│  Dead code elimination, constant folding on IR level         │
└──────────────────────┬──────────────────────────────────────┘
                       │ (Optimized IR)
                       ▼
┌──────────────────────────────────────────────────────────────┐
│      CODE GENERATOR (code_generator.py)                      │
│  Generates Pseudocode and Assembly code from IR             │
└──────────────────────┬──────────────────────────────────────┘
              ┌────────┴────────┐
              ▼                 ▼
    ┌─────────────────┐  ┌──────────────────┐
    │   PSEUDOCODE    │  │  ASSEMBLY CODE   │
    └─────────────────┘  └──────────────────┘
              │
              ▼ (for RUN mode)
┌──────────────────────────────────────────────────────────────┐
│        INTERPRETER (interpreter.py)                          │
│  Executes the AST and produces program output               │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
            ┌─────────────────────┐
            │   PROGRAM OUTPUT    │
            └─────────────────────┘
```

---

## Components

### 1. Lexer (`lexer.py`)
**Tokenizes input source code**

- Identifies keywords, operators, identifiers, numbers, strings
- Tracks line numbers for error reporting
- Handles includes (`#include`)
- Generates token stream with position information

**Key Classes:**
- `Lexer` - Main tokenizer class
  - `tokenize()` - Returns list of tokens
  - `get_line_at_pos()` - Gets line number for error reporting

### 2. Parser (`parser.py`)
**Builds Abstract Syntax Tree (AST)**

- Validates syntax against grammar rules
- Builds hierarchical AST structure
- Tracks includes for semantic analysis
- Provides descriptive error messages

**Key Classes:**
- `Parser` - Syntax analyzer
  - `parse()` - Returns AST (Program node)
  - `statement()` - Parses individual statements
  - `expr()` - Parses expressions with operator precedence

### 3. AST Nodes (`ast_nodes.py`)
**Represents program structure**

- `Program` - Root node
- `Block` - Compound statements
- `Declaration` - Variable declarations
- `Assignment` - Variable assignments
- `PrintfStatement` - Printf calls
- `IfStatement` - Conditional statements
- `WhileStatement` - Loop statements
- `BinaryOp` - Arithmetic/comparison operations
- `Number` - Numeric literals
- `Identifier` - Variable references

### 4. Semantic Analyzer (`semantic_analyzer.py`)
**Validates semantic correctness**

- Type checking
- Variable declaration verification
- Scope validation
- Include requirement checking (#include<stdio.h> for printf)
- Format string validation

**Key Classes:**
- `SemanticAnalyzer` - Semantic validator
  - `analyze()` - Validates AST
  - `visit_*()` - Node-specific validation methods

### 5. IR Generator (`ir_generator.py`)
**Generates Three-Address Code (TAC)**

- Converts AST to intermediate representation
- Generates temporary variables
- Produces labels for control flow
- Implements visitor pattern for AST traversal

**Key Classes:**
- `IRGenerator` - TAC generator
  - `generate()` - Returns list of IR instructions
  - `new_temp()` - Allocates temporary variable
  - `new_label()` - Creates new label
  - `emit()` - Adds instruction to code

### 6. Optimizer (`optimizer.py`)
**Performs code optimizations**

**Two-level optimization:**

1. **AST Level:**
   - Constant folding of expressions
   - Simplification of constant operations

2. **IR Level:**
   - Dead code elimination
   - Constant folding on TAC
   - Removal of unused assignments

**Key Classes:**
- `Optimizer` - Optimization engine
  - `optimize_ast()` - Optimizes AST
  - `optimize_ir()` - Optimizes IR code
  - `_constant_folding()` - Evaluates constant expressions
  - `_dead_code_elimination()` - Removes unused code

### 7. Code Generator (`code_generator.py`)
**Generates pseudocode and assembly**

Generates two output formats:

1. **Pseudocode** - Human-readable representation
2. **Assembly** - Simple x86-like assembly

**Key Classes:**
- `CodeGenerator` - Code generation engine
  - `generate_pseudocode()` - Creates pseudocode
  - `generate_assembly()` - Creates assembly code

### 8. Interpreter (`interpreter.py`)
**Executes AST**

- Maintains variable environment
- Executes statements and expressions
- Handles printf output formatting
- Implements arithmetic and comparison operations

**Key Classes:**
- `Interpreter` - Program executor
  - `run()` - Executes AST
  - `visit_*()` - Node execution methods

### 9. Error Handler (`errors.py`)
**Custom error classes**

- `LexicalError` - Tokenization errors
- `SyntaxError` - Parsing errors
- `SemanticError` - Semantic/type errors
- `RuntimeError` - Execution errors

### 10. GUI (`gui.py`)
**Graphical User Interface**

- Dark theme with cyan accents
- Input code editor
- Multiple output modes
- Real-time compilation
- Styled for professional appearance

**Modes:**
- TOKENS - Display tokenized output
- AST - Display abstract syntax tree
- SYMBOL TABLE - Display variable definitions
- IR - Display intermediate representation
- PSEUDOCODE - Display generated pseudocode
- ASSEMBLY - Display generated assembly
- RUN - Execute program

### 11. Command-Line Interface (`compile.py`)
**Professional CLI compiler**

- File input support
- Multiple compilation modes
- Verbose output option
- Error reporting with line numbers
- Usage help

**Usage:**
```bash
python compile.py [options] [filename]

Options:
    -h, --help              Show help message
    -v, --verbose           Enable verbose output
    -o, --output MODE       Output mode
```

---

## Compilation Stages

### Stage 1: Lexical Analysis
**Input:** Source code string
**Output:** List of tokens with types and positions

Operations:
- Character scanning
- Pattern matching for tokens
- Line number tracking
- Error detection for invalid characters

### Stage 2: Syntax Analysis
**Input:** Token stream
**Output:** Abstract Syntax Tree (AST)

Operations:
- Grammar validation
- Recursive descent parsing
- Error recovery
- Descriptive error messages with line numbers

### Stage 3: Semantic Analysis
**Input:** AST
**Output:** Validated AST with symbol table

Operations:
- Type checking
- Variable declaration verification
- Scope analysis
- Include requirement validation

### Stage 4: AST Optimization
**Input:** AST
**Output:** Optimized AST

Operations:
- Constant expression folding
- Dead code identification

### Stage 5: IR Generation
**Input:** AST
**Output:** Three-Address Code (TAC)

Operations:
- Convert to intermediate form
- Temporary variable allocation
- Label generation
- Instruction emission

### Stage 6: IR Optimization
**Input:** IR Code
**Output:** Optimized IR

Operations:
- Dead code elimination
- Constant folding on IR
- Unused assignment removal

### Stage 7: Code Generation
**Input:** IR Code
**Output:** Pseudocode or Assembly

Operations:
- Register allocation
- Instruction generation
- Label and branch translation

### Stage 8: Execution (Run Mode)
**Input:** AST
**Output:** Program output

Operations:
- Environment setup
- Statement execution
- Expression evaluation
- Output generation

---

## GUI Features

### Modern Interface Design
- **Dark Theme** - GitHub-inspired dark color scheme (#0d1117)
- **Professional Styling** - Cyan accents (#58a6ff) for headers
- **Responsive Layout** - Split-pane editor with input and output
- **Smooth Interactions** - Hover effects and smooth transitions

### 8 Output Modes

1. **RUN** - Execute program and display output
2. **TOKENS** - Lexical analysis with table format (No | Type | Value)
3. **AST** - Abstract syntax tree with hierarchical indentation
4. **SYMBOL TABLE** - Variable definitions in column format (Variable | Type)
5. **IR** - Intermediate representation before optimization
6. **IR (OPTIMIZED)** - Intermediate representation after optimization
7. **PSEUDOCODE** - Human-readable intermediate code
8. **ASSEMBLY** - x86-like assembly code

### Syntax Highlighting

**Input Code Colors (Real-time):**
- Keywords (int, if, while, for, return, printf) → Red (#ff7b72)
- Strings ("...") → Blue (#a5d6ff)
- Numbers → Purple (#d2a8ff)
- Preprocessor (#include) → Orange (#ffa657)
- Comments → Gray (#8b949e)

**Output Colors:**
- Headers → Cyan (#58a6ff, bold)
- Keywords → Red (#ff7b72)
- Identifiers → Light Blue (#79c0ff)
- Types → Red (#ff7b72)
- Numbers → Purple (#d2a8ff)
- Operators → Orange (#ffa657)
- Success Messages → Green (#3fb950)

### Advanced Features
- **Column-wise Formatting** - Clean, tabular output display
- **Scrollable Windows** - Both input and output areas have scrollbars
- **Live Compilation** - Instant results as you change output modes
- **Error Highlighting** - Color-coded error messages
- **Adjustable Window** - Resizable interface (1400x900 default)

```bash
python main.py
```

**Steps:**
1. Enter C code in the input editor
2. Watch syntax highlighting update in real-time
3. Select output mode from dropdown
4. Click "▶ Compile" button
5. View formatted results in output area

### Usage

**Output Modes:**
- **RUN** - Execute and display program output
- **TOKENS** - View lexical analysis in table format
- **AST** - View program structure with indentation
- **SYMBOL TABLE** - View variable definitions
- **IR** - View intermediate code before optimization
- **IR (OPTIMIZED)** - View optimized intermediate code
- **PSEUDOCODE** - View high-level pseudocode
- **ASSEMBLY** - View generated assembly code

### Method 2: Command-Line Interface (CLI)

```bash
# Run with file input
python compile.py program.c

# Verbose output
python compile.py -v program.c

# Specific output mode
python compile.py -o ir program.c
python compile.py -o tokens program.c
python compile.py -o ast program.c

# Show help
python compile.py --help
```

### Method 3: Direct Import

```python
from lexer import Lexer
from parser import Parser
from semantic_analyzer import SemanticAnalyzer
from ir_generator import IRGenerator
from optimizer import Optimizer
from code_generator import CodeGenerator
from interpreter import Interpreter

# Compile and run
code = """
#include<stdio.h>
int main() {
    int x = 10;
    printf("Value: %d\\n", x);
    return 0;
}
"""

lexer = Lexer(code)
tokens = lexer.tokenize()
parser = Parser(tokens, lexer.line_map)
ast = parser.parse()
sem = SemanticAnalyzer(includes=parser.includes)
sem.analyze(ast)
optimizer = Optimizer()
ast = optimizer.optimize_ast(ast)
ir_gen = IRGenerator()
ir = ir_gen.generate(ast)
ir = optimizer.optimize_ir(ir)
code_gen = CodeGenerator()
pseudocode = code_gen.generate_pseudocode(ir)
interp = Interpreter()
output = interp.run(ast)
```

---

## Optimizations

### AST-Level Optimizations

**Constant Folding:**
```c
int x = 5 + 3;  // Optimized to: int x = 8;
int y = 10 * 2; // Optimized to: int y = 20;
int z = x + y;  // Optimized to: int z = 28; (if x, y are constants)
```

**Dead Code Elimination:**
```c
int unused = 10;  // Removed if not used
int used = 5;     // Kept - used in expressions
printf("%d\n", used);
```

### IR-Level Optimizations

**Constant Folding on TAC:**
- Evaluates compile-time constant expressions
- Replaces temporary variables with constant values

**Dead Code Elimination:**
- Removes unused temporary variable assignments
- Keeps assignments used in output or control flow

---

## Features

### Supported Language Constructs

✅ **Data Types**
- `int` - Integer variables
- `float` - Floating-point variables (stored as integers)

✅ **Variables**
- Declaration: `int x;`
- Initialization: `int x = 10;`
- Assignment: `x = 20;`

✅ **Arithmetic Expressions**
- Addition: `a + b`
- Subtraction: `a - b`
- Multiplication: `a * b`
- Division: `a / b`
- Modulo: `a % b`
- Operator precedence: `* / %` before `+ -`

✅ **Comparison Operations**
- Equal: `a == b`
- Not equal: `a != b`
- Less than: `a < b`
- Greater than: `a > b`
- Less or equal: `a <= b`
- Greater or equal: `a >= b`

✅ **Control Flow**
- If statement: `if (condition) { ... }`
- If-else: `if (condition) { ... } else { ... }`
- While loop: `while (condition) { ... }`

✅ **Input/Output**
- Printf: `printf("format", args);` (requires `#include<stdio.h>`)
- Print: `print(expr);` (simplified)

✅ **Programs**
- Main function: `int main() { ... }`
- Return statement: `return value;`
- Include directive: `#include<stdio.h>`

### Output Modes

1. **TOKENS** - Display all tokens from lexer
2. **AST** - Display abstract syntax tree structure
3. **SYMBOL TABLE** - Display variable definitions and types
4. **IR** - Display Three-Address Code
5. **PSEUDOCODE** - Display human-readable pseudocode
6. **ASSEMBLY** - Display assembly-like code
7. **RUN** - Execute program and display output

### Error Detection

✅ **Lexical Errors**
- Unexpected characters
- Invalid string literals

✅ **Syntax Errors**
- Missing semicolons
- Missing parentheses/braces
- Unexpected tokens

✅ **Semantic Errors**
- Undeclared variables
- Variable redeclaration
- Missing includes
- Invalid data types
- Invalid printf format strings

### Optimizations

✅ **Constant Folding**
- Compile-time evaluation: `5 + 3` → `8`
- Works at both AST and IR levels

✅ **Dead Code Elimination**
- Removes unused assignments
- Removes unreachable code after jumps

---

## Error Handling

### Error Messages

All errors include:
- Error type (Lexical/Syntax/Semantic/Runtime)
- Line number where error occurred
- Descriptive message
- Context about what was expected

### Example Errors

```
Line 1: Unexpected character '&'
Line 3: Missing semicolon (;) at end of statement
Line 5: Variable 'x' used before declaration
Line 8: 'printf' requires '#include<stdio.h>' at the top of the program.
Line 10: Expected identifier but found KEYWORD
```

---

## Examples

### Example 1: Simple Arithmetic

```c
#include<stdio.h>
int main() {
    int a = 5;
    int b = 3;
    int c = a + b;
    printf("Sum: %d\n", c);
    return 0;
}
```

Output: `Sum: 8`

### Example 2: Conditional Statement

```c
#include<stdio.h>
int main() {
    int x = 15;
    if (x > 10) {
        printf("x is greater than 10\n");
    } else {
        printf("x is not greater than 10\n");
    }
    return 0;
}
```

Output: `x is greater than 10`

### Example 3: While Loop

```c
#include<stdio.h>
int main() {
    int i = 1;
    while (i <= 3) {
        printf("Iteration: %d\n", i);
        i = i + 1;
    }
    return 0;
}
```

Output:
```
Iteration: 1
Iteration: 2
Iteration: 3
```

### Example 4: Constant Folding

```c
#include<stdio.h>
int main() {
    int result = 10 + 5 * 2;
    printf("Result: %d\n", result);
    return 0;
}
```

**IR (before optimization):**
```
t1 = 5
t2 = 2
t3 = t1 * t2
t4 = 10
t5 = t4 + t3
result = t5
```

**IR (after optimization):**
```
result = 20
```

---

## API Reference

### Lexer

```python
from lexer import Lexer

lexer = Lexer(source_code)
tokens = lexer.tokenize()
line_no = lexer.get_line_at_pos(char_position)
```

### Parser

```python
from parser import Parser

parser = Parser(tokens, line_map)
ast = parser.parse()
```

### Semantic Analyzer

```python
from semantic_analyzer import SemanticAnalyzer

analyzer = SemanticAnalyzer(includes=parser.includes)
analyzer.analyze(ast)
symbols = analyzer.symbols
```

### IR Generator

```python
from ir_generator import IRGenerator

gen = IRGenerator()
ir_code = gen.generate(ast)
```

### Optimizer

```python
from optimizer import Optimizer

opt = Optimizer()
optimized_ast = opt.optimize_ast(ast)
optimized_ir = opt.optimize_ir(ir_code)
```

### Code Generator

```python
from code_generator import CodeGenerator

gen = CodeGenerator()
pseudocode = gen.generate_pseudocode(ir_code)
assembly = gen.generate_assembly(ir_code)
```

### Interpreter

```python
from interpreter import Interpreter

interp = Interpreter()
output = interp.run(ast)
```

---

## Testing

### Test Cases

#### Test 1: Variable Declaration and Assignment
```c
#include<stdio.h>
int main() {
    int x = 10;
    x = 20;
    printf("x = %d\n", x);
    return 0;
}
```
Expected: `x = 20`

#### Test 2: Arithmetic Operations
```c
#include<stdio.h>
int main() {
    int a = 10;
    int b = 3;
    printf("Add: %d\n", a + b);
    printf("Sub: %d\n", a - b);
    printf("Mul: %d\n", a * b);
    printf("Div: %d\n", a / b);
    printf("Mod: %d\n", a % b);
    return 0;
}
```

#### Test 3: Conditional Branching
```c
#include<stdio.h>
int main() {
    int x = 5;
    if (x < 10) {
        printf("Less than 10\n");
    }
    if (x >= 5) {
        printf("Greater or equal to 5\n");
    }
    return 0;
}
```

#### Test 4: Loop Execution
```c
#include<stdio.h>
int main() {
    int i = 0;
    while (i < 5) {
        printf("%d ", i);
        i = i + 1;
    }
    printf("\n");
    return 0;
}
```

#### Test 5: Error Handling
```c
#include<stdio.h>
int main() {
    int x;
    printf("x = %d", x);  // No y declared
    return 0;
}
```
Expected: Error about `y` being undeclared

---

## Project Statistics

- **Total Lines of Code**: ~2000+ (with comments)
- **Executable Code**: ~1500 lines (after cleanup)
- **Core Files**: 11
- **Supported Language Constructs**: 25+
- **Error Types Handled**: 4 (Lexical, Syntax, Semantic, Runtime)
- **Optimization Techniques**: 2 (Constant folding, Dead code elimination)
- **Output Modes**: 8
- **Color Syntax Highlighting**: 8+ unique colors

---

## File Structure

```
C_Compiler_Project/
├── lexer.py                 # Tokenization & scanning
├── parser.py                # Syntax analysis & AST building
├── ast_nodes.py             # AST node definitions
├── semantic_analyzer.py     # Type checking & validation
├── ir_generator.py          # Three-Address Code generation
├── optimizer.py             # AST & IR level optimizations
├── code_generator.py        # Pseudocode & assembly generation
├── interpreter.py           # Program execution engine
├── errors.py                # Custom error classes
├── gui.py                   # Modern GUI with 8 modes
├── main.py                  # Entry point
└── README.md                # Documentation
```

## Clean Code Practices

✅ Removed unnecessary docstrings
✅ Removed redundant comments  
✅ Eliminated dead code
✅ Consistent naming conventions
✅ Proper error handling
✅ Visitor pattern implementation
✅ Modular architecture
✅ Professional code organization

---

## Conclusion

The Mini C Compiler is a production-ready compiler demonstrating professional software engineering. It features an 8-stage compilation pipeline with a beautiful modern GUI, real-time syntax highlighting, and multiple output modes.

**Key Achievements:**
- ✅ Complete compiler pipeline (8 stages)
- ✅ Advanced code optimizations (AST + IR levels)
- ✅ Professional GUI with 8 output modes
- ✅ Comprehensive error handling
- ✅ Real-time syntax highlighting
- ✅ Column-wise output formatting
- ✅ Clean, maintainable codebase
- ✅ GitHub-inspired dark theme

**Perfect For:**
- Learning compiler design
- Understanding language implementation
- Educational projects
- Code optimization study
- Interpreter design patterns

---

**Status:** Complete & Production-Ready ✅
**Language:** Python 3.7+
**GUI Framework:** tkinter (built-in)
**Dependencies:** None (tkinter is bundled with Python)
