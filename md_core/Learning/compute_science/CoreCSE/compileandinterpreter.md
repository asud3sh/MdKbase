# 8 · COMPILERS & INTERPRETERS

A compiler or interpreter translates and executes programs by converting source code into representations that can be analyzed, optimized, and executed by hardware or a runtime environment.

Compiler engineering connects programming languages, formal language theory, algorithms, computer architecture, operating systems, and software optimization.

A modern compiler is not necessarily a single translation step. It is commonly a pipeline of frontends, intermediate representations, optimization passes, code generators, linkers, and runtime components.

## 8.1 Compiler Fundamentals

### What Is a Compiler?

**Definition:** A compiler is a program that translates source code from one representation or language into another, typically preserving the intended program semantics.

A compiler may translate:

- High-level source code into machine code.
- Source code into assembly.
- Source code into bytecode.
- One programming language into another.
- An intermediate representation into a target-specific representation.

### Compiler vs Interpreter

| Dimension | Compiler | Interpreter |
| --- | --- | --- |
| Primary operation | Translates program representation | Executes program through an implementation |
| Translation | Often before execution | Often during execution |
| Output | May produce executable or intermediate code | May produce no standalone executable |
| Runtime | Can execute native code directly | Executes through interpreter/runtime |
| Optimization | Often extensive ahead of execution | May optimize dynamically |
| Startup | May require compilation first | Can begin execution quickly |
| Examples | GCC, Clang, Rust compiler | Traditional AST interpreters |

The distinction is not absolute. Many modern implementations combine compilation and interpretation.

### Compiler, Interpreter, and Hybrid Execution

**Ahead-of-Time (AOT) compilation**

Compile before program execution.

```text
Source Code
    |
    v
Compiler
    |
    v
Machine Code
    |
    v
Executable
    |
    v
Execution
```

**Interpretation**

Execute source or an intermediate representation through an interpreter.

```text
Source Code
    |
    v
Parser
    |
    v
AST / Bytecode
    |
    v
Interpreter
    |
    v
Execution
```

**Just-in-Time (JIT) compilation**

Compile selected code during execution.

```text
Source Code
    |
    v
Frontend
    |
    v
Intermediate Representation
    |
    v
Interpreter / Baseline Execution
    |
    v
Hot Code Detection
    |
    v
Optimizing JIT
    |
    v
Native Machine Code
```

### Compiler Architecture

```text
                 Source Program
                       |
                       v
               +---------------+
               |    Frontend   |
               +---------------+
                       |
              Tokens / AST / Types
                       |
                       v
               +---------------+
               |   Middle-End  |
               +---------------+
                       |
                Intermediate IR
                       |
                       v
               +---------------+
               |    Backend    |
               +---------------+
                       |
                       v
                Object Code
                       |
                       v
                  Linker
                       |
                       v
                  Executable
                       |
                       v
                  Runtime
```

### Compiler Stages

| Stage | Main responsibility |
| --- | --- |
| Preprocessing | Expand macros and process directives |
| Lexical analysis | Convert characters into tokens |
| Parsing | Recognize grammatical structure |
| AST construction | Represent source structure |
| Semantic analysis | Check types, scopes, and meaning |
| IR generation | Convert program into intermediate representation |
| Optimization | Improve representation and execution |
| Code generation | Generate target instructions |
| Assembly | Convert assembly into object code |
| Linking | Resolve external symbols and combine objects |
| Loading | Prepare executable for execution |

Not all languages or toolchains use these stages in exactly this order. Some stages are integrated or repeated.

### Compiler Correctness

A compiler should preserve the observable behavior of a program according to the source language's semantics.

Conceptually:

$$
\operatorname{Behavior}(P)
=
\operatorname{Behavior}(\operatorname{Compile}(P))
$$

This is an idealized statement. Actual correctness depends on the language specification, target architecture, execution environment, and defined behavior of the source program.

### Recall

*Source representation → translation pipeline → executable representation.*

---

## 8.2 Frontend

The frontend analyzes source code and determines its structure and meaning independently of most target-machine details.

It typically includes:

1. Lexical analysis.
2. Syntax analysis.
3. AST construction.
4. Semantic analysis.
5. Initial IR generation.

### 8.2.1 Lexing (Lexical Analysis)

**Definition:** Lexical analysis converts a source character stream into a sequence of tokens.

A lexer is also called a scanner or tokenizer.

### Token types

| Token | Example |
| --- | --- |
| Keyword | `int`, `if`, `return` |
| Identifier | `counter`, `calculate` |
| Integer literal | `42` |
| Floating-point literal | `3.14` |
| String literal | `"hello"` |
| Operator | `+`, `-`, `==` |
| Punctuation | `;`, `,`, `.` |
| Delimiter | `(`, `)`, `{`, `}` |
| Comment | `// explanation` |

### Lexical analysis example

Input:

```c
int x = 42;
```

Tokens:

```text
KEYWORD:int
IDENTIFIER:x
ASSIGN:=
INTEGER_LITERAL:42
SEMICOLON:;
```

### Lexical processing pipeline

```text
Source Characters
       |
       v
Character Classification
       |
       v
Pattern Recognition
       |
       v
Token Construction
       |
       v
Token Stream
```

### Token structure

A token often contains:

```text
Token {
    type
    lexeme
    literal_value
    source_location
}
```

Where:

- `type`: Token category.
- `lexeme`: Actual source text.
- `literal_value`: Interpreted value, when applicable.
- `source_location`: Line, column, or source span.

### Techniques

**Regular expressions**

Define patterns for token classes.

Examples:

```text
Identifier: [A-Za-z_][A-Za-z0-9_]*
Integer:    [0-9]+
Whitespace: [ \t\n]+
```

Real language lexers need additional rules for Unicode identifiers, numeric formats, escapes, comments, and other constructs.

**Finite automata**

A deterministic finite automaton (DFA) can recognize regular token patterns.

```text
        Start
          |
          v
       Letter?
          |
          v
    Identifier State
          |
          v
    Letter / Digit / _
          |
          v
       Continue
```

**Lexer generators**

Tools generate scanners from token specifications.

Examples:

- Lex.
- Flex.
- re2c.
- ANTLR lexer.
- Logos (Rust).

### Longest-match rule

When multiple token patterns match, lexers commonly select the longest valid match.

Example:

```text
Input: >=

Possible tokens:
>
>=

Longest match:
>=
```

Language-specific precedence rules may also determine which token category wins when lengths are equal.

### Lexical lookahead

The lexer may inspect subsequent characters to distinguish tokens.

Example:

```text
=     Assignment
==    Equality
```

### Lexical states

Some languages require context-sensitive lexer modes.

Examples:

- String literals.
- Template strings.
- Embedded languages.
- Interpolated expressions.
- Nested or special comments.

### Lexical errors

- Invalid characters.
- Unterminated strings.
- Malformed numeric literals.
- Invalid escape sequences.
- Unterminated comments.

### Recall

*Characters → tokens.*

---

### 8.2.2 Parsing (Syntax Analysis)

**Definition:** Parsing analyzes the token sequence according to a grammar and constructs a representation of the program's syntactic structure.

A parser determines whether the token sequence follows the language's grammar.

### Grammar fundamentals

A grammar defines the valid structures of a language.

A context-free grammar (CFG) is commonly represented as:

$G=(V,\Sigma,R,S)$

Where:

- $(V)$: Nonterminal symbols.
- $(\Sigma)$: Terminal symbols.
- $(R)$: Production rules.
- $(S)$: Start symbol.

Example grammar:

```text
Expression -> Expression + Term
Expression -> Term

Term -> Term * Factor
Term -> Factor

Factor -> NUMBER
Factor -> ( Expression )
```

This grammar represents arithmetic expressions with multiplication precedence over addition.

### Terminals and nonterminals

**Terminal:** A basic symbol supplied by the token stream.

**Nonterminal:** A grammatical category defined through production rules.

Example:

```text
Expression -> Term + Term
```

`Expression` and `Term` are nonterminals; `+` is a terminal.

### Parsing strategies

| Strategy | Direction | Characteristics | Examples |
| --- | --- | --- | --- |
| Recursive descent | Top-down | Functions correspond to grammar rules | Handwritten parsers |
| LL(1) | Top-down | Left-to-right, leftmost derivation, one-token lookahead | Predictive parsers |
| LL(k) | Top-down | Uses up to k tokens of lookahead | Parser generators |
| Pratt parsing | Top-down | Operator-precedence-driven expression parsing | Many expression parsers |
| LR(0) | Bottom-up | Shift-reduce parsing | LR parser families |
| SLR | Bottom-up | Simplified LR parsing | Parser generators |
| LALR(1) | Bottom-up | Merges compatible LR states | Yacc, Bison |
| Canonical LR(1) | Bottom-up | Uses one-token lookahead with richer states | Bison |
| PEG | Top-down | Ordered choice and parsing expressions | Pest |

### Top-down parsing

Begins with the start symbol and attempts to derive the input.

```text
          Expression
               |
          +----+----+
          |         |
         Term       +
          |
        Factor
          |
        NUMBER
```

### Bottom-up parsing

Starts with tokens and progressively reduces them to higher-level grammar structures.

```text
       Tokens
          |
          v
       Factors
          |
          v
        Terms
          |
          v
     Expressions
          |
          v
     Start Symbol
```

### Important parsing concepts

**Left recursion**

A grammar rule that directly or indirectly references itself on the left.

```text
Expression -> Expression + Term
```

Naive recursive-descent parsers can enter infinite recursion when handling left-recursive grammars.

**Left factoring**

Rewrite grammar rules to remove common prefixes and support predictive parsing.

**Ambiguity**

A grammar is ambiguous if one input can have multiple distinct parse trees.

**Operator precedence**

Determines which operators bind more tightly.

**Associativity**

Determines grouping when operators have equal precedence.

Example:

```text
a + b * c

Equivalent grouping:
a + (b * c)
```

### Parse tree vs AST

**Parse tree:** Contains the detailed grammar derivation, including many syntactic symbols.

**AST:** Removes unnecessary grammar details and represents meaningful program constructs.

### Error recovery

Common strategies:

- Panic-mode recovery.
- Phrase-level recovery.
- Error productions.
- Synchronization tokens.
- Insertion or deletion of likely missing tokens.

A parser may synchronize at delimiters such as semicolons or closing braces to continue reporting errors instead of stopping at the first problem.

### Parser tools

- ANTLR.
- Bison.
- Yacc.
- Menhir.
- Tree-sitter.
- Pest.
- PEG.js.
- Chumsky.

### Recall

*Tokens → grammatical structure.*

---

### 8.2.3 Abstract Syntax Trees (AST)

**Definition:** An Abstract Syntax Tree is a hierarchical representation of a program that preserves meaningful syntactic structure while omitting unnecessary grammatical details.

### Common AST nodes

- Program.
- Module.
- Declaration.
- Function.
- Parameter.
- Variable.
- Assignment.
- Expression.
- Binary operation.
- Unary operation.
- Conditional.
- Loop.
- Return statement.
- Function call.
- Literal.

### Example

Source:

```text
x = 1 + 2 * 3
```

AST:

```text
Assign
├── Var(x)
└── Add
    ├── Num(1)
    └── Mul
        ├── Num(2)
        └── Num(3)
```

The AST represents multiplication as a child of addition, preserving operator precedence.

### AST vs Parse Tree

| Dimension | Parse Tree | AST |
| --- | --- | --- |
| Purpose | Represent grammatical derivation | Represent program structure |
| Grammar details | Preserved | Usually removed |
| Punctuation | Often included | Usually omitted |
| Size | Usually larger | Usually smaller |
| Main use | Parsing and grammar analysis | Semantic analysis, optimization, tools |

### AST construction

```text
Token Stream
     |
     v
   Parser
     |
     v
Grammar Productions
     |
     v
AST Node Creation
     |
     v
 Abstract Syntax Tree
```

### AST traversal

Common traversal strategies:

**Preorder**

Visit node before its children.

**Postorder**

Visit children before the node.

**Inorder**

Visit left subtree, node, right subtree; particularly useful for binary trees.

**Visitor pattern**

Separate AST traversal logic from AST node definitions.

### AST uses

- Type checking.
- Scope resolution.
- Code generation.
- Static analysis.
- Refactoring.
- Code formatting.
- Syntax highlighting.
- Language servers.
- Automated transformations.
- Program synthesis.

### AST transformations

An AST can be transformed into another AST while preserving or intentionally changing program behavior.

Examples:

- Simplifying expressions.
- Desugaring high-level syntax.
- Inlining functions.
- Replacing syntactic constructs with lower-level operations.

### Concrete Syntax Tree (CST)

A CST preserves more syntactic detail than an AST, often including punctuation, whitespace, and comments.

CSTs are especially useful for:

- Source-to-source transformations.
- Code formatting.
- Refactoring tools.
- IDEs.
- Preserving comments and formatting.

Tree-sitter is widely used for incremental concrete syntax tree parsing.

### Recall

*AST = structured representation of program syntax.*

---

### 8.2.4 Semantic Analysis

**Definition:** Semantic analysis checks whether a syntactically valid program satisfies the language's semantic rules.

A program can have valid syntax but invalid meaning.

### Main tasks

**1. Type checking**

Ensure operations are compatible with their operand types.

Example:

```c
int x = "hello";
```

The assignment is syntactically recognizable but semantically invalid in a strictly type-checked context.

**2. Scope resolution**

Determine which declaration an identifier refers to.

**3. Symbol table management**

Track declarations, types, visibility, and other information associated with identifiers.

**4. Definite assignment**

Check whether variables are assigned before being used, according to the language's rules.

**5. Control-flow analysis**

Analyze:

- Reachability.
- Return paths.
- Unreachable statements.
- Loop behavior.
- Branch conditions.

**6. Access checking**

Ensure access to private, protected, or otherwise restricted members is permitted.

**7. Declaration checking**

Validate function signatures, variable declarations, imports, and other declarations.

**8. Overload resolution**

Determine which function or operator implementation applies to an expression.

### Symbol tables

A symbol table stores information about program identifiers.

Example:

| Identifier | Kind | Type | Scope |
| --- | --- | --- | --- |
| `x` | Variable | Integer | Function |
| `calculate` | Function | Integer → Integer | Module |
| `MAX` | Constant | Integer | Global |

### Symbol table operations

- Insert declaration.
- Lookup identifier.
- Update symbol metadata.
- Enter scope.
- Exit scope.
- Detect duplicate declarations.
- Resolve shadowed identifiers.

### Scope representation

```text
Global Scope
    |
    +---- Module Scope
             |
             +---- Function Scope
                      |
                      +---- Block Scope
```

### Type checking

Type checking verifies whether expressions and operations satisfy the language's type rules.

Example:

```text
Integer + Integer -> Integer

String + String -> String
```

The exact rules are language-dependent.

### Type inference

The compiler derives types from expressions and context rather than requiring explicit annotations everywhere.

Example:

```text
x = 10
```

A compiler may infer that `x` is an integer.

### Static semantics

Rules that can be checked without executing the program, such as:

- Type compatibility.
- Declaration rules.
- Scope restrictions.
- Some control-flow constraints.

### Dynamic semantics

Describe how a program behaves during execution.

Examples:

- Evaluation of expressions.
- Function calls.
- State transitions.
- Exception propagation.

### Semantic errors

- Undefined variables.
- Duplicate declarations.
- Invalid type operations.
- Invalid function calls.
- Incorrect argument counts.
- Unreachable code where prohibited.
- Missing required return values.
- Invalid access to restricted members.

### Recall

*Syntax determines structure; semantics determines whether the structure is meaningful.*

---

### 8.2.5 Name Resolution, Type Systems, and Static Analysis

These concepts are closely related to semantic analysis and deserve separate attention in modern compiler engineering.

#### Name resolution

Maps identifier uses to their declarations.

```text
Declaration:
    int count;

Usage:
    count = count + 1;
       |        |
       +--------+
       Bound to declaration
```

Important concepts:

- Lexical scope.
- Shadowing.
- Imports.
- Namespaces.
- Module resolution.
- Qualified names.
- Overloading.
- Generic instantiation.

#### Type checking

A compiler may use:

- Structural typing.
- Nominal typing.
- Subtyping.
- Type inference.
- Unification.
- Constraint solving.
- Flow-sensitive typing.
- Dataflow-based type refinement.

#### Static analysis

Analyzes code without executing it.

Examples:

- Nullability analysis.
- Definite assignment.
- Taint analysis.
- Constant propagation.
- Reachability analysis.
- Uninitialized-variable detection.
- Resource-lifetime analysis.
- Potential division-by-zero detection.

#### Abstract interpretation

A mathematical framework for analyzing program behavior using abstract representations of program states.

Instead of tracking every concrete value, an analyzer tracks properties such as:

- Value ranges.
- Possible null values.
- Sign information.
- Constant values.
- Resource states.

Example:

```text
Concrete values:
    x = 1, 2, 3, 4, 5

Abstract value:
    x ∈ [1, 5]
```

Abstract interpretation is foundational to many static analyzers and compiler optimizations.

**Recall:** *Resolve names, infer/check types, and analyze possible behavior.*

---

## 8.3 Middle-End

The middle-end transforms the frontend's program representation into an optimized intermediate representation.

It generally attempts to remain independent of the final target architecture.

### 8.3.1 Intermediate Representation (IR)

**Definition:** An intermediate representation is a structured representation of a program used between source-language analysis and target-code generation.

### Why IR exists

Without IR, every source language would require a direct translation implementation for every target architecture.

IR provides a reusable intermediate layer.

```text
       Source Language A
               |
               v
          Frontend A
               |
               v
              IR
               |
               v
           Backend
               |
               v
          Target CPU


       Source Language B
               |
               v
          Frontend B
               |
               v
              IR
               |
               v
           Backend
               |
               v
          Target CPU
```

### Common IR forms

**1. Abstract syntax tree**

A structured representation close to the source language.

**2. Three-address code**

Each instruction performs a simple operation, commonly with at most three address-like operands.

Example:

```text
t1 = b * c
t2 = a + t1
x = t2
```

**3. Control-flow graph**

Represents basic blocks and possible control transfers.

**4. Static Single Assignment (SSA)**

Each variable is assigned exactly once.

**5. Stack-based bytecode**

Uses an operand stack for computations.

**6. Register-based bytecode**

Uses virtual registers as operands.

**7. Low-level machine IR**

Represents operations closer to target instructions.

### Three-address code

Example:

```text
x = a + b * c
```

Translation:

```text
t1 = b * c
t2 = a + t1
x = t2
```

Advantages:

- Simple instruction structure.
- Easy optimization.
- Explicit temporary values.
- Straightforward code generation.

### Static Single Assignment (SSA)

**Definition:** SSA is an IR form in which each variable is assigned exactly once.

When multiple control-flow paths assign a value, SSA uses a phi function to select the appropriate incoming definition.

Example before SSA:

```text
if condition:
    x = 10
else:
    x = 20

y = x + 1
```

SSA representation:

```text
if condition:
    x1 = 10
else:
    x2 = 20

x3 = phi(x1, x2)
y1 = x3 + 1
```

The `phi` operation selects the value associated with the control-flow path taken.

### SSA benefits

- Simplifies dataflow analysis.
- Makes definitions and uses explicit.
- Supports constant propagation.
- Supports dead-code elimination.
- Helps register allocation.
- Enables many optimization passes.

### Control-Flow Graph (CFG)

A CFG represents possible execution paths through a program.

```text
          Entry
            |
            v
        Condition
         /     \
       True    False
        |        |
        v        v
      Block A  Block B
        |        |
        +----+---+
             |
             v
           Merge
             |
             v
            Exit
```

### Basic block

A basic block is a straight-line sequence of instructions with:

- One entry point.
- One exit point.
- No internal branching except at the end.

### Dataflow analysis

Compiler analyses often propagate information across a CFG.

Examples:

- Reaching definitions.
- Live variable analysis.
- Available expressions.
- Constant propagation.
- Reaching constants.

### Common IR systems

| IR | Characteristics |
| --- | --- |
| LLVM IR | Typed, SSA-based, low-level |
| GCC GIMPLE | Simplified compiler representation |
| JVM bytecode | Stack-oriented virtual machine instructions |
| WebAssembly | Structured portable instruction format |
| MLIR | Extensible multi-level IR infrastructure |
| SPIR-V | Intermediate representation for graphics and compute |
| Cranelift IR | IR designed for code generation and JIT use |

### Recall

*IR is the bridge between source semantics and target execution.*

---

### 8.3.2 Optimization Fundamentals

**Definition:** Compiler optimization transforms program representations to improve execution characteristics while preserving required observable behavior.

Optimization may target:

- Execution speed.
- Memory consumption.
- Code size.
- Power consumption.
- Compilation time.
- Cache efficiency.
- Parallel execution.
- Energy efficiency.

### Correctness requirement

An optimization must preserve the language-defined observable behavior.

This is called semantics preservation.

Some transformations require assumptions about:

- Integer overflow.
- Floating-point rounding.
- Exceptions.
- Memory aliasing.
- Concurrency.
- Undefined behavior.
- I/O ordering.

### Optimization categories

#### Local optimization

Applied within a basic block or small region.

**Constant folding**

Evaluate constant expressions at compile time.

```text
Before:
x = 2 + 3

After:
x = 5
```

**Constant propagation**

Replace variables with known constant values.

```text
Before:
a = 10
b = a + 5

After:
a = 10
b = 15
```

**Dead-code elimination**

Remove computations that cannot affect observable behavior.

```text
Before:
x = 10
x = 20
print(x)

After:
x = 20
print(x)
```

**Common subexpression elimination (CSE)**

Reuse a previously computed expression when doing so is valid.

```text
Before:
a = x * y
b = x * y

After:
t = x * y
a = t
b = t
```

**Algebraic simplification**

Apply valid mathematical or language-specific simplifications.

```text
x * 1 -> x
x + 0 -> x
```

Such transformations must respect language semantics, particularly floating-point and overflow behavior.

#### Global optimization

Applies across multiple basic blocks or functions.

**Loop-invariant code motion**

Move computations outside a loop when their values do not change across iterations.

```text
Before:

for i in range(n):
    x = a * b
    result[i] = x + i

After:

x = a * b

for i in range(n):
    result[i] = x + i
```

**Loop unrolling**

Replicate loop bodies to reduce loop-control overhead and expose instruction-level parallelism.

**Loop fusion**

Combine adjacent loops when dependencies and semantics permit.

**Loop interchange**

Change nested loop ordering to improve locality or execution.

**Loop vectorization**

Convert scalar loop operations into SIMD operations.

**Inlining**

Replace a function call with the function body.

**Tail-call optimization**

Transform certain tail-position calls into jumps or equivalent operations, where supported.

#### Interprocedural optimization

Optimizes across function boundaries.

Examples:

- Interprocedural constant propagation.
- Function specialization.
- Dead-function elimination.
- Function cloning.
- Whole-program analysis.
- Link-time optimization.

### Optimization example

Original:

```c
int calculate(int a, int b) {
    int x = a * 2;
    int y = b * 2;
    int z = x + y;
    return z;
}
```

Possible simplified form:

```c
int calculate(int a, int b) {
    return 2 * (a + b);
}
```

Whether the transformation is valid depends on integer overflow rules and the language's defined semantics.

### Optimization levels

Typical compiler optimization levels:

| Level | General purpose |
| --- | --- |
| `-O0` | Minimal optimization; useful for debugging |
| `-O1` | Basic optimization |
| `-O2` | Broad performance optimization |
| `-O3` | More aggressive optimization |
| `-Os` | Optimize for size |
| `-Oz` | More aggressive size optimization in supporting compilers |
| `-Ofast` | Enables transformations that may relax strict language or numerical guarantees |

Exact behavior differs by compiler and version.

### Trade-offs

| Optimization | Potential benefit | Potential cost |
| --- | --- | --- |
| Inlining | Removes call overhead | Code-size growth |
| Unrolling | Reduces loop overhead | Larger instruction footprint |
| Vectorization | Higher throughput | Alignment and remainder handling |
| LTO | Cross-module optimization | Longer link time |
| Constant propagation | Removes unnecessary computation | Analysis overhead |
| Specialization | Better target-specific performance | More generated code |

### Optimization correctness and undefined behavior

Compilers may exploit undefined behavior to make optimizations.

For example, in a language where signed integer overflow is undefined, the compiler may assume that a defined execution does not overflow.

This is one reason why compiler optimization can expose bugs that appear to work in unoptimized builds.

### Recall

*Optimization improves implementation while preserving required semantics.*

---

### 8.3.3 Loop and Memory Optimizations

Loops are important optimization targets because they often dominate program execution time.

### Loop transformations

**Loop unrolling**

```text
Original:
for i = 0 to 7:
    process(i)

Unrolled:
process(0)
process(1)
process(2)
process(3)
process(4)
process(5)
process(6)
process(7)
```

**Loop fusion**

Combine loops with compatible iteration spaces.

**Loop fission**

Split a loop into multiple loops to improve parallelism or locality.

**Loop interchange**

Swap the nesting order of loops.

**Loop tiling / blocking**

Process data in smaller blocks to improve cache locality.

**Loop vectorization**

Use vector instructions to process multiple elements per instruction.

### Memory-related optimization

- Cache-aware data layout.
- Alignment.
- Prefetching.
- Alias analysis.
- Load/store elimination.
- Redundant memory access elimination.
- Scalar replacement.
- Memory coalescing.
- Register promotion.

### Alias analysis

Determines whether two references or pointers may refer to the same memory location.

Example:

```text
p -> Memory A
q -> Memory B
```

If the compiler can prove that `p` and `q` do not alias, it may safely reorder or eliminate certain memory operations.

### Memory-to-register promotion

A compiler may replace repeated memory access with a value held in a register when the semantics permit.

### Auto-vectorization

The compiler detects loops that can be executed using SIMD instructions.

```text
Scalar:

a[0] + b[0]
a[1] + b[1]
a[2] + b[2]
a[3] + b[3]

Vector:

[a0 a1 a2 a3]
        +
[b0 b1 b2 b3]
        =
[c0 c1 c2 c3]
```

### Recall

*Loop optimization improves repeated work; memory optimization improves data movement.*

---

## 8.4 Backend

The backend translates optimized IR into target-specific instructions.

It must understand the target architecture's:

- Instruction set.
- Register organization.
- Calling convention.
- Memory model.
- ABI.
- Instruction constraints.
- Pipeline characteristics.
- Vector extensions.

### Backend pipeline

```text
       Optimized IR
            |
            v
     Instruction Selection
            |
            v
      Register Allocation
            |
            v
     Instruction Scheduling
            |
            v
       Machine IR
            |
            v
       Code Emission
            |
            v
      Assembly / Object
```

### 8.4.1 Instruction Selection

**Definition:** Instruction selection maps IR operations to instructions supported by the target processor.

Example:

```text
IR:
t1 = a + b

Target instruction:
ADD R1, R2, R3
```

The actual instruction format depends on the target architecture.

### Selection strategies

- Tree pattern matching.
- Dynamic programming.
- Instruction templates.
- Table-driven selection.
- DAG covering.
- Target-specific lowering.

### Instruction selection challenges

- Different instruction sets support different operations.
- Complex instructions may combine several IR operations.
- Some instructions require particular registers.
- Instruction selection must consider code size and latency.
- Addressing modes affect instruction choice.

### Recall

*Choose target instructions for IR operations.*

---

### 8.4.2 Register Allocation

**Definition:** Register allocation assigns program values to a limited number of physical CPU registers.

When available registers are insufficient, some values must be stored in memory. This is called spilling.

### Why register allocation matters

Registers are generally faster to access than main memory.

Efficient allocation reduces:

- Memory loads.
- Memory stores.
- Instruction count.
- Execution latency.

### Interference graph

Two variables interfere if their live ranges overlap and they cannot share the same physical register.

```text
Variable A ----- Variable B
     |                |
     |                |
Variable C ----- Variable D
```

The graph is colored so adjacent nodes receive different register colors.

If the target has $(k)$ available registers, the allocator attempts to color the graph with $(k)$ colors.

### Graph-coloring allocation

Typical steps:

1. Perform liveness analysis.
2. Construct interference graph.
3. Simplify graph where possible.
4. Select and assign registers.
5. Identify uncolorable values.
6. Spill selected values.
7. Rewrite instructions and repeat if necessary.

### Linear-scan allocation

A faster algorithm commonly used in JIT compilers.

Basic process:

1. Compute live intervals.
2. Sort intervals by start position.
3. Track available registers.
4. Allocate registers to active intervals.
5. Spill intervals when necessary.

### Register spilling

```text
Register Pressure
       |
       v
Insufficient Registers
       |
       v
Select Value to Spill
       |
       v
Store Value to Memory
       |
       v
Reload When Needed
```

### Additional techniques

- Live-range splitting.
- Register coalescing.
- Rematerialization.
- Spill-cost estimation.
- Register-class constraints.
- Calling-convention-aware allocation.

### Recall

*Assign live values to physical registers; spill when necessary.*

---

### 8.4.3 Instruction Scheduling

**Definition:** Instruction scheduling reorders instructions to improve processor utilization while preserving dependencies and required semantics.

### Instruction dependencies

**Data dependency**

An instruction requires a result produced by another instruction.

**Control dependency**

Execution depends on a branch or control-flow decision.

**Memory dependency**

Operations access potentially overlapping memory locations.

### Scheduling goals

- Hide instruction latency.
- Reduce pipeline stalls.
- Expose instruction-level parallelism.
- Improve throughput.
- Respect resource constraints.

### Example

```text
Original:

A = LOAD memory
B = ADD A, 1
C = LOAD other_memory
D = MULTIPLY C, 2
```

Potential schedule:

```text
A = LOAD memory
C = LOAD other_memory
B = ADD A, 1
D = MULTIPLY C, 2
```

The independent load may execute while the first load is pending, subject to target and dependency constraints.

### Scheduling approaches

- List scheduling.
- Modulo scheduling.
- Software pipelining.
- Trace scheduling.
- Machine-specific scheduling.
- Post-register-allocation scheduling.

### Recall

*Reorder independent instructions to use the processor efficiently.*

---

### 8.4.4 Peephole Optimization

**Definition:** Peephole optimization examines small sequences of generated instructions and replaces inefficient patterns with equivalent, more efficient ones.

### Common transformations

- Remove redundant moves.
- Eliminate unnecessary jumps.
- Replace instruction sequences with shorter instructions.
- Simplify arithmetic operations.
- Remove unreachable instruction sequences.
- Combine operations using specialized instructions.

Example:

```text
Before:
MOV R1, R2
MOV R2, R1

After:
No operation, if semantically redundant
```

The actual validity of the transformation depends on register effects, flags, and instruction semantics.

### Recall

*Optimize small instruction windows.*

---

### 8.4.5 Target-Specific Code Generation

A backend must adapt to target-specific details.

### Common target architectures

- x86-64.
- ARM64 / AArch64.
- RISC-V.
- PowerPC.
- GPU instruction sets.
- Embedded microcontroller instruction sets.

### Target-specific considerations

| Concern | Description |
| --- | --- |
| ISA | Available machine instructions |
| Registers | Number and types of registers |
| ABI | Binary interface conventions |
| Calling convention | Function argument and return rules |
| Alignment | Memory and instruction alignment requirements |
| Endianness | Byte ordering |
| SIMD | Vector instruction support |
| Atomic operations | Hardware synchronization capabilities |
| Instruction latency | Time required for operations |
| Cache architecture | Memory hierarchy characteristics |

### Recall

*Generate code that matches the target machine.*

---

## 8.5 Assembly, Object Files, Linkers, and Loaders

### 8.5.1 Assembly

**Definition:** Assembly is a human-readable representation of machine instructions.

An assembler translates assembly language into machine-code object files.

### Assembly example

```asm
MOV R1, 10
MOV R2, 20
ADD R3, R1, R2
```

The corresponding machine encoding depends on the target ISA.

### Assembler responsibilities

- Instruction encoding.
- Symbol processing.
- Address calculation.
- Relocation generation.
- Directive handling.
- Object-file creation.

### Assembler types

**One-pass assembler**

Processes source in a single main pass, with mechanisms for unresolved references.

**Two-pass assembler**

- Pass 1: Build symbol table and determine addresses.
- Pass 2: Generate machine code and resolve references.

### Macro assemblers

Support macro definitions and expansion within assembly source.

### Recall

*Assembly → machine-code object representation.*

---

### 8.5.2 Object Files

**Definition:** An object file contains compiled machine code and associated metadata that can be linked into an executable or library.

### Common sections

| Section | Purpose |
| --- | --- |
| `.text` | Executable instructions |
| `.data` | Initialized writable data |
| `.bss` | Zero-initialized or uninitialized static data |
| `.rodata` | Read-only data |
| `.symtab` | Symbol table |
| `.strtab` | String table |
| Relocation sections | Address-fixup information |
| Debug sections | Debugging metadata |

Exact section names and formats depend on the platform.

### Object-file formats

- ELF: Common on Linux and many Unix-like systems.
- PE/COFF: Common on Windows.
- Mach-O: Used by Apple operating systems.
- WebAssembly object formats and toolchain-specific intermediate objects.

### Symbols

A symbol represents a named entity such as:

- Function.
- Global variable.
- Static object.
- External reference.

### Symbol types

- Local symbols.
- Global symbols.
- Weak symbols.
- Undefined symbols.
- Defined symbols.

### Recall

*Object files contain machine code, symbols, and relocation metadata.*

---

### 8.5.3 Linkers

**Definition:** A linker combines object files and libraries into an executable or another linked artifact.

### Main responsibilities

**Symbol resolution**

Match references to symbol definitions.

**Relocation**

Adjust addresses or instruction references based on final placement.

**Section layout**

Arrange code and data sections.

**Library resolution**

Include required library functionality or references.

**Dead-code elimination**

Remove unused sections or functions when safe and supported.

### Linking process

```text
 Object File A       Object File B
      |                   |
      +---------+---------+
                |
                v
             Linker
                |
       +--------+--------+
       |                 |
       v                 v
  Symbol Resolution  Relocation
       |                 |
       +--------+--------+
                |
                v
          Executable
```

### Static linking

Library code is incorporated into the linked output.

Advantages:

- Fewer runtime library dependencies.
- More predictable deployment.
- Potentially easier distribution.

Disadvantages:

- Larger executables.
- Updates may require relinking.
- Duplicate library code across applications.

### Dynamic linking

External shared libraries are referenced and loaded at runtime or through dynamic loading mechanisms.

Examples:

- `.so` on Linux.
- `.dll` on Windows.
- `.dylib` on macOS.

Advantages:

- Shared code among applications.
- Smaller executable files.
- Libraries can be updated independently within compatibility constraints.

Disadvantages:

- Runtime dependencies.
- Version conflicts.
- Deployment complexity.
- Dynamic loading attack surface.

### Link-time optimization (LTO)

LTO allows optimization across compilation units during linking.

It may enable:

- Cross-module inlining.
- Interprocedural analysis.
- Dead-code elimination.
- Better constant propagation.
- Whole-program specialization.

### Position-independent code (PIC)

Code designed to execute correctly regardless of its load address.

It is commonly used for shared libraries and supports address-space layout randomization.

### Recall

*Linker = combine object files, resolve symbols, and relocate addresses.*

---

### 8.5.4 Loaders

**Definition:** A loader prepares an executable for execution by establishing its memory mappings, loading required components, and transferring control to the program's entry point.

### Loader responsibilities

- Map executable segments into memory.
- Load shared libraries.
- Perform required relocations.
- Initialize runtime state.
- Set up stack and process arguments.
- Prepare environment variables.
- Transfer control to startup code.

### Typical process startup

```text
       Executable
           |
           v
       OS Loader
           |
           v
    Map Program Segments
           |
           v
    Load Shared Libraries
           |
           v
    Initialize Runtime
           |
           v
      Program Entry
           |
           v
         main()
```

In many systems, `main()` is not the actual machine-level entry point. Runtime startup code performs initialization first.

### Dynamic loader

A dynamic loader resolves external shared-library dependencies and prepares the program to use them.

### Lazy vs eager binding

**Lazy binding:** Resolve certain external symbols when they are first used.

**Eager binding:** Resolve required symbols before program execution proceeds.

### Recall

*Loader prepares the executable and transfers control to it.*

---

## 8.6 Runtime Systems and Virtual Machines

A runtime system provides the environment required to execute a program.

It may include:

- Memory management.
- Garbage collection.
- Exception handling.
- Thread scheduling.
- Dynamic linking.
- Type information.
- Reflection.
- JIT compilation.
- Standard libraries.
- Security checks.

### 8.6.1 Runtime Environment

**Definition:** A runtime environment provides services and mechanisms required by a program while it executes.

### Common runtime components

```text
              Runtime
                 |
     +-----------+-----------+
     |           |           |
     v           v           v
  Memory      Scheduler    Exceptions
  Manager
     |
     +-----------+-----------+
                 |
                 v
            Libraries
                 |
                 v
            Execution Engine
```

### Native vs managed execution

**Native execution**

Program code executes directly as machine instructions, typically under operating-system process management.

**Managed execution**

A runtime controls or supervises important aspects of execution, such as:

- Memory management.
- Type safety.
- Exceptions.
- Threading.
- JIT compilation.

Managed execution does not necessarily mean every operation is interpreted.

### Recall

*Runtime = services supporting program execution.*

---

### 8.6.2 Virtual Machines

**Definition:** A virtual machine is an abstract execution environment that provides a defined instruction set and execution model independent of a particular physical processor.

### Main types

**1. Process virtual machine**

Provides an execution environment for an individual application or runtime.

Examples:

- JVM.
- CLR.
- WebAssembly runtime.

**2. System virtual machine**

Provides a virtualized hardware environment capable of running an operating system.

Examples:

- KVM.
- VMware.
- Hyper-V.

Compiler and interpreter discussions primarily concern process virtual machines.

### Stack-based VM

Operands are stored on an evaluation stack.

Example:

```text
iload_1
iload_2
iadd
istore_3
```

Conceptual execution:

```text
Push local_1
Push local_2
Add top two values
Store result in local_3
```

### Register-based VM

Instructions explicitly reference virtual registers.

Conceptual example:

```text
ADD R3, R1, R2
```

### Stack vs register VM

| Dimension | Stack-based | Register-based |
| --- | --- | --- |
| Operand specification | Implicit stack | Explicit registers |
| Instruction size | Often compact | May be larger |
| Instruction count | Can be higher | Can be lower |
| Interpreter dispatch | Stack-oriented | Register-oriented |
| Examples | JVM, many bytecodes | Lua VM, Dalvik historically |

CPython uses a stack-based bytecode execution model, although its internal bytecode and execution architecture evolve between versions.

### VM components

- Instruction decoder.
- Execution engine.
- Operand stack or virtual registers.
- Local-variable storage.
- Heap.
- Runtime metadata.
- Exception mechanism.
- Garbage collector, where applicable.

### Recall

*Virtual machine = abstract instruction execution environment.*

---

### 8.6.3 Bytecode

**Definition:** Bytecode is an intermediate instruction representation designed for execution by a virtual machine or runtime.

### Characteristics

- More compact and structured than source code.
- Usually independent of physical machine instructions.
- May include type or runtime metadata.
- Can be interpreted or compiled.
- Can support runtime verification and sandboxing.

### Examples

| Bytecode / IR | Runtime or ecosystem |
| --- | --- |
| JVM bytecode | Java Virtual Machine |
| CLR CIL | .NET Common Language Runtime |
| CPython bytecode | CPython |
| WebAssembly | WebAssembly runtimes |
| Dalvik bytecode | Android's historical Dalvik VM |

### Bytecode execution

```text
Source
  |
  v
Compiler
  |
  v
Bytecode
  |
  +--------+
  |        |
  v        v
Interpreter JIT
  |        |
  +----+---+
       |
       v
   Execution
```

### Bytecode verification

A runtime may validate bytecode before execution.

Checks can include:

- Instruction validity.
- Operand types.
- Stack consistency.
- Control-flow correctness.
- Access restrictions.
- Resource and memory safety constraints.

### Recall

*Bytecode is an intermediate instruction format for a runtime.*

---

### 8.6.4 Garbage Collection Implementation

**Definition:** Garbage collection automatically reclaims memory occupied by objects that are no longer reachable according to the collector's object-liveness rules.

### Memory-management terminology

**Mutator:** Application code that allocates and modifies objects.

**Collector:** Runtime component that identifies and reclaims unused objects.

**Root set:** References considered starting points for reachability analysis.

Roots commonly include:

- Stack references.
- Global references.
- Runtime handles.
- Registers and runtime-managed references.

### Mark-Sweep

1. Mark reachable objects.
2. Sweep unmarked objects.
3. Reclaim their memory.

```text
Heap
 |
 v
Mark Reachable Objects
 |
 v
Identify Unmarked Objects
 |
 v
Reclaim Unmarked Memory
```

Advantages:

- Conceptually simple.
- Does not necessarily move objects.

Disadvantages:

- Can cause fragmentation.
- May require substantial pauses in stop-the-world implementations.

### Mark-Compact

1. Mark reachable objects.
2. Identify live objects.
3. Move objects together.
4. Update references.
5. Reclaim unused space.

Advantages:

- Reduces fragmentation.
- Improves allocation locality.

Disadvantages:

- Object movement and pointer updating introduce costs.
- Not every object or runtime can be moved freely.

### Copying Collection

1. Divide memory into regions.
2. Copy live objects from one region to another.
3. Discard the old region.

Advantages:

- Fast allocation in the destination region.
- Naturally compacts live objects.

Disadvantages:

- Requires suitable memory organization.
- May require extra space.

### Generational Collection

Based on the observation that many objects die young.

Common regions:

- Young generation.
- Old generation.
- Sometimes additional intermediate generations.

```text
        Allocation
            |
            v
       Young Generation
            |
       Surviving Objects
            |
            v
       Promotion / Aging
            |
            v
       Old Generation
```

Young objects are collected frequently; older objects are collected less frequently.

### Generational hypothesis

Many programs allocate large numbers of short-lived objects. Generational collectors exploit this behavior to reduce collection cost.

### Concurrent GC

The collector performs some work concurrently with application execution.

### Incremental GC

The collector divides collection work into smaller steps to reduce individual pause durations.

### Parallel GC

Multiple collector threads cooperate to perform collection work.

### GC trade-offs

| Property | Consideration |
| --- | --- |
| Throughput | Total application work completed |
| Pause time | Duration application threads are stopped |
| Memory overhead | Additional space needed by collector |
| Fragmentation | Unused gaps between allocated regions |
| Allocation latency | Time needed to allocate objects |
| Predictability | Variation in pause and allocation behavior |

### Reference counting

An alternative or complementary memory-management mechanism.

Each object maintains a count of references. When the count reaches zero, its memory can be reclaimed.

**Advantages:**

- Often prompt reclamation.
- Can support deterministic cleanup patterns.

**Disadvantages:**

- Reference-update overhead.
- Cyclic references require additional handling.
- Atomic reference counting can be expensive in concurrent systems.

### Recall

*GC identifies unreachable objects and reclaims their memory.*

---

### 8.6.5 Just-in-Time Compilation (JIT)

**Definition:** JIT compilation translates selected code into machine code during program execution.

It combines portability and runtime flexibility with native execution performance.

### Why JIT?

A runtime can collect execution information and optimize frequently executed code based on observed behavior.

### JIT pipeline

```text
           Bytecode
              |
              v
          Interpreter
              |
              v
       Execution Profiling
              |
              v
        Hot Code Detection
              |
              v
         Baseline JIT
              |
              v
       Optimizing Compiler
              |
              v
         Native Code
```

### Main techniques

**Hot path detection**

Identify frequently executed functions, loops, or code regions.

**Tiered compilation**

Use multiple execution tiers.

Example:

```text
Bytecode
   |
   v
Interpreter
   |
   v
Baseline Compiler
   |
   v
Optimizing Compiler
   |
   v
Optimized Native Code
```

**Speculative optimization**

Optimize based on assumptions about observed behavior.

Example:

- A function frequently receives integer values.
- The JIT generates an integer-specialized version.
- Runtime guards verify assumptions.

**Deoptimization**

Return to a less specialized execution mode when assumptions are invalidated.

**Inline caching**

Cache information about method or property access patterns to speed up repeated operations.

### JIT optimization examples

- Function inlining.
- Type specialization.
- Escape analysis.
- Loop optimization.
- Dead-code elimination.
- Bounds-check elimination.
- Devirtualization.

### Examples

- HotSpot JVM.
- V8 JavaScript engine.
- SpiderMonkey.
- PyPy.
- .NET RyuJIT.
- GraalVM.

### JIT challenges

- Compilation overhead.
- Warm-up time.
- Code-cache management.
- Deoptimization complexity.
- Memory usage.
- Security implications of executable-memory generation.

### AOT vs JIT

| Dimension | AOT | JIT |
| --- | --- | --- |
| Compilation | Before execution | During execution |
| Runtime profiling | Usually unavailable to compiler | Can use live profiling |
| Startup | May be faster at runtime | Can require warm-up |
| Optimization | Based on static information | Can use observed behavior |
| Deployment | Native or precompiled artifact | Runtime compiler may be required |
| Predictability | Often more predictable | Depends on runtime behavior |

### Recall

*JIT compiles selected code while the application is running.*

---

### 8.6.6 Interpreter Design

**Definition:** An interpreter executes a program representation directly through an execution engine rather than requiring all operations to be translated into standalone native machine code first.

### Interpreter architectures

**1. AST interpreter**

Walks the AST and evaluates nodes recursively.

```text
AST
 |
 v
Interpreter
 |
 +---- Evaluate Expression
 |
 +---- Execute Statement
 |
 +---- Call Function
 |
 v
Result
```

Advantages:

- Simple architecture.
- Easy to prototype.
- Direct relationship to source syntax.

Disadvantages:

- Repeated tree traversal overhead.
- Can be slower than bytecode execution.

**2. Bytecode interpreter**

Executes bytecode instructions through a dispatch loop.

```text
Instruction Pointer
        |
        v
   Fetch Opcode
        |
        v
   Decode Opcode
        |
        v
   Execute Handler
        |
        v
   Update State
        |
        +---- Repeat
```

Advantages:

- Compact execution representation.
- Lower overhead than repeatedly interpreting complex AST nodes in many implementations.
- Easy integration with JIT compilation.

**3. Switch-based interpreter**

Uses a switch statement to dispatch instruction handlers.

**4. Direct-threaded interpreter**

Uses instruction-handler addresses or related dispatch techniques to reduce dispatch overhead.

**5. Register-based interpreter**

Uses virtual registers instead of an operand stack.

**6. Stack-based interpreter**

Uses an operand stack to represent expression evaluation.

### Interpreter optimizations

- Opcode specialization.
- Inline caching.
- Superinstructions.
- Adaptive bytecode.
- Quickening.
- Efficient dispatch.
- JIT integration.

### Superinstructions

Combine frequently occurring instruction sequences into a single specialized instruction.

Example:

```text
Original:
LOAD
LOAD
ADD
STORE

Combined:
LOAD_ADD_STORE
```

The combined instruction can reduce dispatch overhead.

### Quickening

Replace generic bytecode operations with specialized operations after runtime information becomes available.

### Recall

*An interpreter fetches, decodes, and executes program instructions.*

---

## 8.7 Compiler Toolchains and Infrastructure

### 8.7.1 GCC

**Definition:** GNU Compiler Collection is a compiler system supporting multiple programming languages and target architectures.

### Components

- GCC frontend components.
- GIMPLE intermediate representation.
- Tree optimizers.
- RTL (Register Transfer Language).
- Target-specific backends.
- Assembler integration.
- Linker integration.

### GCC pipeline

```text
Source
  |
  v
Frontend
  |
  v
GIMPLE
  |
  v
Tree Optimization
  |
  v
RTL
  |
  v
Register Allocation
  |
  v
Target Backend
  |
  v
Assembly
```

### Supported languages

- C.
- C++.
- Fortran.
- Ada.
- Go, through GCC-related implementations.
- Other language frontends in the GCC ecosystem.

### Important GCC options

```bash
gcc -E source.c
gcc -S source.c
gcc -c source.c
gcc source.c -o program
gcc -O2 source.c -o program
gcc -g source.c -o program
```

Meaning:

- `-E`: Preprocess only.
- `-S`: Generate assembly.
- `-c`: Generate object file.
- `-O2`: Enable optimization.
- `-g`: Include debugging information.

### Recall

*GCC = multi-language compiler collection with multiple IR stages.*

---

### 8.7.2 LLVM

**Definition:** LLVM is a modular compiler infrastructure providing reusable intermediate representations, optimization passes, code-generation components, and related tooling.

LLVM is not simply one compiler. It is an ecosystem of libraries and tools.

### Main components

| Component | Responsibility |
| --- | --- |
| Clang | C, C++, Objective-C frontend |
| LLVM IR | Common intermediate representation |
| LLVM optimizer | Optimization passes |
| LLVM backend | Target-specific machine-code generation |
| LLD | Linker |
| LLDB | Debugger |
| MLIR | Extensible multi-level IR infrastructure |
| TableGen | Generates compiler descriptions and related structures |
| ORC JIT | JIT compilation infrastructure |

### LLVM pipeline

```text
C / C++ / Other Languages
            |
            v
          Clang
            |
            v
         LLVM IR
            |
            v
      Optimization Passes
            |
            v
      Target Backend
            |
            v
       Machine Code
```

### LLVM IR characteristics

- SSA-based.
- Typed instruction representation.
- Explicit control flow.
- Target-independent at the IR level.
- Designed for analysis and optimization.
- Supports metadata and intrinsics.

### LLVM IR example

```llvm
define i32 @add(i32 %a, i32 %b) {
entry:
    %sum = add i32 %a, %b
    ret i32 %sum
}
```

### LLVM strengths

- Modular architecture.
- Reusable compiler infrastructure.
- Multiple target architectures.
- Large optimization ecosystem.
- Strong JIT support.
- Extensive developer tooling.

### Recall

*LLVM provides reusable infrastructure for compiler construction and optimization.*

---

### 8.7.3 MLIR

**Definition:** Multi-Level Intermediate Representation (MLIR) is an extensible compiler infrastructure designed to represent programs at multiple abstraction levels.

It addresses a limitation of traditional compiler pipelines: a single low-level IR may lose domain-specific information too early.

### Why MLIR?

Different domains have different useful abstractions.

Examples:

- Tensor operations.
- Linear algebra.
- GPU computation.
- Loop transformations.
- Hardware description.
- High-level language constructs.

MLIR allows these representations to coexist and progressively lower toward machine-specific operations.

### Conceptual pipeline

```text
High-Level Program
       |
       v
Domain-Specific IR
       |
       v
Tensor / Linear Algebra IR
       |
       v
Loop / Affine IR
       |
       v
GPU / Vector IR
       |
       v
LLVM IR
       |
       v
Machine Code
```

### Important concepts

**Dialect**

A collection of operations, types, and attributes representing a particular domain or abstraction.

**Operation**

A computational unit in the IR.

**Region**

A nested sequence of operations.

**Block**

A sequence of operations with defined control-flow structure.

**Lowering**

Transforming a higher-level representation into a lower-level representation.

**Canonicalization**

Simplifying and standardizing IR operations.

### Applications

- TensorFlow/XLA-related compilation.
- Machine learning.
- GPU compilation.
- Hardware design.
- Scientific computing.
- Domain-specific compilers.

### Recall

*MLIR supports multiple abstraction levels within a compiler pipeline.*

---

### 8.7.4 Compiler Construction Tools

| Tool | Purpose |
| --- | --- |
| Flex | Lexical analyzer generation |
| Bison | Parser generation |
| ANTLR | Lexer and parser generation |
| Tree-sitter | Incremental parsing and syntax trees |
| LLVM | Compiler infrastructure |
| MLIR | Multi-level compiler IR |
| GCC | Compiler collection |
| QBE | Small compiler backend |
| Cranelift | Code-generation infrastructure |
| LLD | Linker |
| NASM | x86 assembler |
| GNU Assembler | Assembly translation |
| SPIR-V Tools | SPIR-V processing and validation |

### Language-server infrastructure

Modern language tooling often relies on:

- ASTs.
- Incremental parsing.
- Symbol indexes.
- Type information.
- Semantic tokens.
- Diagnostics.
- Code actions.

The Language Server Protocol (LSP) allows editors to communicate with language-specific tooling through a standardized protocol.

### Recall

*Compiler infrastructure consists of reusable frontends, IRs, backends, and developer tools.*

---

## 8.8 WebAssembly and Portable Execution

### 8.8.1 WebAssembly (Wasm)

**Definition:** WebAssembly is a portable binary instruction format designed for safe, efficient execution across supported environments.

It was initially designed for web execution but is now used in other runtime environments as well.

### Core properties

- Compact binary representation.
- Structured instruction format.
- Language-independent compilation target.
- Validation before execution.
- Sandboxed execution model.
- Portable execution semantics.
- Support for runtime-managed linear memory.

### Compilation pipeline

```text
C / C++ / Rust / Other Languages
                |
                v
             Compiler
                |
                v
           WebAssembly
                |
                v
          Wasm Runtime
                |
                v
         Host Environment
```

### Important concepts

**Module**

A compiled WebAssembly unit containing code and associated declarations.

**Function**

A callable unit of WebAssembly code.

**Linear memory**

A contiguous, byte-addressable memory region exposed to Wasm code.

**Table**

A runtime structure holding references, commonly used for indirect calls.

**Import**

A function, memory, table, or global value supplied by the host environment.

**Export**

A module entity made available to the host.

**Host function**

A function implemented by the surrounding environment and exposed to Wasm.

### WASM execution model

WebAssembly uses a structured instruction format with:

- Value types.
- Functions.
- Locals.
- Operand stack.
- Control-flow constructs.
- Memory operations.
- Tables.
- Imports and exports.

### WebAssembly security

The sandbox restricts direct access to host resources. Access is generally mediated by explicitly provided imports and runtime capabilities.

However, Wasm is not automatically immune to all vulnerabilities:

- Application logic can still be insecure.
- Imported host functions can expose unsafe capabilities.
- Resource exhaustion is possible.
- Runtime implementation vulnerabilities remain possible.

### WASI

WebAssembly System Interface provides standardized interfaces for interacting with host capabilities outside a browser.

It supports use cases such as:

- Command-line applications.
- Server-side execution.
- Edge workloads.
- Sandboxed plugins.

### WebAssembly Component Model

The Component Model aims to support interoperable, composable WebAssembly components with defined interfaces and resource interactions.

Important ideas:

- Interface types.
- Component composition.
- Language interoperability.
- Resource management.
- Canonical ABI.

### Uses

- Browser applications.
- Sandboxed plugins.
- Edge computing.
- Serverless workloads.
- Portable command-line tools.
- Blockchain execution environments.
- Embedded and constrained runtimes.

### Recall

*WebAssembly = portable, validated, sandbox-oriented execution format.*

---

## 8.9 Domain-Specific Compilers

**Definition:** A domain-specific compiler translates programs expressed in a specialized language or representation into optimized executable forms for a particular problem domain.

### 8.9.1 SQL Query Compilers

Database engines compile declarative SQL queries into executable query plans.

### Query-processing pipeline

```text
SQL Query
    |
    v
Parser
    |
    v
Logical Query Plan
    |
    v
Query Optimizer
    |
    v
Physical Query Plan
    |
    v
Execution Engine
    |
    v
Result
```

### Optimization techniques

- Predicate pushdown.
- Projection pushdown.
- Join reordering.
- Index selection.
- Query rewriting.
- Cost-based optimization.
- Cardinality estimation.
- Common subexpression elimination.

### Logical vs physical plans

**Logical plan:** Describes relational operations.

**Physical plan:** Specifies how operations are implemented.

Example:

```text
Logical:
    Filter
       |
    Join
       |
     Tables

Physical:
    Index Scan
       |
    Hash Join
       |
     Result
```

### Recall

*SQL compiler transforms declarative queries into execution plans.*

---

### 8.9.2 Regular Expression Compilers

**Definition:** A regex compiler translates a regular-expression pattern into an executable matching representation.

### Typical pipeline

```text
Regex Pattern
      |
      v
   Parser
      |
      v
     AST
      |
      v
  NFA Construction
      |
      v
 Optional DFA Conversion
      |
      v
   Matcher
```

### Automata

**NFA:** Nondeterministic finite automaton.

**DFA:** Deterministic finite automaton.

### Common construction methods

- Thompson's construction.
- Subset construction.
- DFA minimization.

### Regex implementation strategies

- Backtracking engines.
- NFA-based engines.
- DFA-based engines.
- Hybrid engines.

Backtracking engines support many practical regex features but can suffer catastrophic backtracking with poorly designed patterns.

DFA-based matching can provide predictable linear-time matching for regular-language features, but constructing or maintaining a DFA may require significant memory.

### Recall

*Regex compiler converts patterns into automata or matching instructions.*

---

### 8.9.3 Tensor and Machine-Learning Compilers

**Definition:** Tensor compilers translate high-level tensor computations and computational graphs into optimized execution for CPUs, GPUs, and specialized accelerators.

### Pipeline

```text
High-Level ML Program
         |
         v
   Computational Graph
         |
         v
      Graph IR
         |
         v
    Optimization
         |
         v
   Kernel Generation
         |
         v
 CPU / GPU / Accelerator
```

### Common optimizations

- Operator fusion.
- Constant folding.
- Common subexpression elimination.
- Memory planning.
- Layout transformation.
- Kernel specialization.
- Loop tiling.
- Vectorization.
- Parallelization.
- Precision reduction where permitted.

### Operator fusion

Combine multiple operations into a single kernel or execution unit.

```text
Separate:

Input
  |
  v
Multiply
  |
  v
Add
  |
  v
Activation
  |
  v
Output

Fused:

Input
  |
  v
Combined Kernel
  |
  v
Output
```

Potential benefits:

- Fewer kernel launches.
- Reduced intermediate memory traffic.
- Better accelerator utilization.

### Compiler ecosystems

- XLA.
- MLIR.
- TVM.
- Triton.
- IREE.
- TensorRT.
- Glow.
- OpenVINO.

### Recall

*Tensor compilers optimize mathematical computation for heterogeneous hardware.*

---

### 8.9.4 Shader and GPU Compilers

**Definition:** Shader compilers translate graphics and compute shader languages into target-specific GPU instructions or intermediate representations.

### Pipeline

```text
GLSL / HLSL / WGSL
          |
          v
       Frontend
          |
          v
        Shader IR
          |
          v
      Optimization
          |
          v
      GPU Backend
          |
          v
      GPU Program
```

### Shader types

- Vertex shader.
- Fragment / pixel shader.
- Geometry shader.
- Tessellation shader.
- Compute shader.
- Mesh shader.
- Ray-tracing shaders.

### Common optimization techniques

- Dead-code elimination.
- Constant folding.
- Instruction scheduling.
- Register allocation.
- Precision optimization.
- Loop optimization.
- Resource access optimization.
- Shader specialization.

### Shader intermediate representations

- SPIR-V.
- DXIL.
- NIR.
- Target-specific GPU IR.

### Applications

- Graphics rendering.
- Scientific computing.
- General-purpose GPU computation.
- Simulation.
- Machine learning.
- Image processing.

### Recall

*Shader compiler translates GPU-oriented programs into hardware-specific execution.*

---

### 8.9.5 Hardware Description Language Compilers and Synthesis

**Definition:** Hardware synthesis tools transform hardware descriptions into circuit-level implementations.

Unlike ordinary software compilation, the output is not necessarily a sequential instruction stream. It can describe physical digital hardware.

### Pipeline

```text
RTL Source
    |
    v
Elaboration
    |
    v
High-Level Synthesis / Logic Synthesis
    |
    v
Boolean Optimization
    |
    v
Technology Mapping
    |
    v
Netlist
    |
    v
Place and Route
    |
    v
Physical Design
```

### Languages

- Verilog.
- SystemVerilog.
- VHDL.
- Chisel.
- Bluespec.

### Important concepts

**RTL**

Register Transfer Level: describes registers, combinational logic, and data movement.

**Elaboration**

Resolves parameters, generates module instances, and builds the design hierarchy.

**Logic synthesis**

Converts behavioral or RTL descriptions into logical structures.

**Technology mapping**

Maps logical structures to cells or hardware resources supported by a target technology.

**Formal equivalence checking**

Checks whether two hardware representations satisfy an equivalence relationship.

### Recall

*Hardware synthesis transforms descriptions into implementable digital circuits.*

---

## 8.10 Advanced Compiler Analysis

### 8.10.1 Control-Flow Analysis

**Definition:** Control-flow analysis determines the possible paths through a program.

It is based heavily on control-flow graphs.

### Main concepts

- Basic blocks.
- Branches.
- Loops.
- Dominators.
- Post-dominators.
- Natural loops.
- Strongly connected components.
- Reachability.

### Dominator

A node (d) dominates node (n) if every path from the entry node to (n) passes through (d).

### Post-dominator

A node (p) post-dominates node (n) if every path from (n) to program exit passes through (p).

### Applications

- SSA construction.
- Dead-code elimination.
- Loop analysis.
- Code motion.
- Control-dependence analysis.

### Recall

*Analyze which execution paths are possible.*

---

### 8.10.2 Dataflow Analysis

**Definition:** Dataflow analysis computes information about program values and properties by propagating facts through a control-flow graph.

### Common analyses

| Analysis | Purpose |
| --- | --- |
| Reaching definitions | Determine which assignments may reach a point |
| Live variable analysis | Determine whether values may be used later |
| Available expressions | Identify computations already performed |
| Constant propagation | Track known constants |
| Definite assignment | Determine whether values are initialized |
| Taint analysis | Track potentially untrusted data |
| Nullability analysis | Track possible null references |

### Liveness example

```text
x = 10
y = x + 2
print(y)
```

`x` is live between its assignment and its use in `y = x + 2`.

### Dataflow equations

A common forward analysis uses:

$$
IN[B] = \bigcup_{P \in Pred(B)} OUT[P]
$$

$$
OUT[B] = GEN[B] \cup (IN[B] - KILL[B])
$$

Where:

- $(IN[B])$: Facts entering block $(B)$.
- $(OUT[B])$: Facts leaving block $(B)$.
- $(GEN[B])$: Facts generated by block $(B)$.
- $(KILL[B])$: Facts invalidated by block $(B)$.

The exact equations vary by analysis.

### Fixed-point computation

Analyses repeatedly propagate information until no relevant facts change.

This is called reaching a fixed point.

### Recall

*Dataflow analysis propagates program facts through control flow.*

---

### 8.10.3 Alias and Escape Analysis

**Alias analysis**

Determines whether two expressions may refer to the same memory location.

**Escape analysis**

Determines whether an object or reference may outlive a particular scope or become visible outside a local context.

### Escape analysis applications

- Stack allocation of suitable objects.
- Scalar replacement.
- Lock elimination.
- Allocation elimination.
- Improved lifetime management.

### Scalar replacement

Replace a composite object with independent scalar values when safe.

### Recall

*Alias analysis studies shared references; escape analysis studies object lifetime and visibility.*

---

### 8.10.4 Program Slicing

**Definition:** Program slicing identifies statements that may affect a particular value or behavior.

### Types

**Backward slice**

Find statements that influence a selected value or statement.

**Forward slice**

Find statements potentially affected by a selected statement.

### Example

```text
a = 10
b = 20
c = a + 5
d = b * 2
print(c)
```

The backward slice of `print(c)` includes:

- `a = 10`
- `c = a + 5`
- `print(c)`

It does not need the statements that only determine `d`.

### Applications

- Debugging.
- Security analysis.
- Program understanding.
- Regression analysis.
- Test selection.

### Recall

*Program slicing isolates statements relevant to a selected computation.*

---

### 8.10.5 Taint Analysis

**Definition:** Taint analysis tracks how potentially untrusted or sensitive data flows through a program.

### Main concepts

| Concept | Meaning |
| --- | --- |
| Source | Origin of data |
| Tainted value | Value marked as potentially untrusted |
| Propagation | Transfer of taint through operations |
| Sanitizer | Operation that removes or restricts taint under defined conditions |
| Sink | Sensitive operation receiving data |
| Taint rule | Policy describing propagation or restrictions |

### Example

```text
HTTP Input
    |
    v
User-Controlled Data
    |
    v
String Concatenation
    |
    v
SQL Query
    |
    v
Database
```

A taint analyzer may identify that untrusted HTTP input reaches a SQL execution sink without an appropriate parameterization or validation boundary.

### Applications

- SQL injection detection.
- Command injection detection.
- Cross-site scripting analysis.
- Secret-flow analysis.
- Information-flow security.

### Recall

*Track untrusted data from sources to sensitive sinks.*

---

## 8.11 Debugging, Profiling, and Compiler Diagnostics

Compiler toolchains provide more than executable generation. They also support program inspection and performance analysis.

### 8.11.1 Debug Information

**Definition:** Debug information maps generated machine instructions and runtime locations back to source-level constructs.

Common information:

- Source file and line mappings.
- Variable locations.
- Function names.
- Type information.
- Scope information.
- Inlining information.

### DWARF

A widely used debugging information format in Unix-like toolchains.

### PDB

A debugging database format commonly used in Windows development.

### Recall

*Debug metadata connects machine execution to source code.*

---

### 8.11.2 Debuggers

A debugger allows developers to inspect and control program execution.

### Common features

- Breakpoints.
- Conditional breakpoints.
- Watchpoints.
- Step into.
- Step over.
- Step out.
- Stack inspection.
- Register inspection.
- Memory inspection.
- Variable inspection.
- Thread inspection.

### Tools

- GDB.
- LLDB.
- Visual Studio Debugger.
- WinDbg.
- Delve.

### Recall

*Debugger = inspect and control execution.*

---

### 8.11.3 Profilers

**Definition:** A profiler measures program behavior to identify performance bottlenecks.

### Profiling types

| Type | Purpose |
| --- | --- |
| CPU profiling | Identify CPU-intensive functions |
| Memory profiling | Measure allocation and memory usage |
| Heap profiling | Analyze heap allocation patterns |
| I/O profiling | Analyze storage and network activity |
| Sampling | Periodically inspect execution |
| Instrumentation | Insert measurement operations |
| Tracing | Record events and execution relationships |

### Tools

- `perf`.
- Valgrind.
- Instruments.
- Visual Studio Profiler.
- Intel VTune.
- Linux `bpftrace`.
- Tracy.
- flamegraph tooling.

### Flame graphs

A flame graph visualizes stack traces collected during profiling.

Wider frames represent greater aggregate sampled cost, not necessarily longer individual calls.

### Recall

*Profile first; optimize measured bottlenecks.*

---

### 8.11.4 Compiler Warnings and Sanitizers

**Warnings**

Identify suspicious or potentially incorrect code.

Examples:

- Unused variables.
- Implicit conversions.
- Uninitialized values.
- Suspicious comparisons.
- Missing return statements.

**Sanitizers**

Detect certain classes of errors during instrumented execution.

| Sanitizer | Detects |
| --- | --- |
| AddressSanitizer | Many memory-access errors |
| UndefinedBehaviorSanitizer | Selected undefined behaviors |
| MemorySanitizer | Uses of uninitialized memory |
| ThreadSanitizer | Data races |
| LeakSanitizer | Memory leaks |

Sanitizer support and coverage depend on the compiler, platform, and runtime.

### Recall

*Warnings identify suspicious code; sanitizers detect runtime errors.*

---

## 8.12 Compiler Correctness and Verified Compilation

### 8.12.1 Compiler Correctness

**Definition:** A compiler is correct when the compiled program preserves the behavior required by the source language semantics.

### Correctness challenges

- Integer overflow.
- Floating-point behavior.
- Memory aliasing.
- Undefined behavior.
- Concurrency.
- Exception handling.
- Calling conventions.
- ABI compatibility.
- Hardware-specific instructions.
- Optimization assumptions.

### Translation validation

Rather than proving the entire compiler correct, translation validation checks that a particular compilation result preserves the semantics of its input.

```text
Source Program
      |
      v
   Compiler
      |
      v
Compiled Program
      |
      v
Translation Validator
      |
      v
Equivalent?
```

### Recall

*Verify that compilation preserves intended behavior.*

---

### 8.12.2 Formally Verified Compilers

**Definition:** A formally verified compiler is developed with mathematical specifications and proofs establishing properties of its translation process.

### CompCert

CompCert is a formally verified compiler for a substantial subset of C.

Its correctness proof is developed using the Coq proof assistant.

The central goal is to establish semantic preservation across compiler transformations.

### Other formal approaches

- Verified compiler passes.
- Translation validation.
- Proof-producing compilation.
- Verified intermediate representations.
- Mechanized operational semantics.
- Compiler refinement proofs.

### Proof-carrying code

A code producer supplies a proof or certificate that a consumer can verify before accepting the code.

The concept can support:

- Safety.
- Policy compliance.
- Type correctness.
- Resource constraints.
- Execution restrictions.

### Limitations

Formal verification of a compiler does not automatically prove:

- The source program implements the intended requirements.
- The hardware is correct.
- The operating system is correct.
- External libraries are correct.
- The specification is complete.
- The compiled program is free from every security issue.

### Recall

*Formal verification provides mathematical evidence about compiler correctness.*

---

## 8.13 Compiler Security

Compiler toolchains are part of the software supply chain and can introduce or expose security risks.

### 8.13.1 Compiler Attack Surface

Potential targets:

- Compiler frontend.
- Parser.
- Macro expansion.
- Optimization passes.
- Code generator.
- Assembler.
- Linker.
- Package manager.
- Build scripts.
- Compiler plugins.
- JIT engine.
- Runtime.
- Binary distribution.

### Compiler security threats

**Malicious compiler**

A compromised compiler may silently inject malicious behavior into generated programs.

**Build-system compromise**

A malicious build script or dependency can modify the compilation process.

**Dependency substitution**

An attacker supplies a malicious package or library under a trusted name.

**JIT exploitation**

Vulnerabilities in runtime code generation or executable-memory management may permit code execution.

**Compiler bug exploitation**

A compiler defect may generate unsafe machine code or miscompile security-sensitive logic.

### 8.13.2 Trustworthy Build Techniques

- Reproducible builds.
- Pinned compiler versions.
- Dependency integrity verification.
- Signed compiler distributions.
- Build isolation.
- Hermetic builds.
- Compiler and linker hardening.
- Binary provenance.
- Software bills of materials.
- Independent build verification.

### Reproducible builds

A build is reproducible when the same source, toolchain, and defined build environment produce equivalent or identical artifacts under the project's reproducibility criteria.

### Diverse double compilation

A technique for investigating compiler trust by compiling a compiler with independently trusted compiler implementations and comparing results.

It is associated with defenses against the trusting-trust problem.

### Recall

*The compiler, build system, and toolchain are part of the trusted computing base.*

---

## 8.14 Cross-Compilation and Embedded Compiler Toolchains

**Definition:** Cross-compilation produces executable code for a target architecture different from the architecture on which compilation occurs.

### Host vs target

| Term | Meaning |
| --- | --- |
| Build machine | Machine where compilation is performed |
| Host machine | Machine where the compiler itself runs |
| Target machine | Machine for which generated code is intended |

In common cross-compilation workflows, the host and build machine are the same, while the target differs.

### Example

```text
Development Machine:
    x86-64 Linux
          |
          v
    Cross Compiler
          |
          v
    ARM64 Executable
          |
          v
    ARM64 Device
```

### Cross-compilation toolchain components

- Cross compiler.
- Target assembler.
- Target linker.
- Target standard library.
- Target headers.
- Sysroot.
- Target ABI.
- Target runtime libraries.

### Important concepts

**Sysroot**

A directory tree containing target headers and libraries used during compilation and linking.

**ABI compatibility**

The generated binary must conform to the target's application binary interface.

**Target triple**

A structured identifier describing architecture, vendor, operating system, and environment.

Example:

```text
aarch64-unknown-linux-gnu
```

### Embedded compiler concerns

- Limited RAM and flash.
- Startup code.
- Linker scripts.
- Interrupt handlers.
- Memory-mapped registers.
- Hardware-specific instructions.
- RTOS integration.
- Bootloaders.
- Position-independent or fixed-address code.
- Floating-point ABI.
- Real-time execution constraints.

### Linker scripts

Specify how sections are mapped into target memory.

Example conceptual layout:

```text
Flash:
+----------------------+
| Vector Table         |
| Program Code         |
| Read-only Constants  |
+----------------------+

RAM:
+----------------------+
| Initialized Data     |
| Zero-initialized     |
| Heap                 |
| Stack                |
+----------------------+
```

### Recall

*Cross-compilation generates code for a different target environment.*

---

## 8.15 Language Implementation Strategies

Programming languages may use several execution strategies, often in combination.

### 8.15.1 Native Compilation

Source code is translated into machine instructions for a particular target architecture.

Examples:

- C with GCC or Clang.
- Rust with rustc and LLVM.
- C++ with GCC, Clang, or MSVC.

### 8.15.2 Bytecode Compilation

Source code is compiled into a portable instruction representation.

Examples:

- Java.
- C#.
- Kotlin/JVM.
- Python bytecode.

### 8.15.3 Transpilation

**Definition:** Transpilation converts source code into another source language or language version at a similar abstraction level.

Examples:

- TypeScript → JavaScript.
- Modern JavaScript → older JavaScript.
- JSX → JavaScript.
- Sass → CSS.

### 8.15.4 Interpretation

Source code or an intermediate representation is executed by an interpreter.

Examples:

- Traditional shell interpreters.
- AST-based language implementations.
- Bytecode interpreters.

### 8.15.5 JIT Compilation

Frequently executed portions are compiled during execution.

### 8.15.6 Hybrid Implementations

Combine:

- Source compilation.
- Bytecode.
- Interpretation.
- Runtime profiling.
- JIT compilation.
- AOT compilation.

### Language implementation comparison

| Language / Ecosystem | Common implementation approach |
| --- | --- |
| C | Native AOT compilation |
| C++ | Native AOT compilation |
| Rust | Native AOT compilation |
| Java | Bytecode + JVM interpretation/JIT, with AOT options |
| C# | CIL + CLR JIT, with AOT options |
| Python CPython | Bytecode interpretation |
| PyPy | Bytecode execution with JIT |
| JavaScript V8 | Multi-tier interpretation/compilation |
| Go | Native compilation |
| WebAssembly | Validated bytecode with interpreter/JIT/AOT runtimes |

A language specification and a particular language implementation are different things. The same language can have multiple execution implementations.

### Recall

*Languages define semantics; implementations choose execution strategies.*

---

## 8.16 Build Systems and Compilation Workflows

### 8.16.1 Build Systems

**Definition:** A build system automates the process of transforming source code and dependencies into executable artifacts.

### Responsibilities

- Dependency tracking.
- Compilation.
- Linking.
- Code generation.
- Testing.
- Packaging.
- Incremental builds.
- Parallel builds.
- Artifact caching.

### Common build systems

| Tool | Common use |
| --- | --- |
| Make | General-purpose build automation |
| CMake | Cross-platform build configuration |
| Ninja | Fast low-level build execution |
| Bazel | Reproducible and scalable builds |
| Buck2 | Large-scale build systems |
| Meson | Modern build configuration |
| Cargo | Rust build and package management |
| Gradle | JVM and Android build systems |
| Maven | Java project builds |
| MSBuild | Microsoft build infrastructure |

### Build graph

```text
        Source A
           |
           v
        Object A
           |
           +------+
                  |
        Source B  |
           |      |
           v      |
        Object B  |
           |      |
           +------+
                |
                v
              Link
                |
                v
           Executable
```

### Incremental builds

Only rebuild components affected by changed inputs.

### Dependency graph

A build system models dependencies between:

- Source files.
- Generated files.
- Libraries.
- Build commands.
- Compiler configurations.
- Output artifacts.

### Hermetic builds

A hermetic build attempts to make all relevant inputs explicit and isolate the build from uncontrolled environmental dependencies.

### Recall

*Build systems automate and coordinate compilation dependencies.*

---

### 8.16.2 Compilation Workflow for C

```text
source.c
   |
   v
Preprocessor
   |
   v
Expanded Source
   |
   v
Compiler
   |
   v
Assembly
   |
   v
Assembler
   |
   v
Object File
   |
   v
Linker
   |
   v
Executable
```

Example commands:

```bash
gcc -E main.c -o main.i
gcc -S main.i -o main.s
gcc -c main.s -o main.o
gcc main.o -o main
```

These stages can also be invoked through a single compiler command.

### Compilation workflow for Rust

```text
Rust Source
    |
    v
Parsing / Expansion
    |
    v
HIR
    |
    v
MIR
    |
    v
LLVM IR
    |
    v
Machine Code
    |
    v
Linking
    |
    v
Executable
```

The exact internal pipeline depends on compiler version and configuration.

### Compilation workflow for Java

```text
Java Source
    |
    v
javac
    |
    v
JVM Bytecode
    |
    v
Class Loading
    |
    v
Bytecode Verification
    |
    v
JVM Execution
    |
    v
JIT Compilation
    |
    v
Native Code
```

### Compilation workflow for Python CPython

```text
Python Source
     |
     v
Parser / Compiler
     |
     v
Code Object / Bytecode
     |
     v
CPython Interpreter
     |
     v
Execution
```

CPython's bytecode format and interpreter implementation are version-specific and can change.

### Recall

*Different languages use different frontend, IR, backend, and runtime combinations.*

---

## 8.17 Advanced Compiler Research and Emerging Directions

Compiler engineering continues to evolve in response to heterogeneous hardware, AI workloads, security requirements, and increasingly complex language ecosystems.

### 8.17.1 MLIR-Centered Multi-Level Compilation

A major direction is representing programs through multiple intermediate abstractions.

Benefits:

- Preserve domain-specific information longer.
- Support specialized optimization.
- Reuse compiler infrastructure.
- Lower programs gradually.
- Support heterogeneous targets.

Applications:

- Tensor compilation.
- GPU code generation.
- Hardware synthesis.
- Scientific computing.
- Embedded accelerators.

### 8.17.2 AI-Assisted Compiler Optimization

Machine learning is increasingly investigated as a way to improve compiler decisions.

Potential applications:

- Inlining decisions.
- Register allocation.
- Instruction scheduling.
- Code-size optimization.
- Loop transformation selection.
- Compiler parameter tuning.
- Hardware mapping.
- Optimization-pass ordering.

**Important distinction:** AI-assisted optimization can suggest or select compiler strategies, but correctness must remain grounded in compiler semantics and validation.

### 8.17.3 LLM-Based Compiler Hint Synthesis

Large language models can generate optimization hints, pragmas, or candidate transformations.

A research direction may combine:

- Program understanding.
- Compiler diagnostics.
- Performance feedback.
- Search over candidate hints.
- Benchmark execution.
- Validation.

Claims such as a particular speedup over `-Ofast` are workload- and experiment-specific. They should not be treated as universal performance guarantees.

### 8.17.4 Neural-Symbolic Hardware Optimization

Neural and symbolic techniques can be combined to optimize RTL and digital hardware.

Potential techniques:

- Learned candidate generation.
- Formal equivalence checking.
- Logic rewriting.
- Search-guided optimization.
- PPA optimization.

PPA refers to:

- Power.
- Performance.
- Area.

Formal equivalence is particularly important because an optimized hardware design must preserve the intended functionality.

### 8.17.5 Auto-Tuning and Search-Based Compilation

Automatically search compiler configurations or generated code variants.

Techniques:

- Genetic algorithms.
- Bayesian optimization.
- Reinforcement learning.
- Evolutionary search.
- Cost-model-guided search.
- Empirical benchmarking.

Applications:

- GPU kernels.
- Matrix multiplication.
- Tensor computation.
- Loop transformations.
- Embedded code.
- High-performance computing.

### 8.17.6 Heterogeneous Compilation

Compilers increasingly target combinations of:

- CPU.
- GPU.
- NPU.
- FPGA.
- DSP.
- Specialized accelerators.

Challenges:

- Data movement.
- Memory hierarchy.
- Synchronization.
- Device scheduling.
- Kernel fusion.
- Numerical consistency.
- Cross-device compilation.

### 8.17.7 Energy-Aware Compilation

Optimization increasingly considers energy consumption alongside execution time.

Potential strategies:

- Instruction selection for energy efficiency.
- Memory-access reduction.
- Dynamic voltage/frequency awareness.
- Accelerator selection.
- Power-aware scheduling.
- Precision optimization.

### 8.17.8 Incremental and Interactive Compilation

Modern development environments need compilation that responds rapidly to source changes.

Important concepts:

- Incremental parsing.
- Incremental type checking.
- Dependency invalidation.
- Cached intermediate representations.
- Parallel compilation.
- Fine-grained recompilation.

These techniques improve IDE responsiveness and large-project development.

### 8.17.9 Compiler Support for Memory Safety

Modern compiler and language systems increasingly integrate:

- Bounds checking.
- Ownership analysis.
- Lifetime checking.
- Nullability analysis.
- Sanitizer instrumentation.
- Capability enforcement.
- Memory-safe runtime abstractions.

### 8.17.10 Verified and Translation-Validated Optimization

An important research direction is making aggressive optimization more trustworthy.

Approaches:

- Proof-producing transformations.
- Translation validation.
- Verified IR transformations.
- Formal semantics.
- Automated theorem proving.
- Differential compiler testing.

### 8.17.11 WebAssembly as a General Runtime Target

WebAssembly is evolving beyond browser execution toward:

- Portable plugins.
- Component-based systems.
- Serverless workloads.
- Edge execution.
- Secure extension environments.
- Cross-language interoperability.

### 8.17.12 eBPF and Specialized Execution Environments

eBPF provides a restricted bytecode and verification-based execution environment, particularly important in Linux.

Applications:

- Network observability.
- Traffic filtering.
- Tracing.
- Performance monitoring.
- Security enforcement.

Its verifier and execution constraints distinguish it from general-purpose native compilation.

### 8.17.13 Compiler Optimization for Quantum Computing

Quantum compiler research explores:

- Circuit optimization.
- Gate decomposition.
- Quantum resource estimation.
- Hardware-aware mapping.
- Qubit routing.
- Noise-aware optimization.
- Scheduling.
- Error-correction-aware compilation.

The target is not a conventional CPU instruction set but a quantum hardware or simulator execution model.

### 8.17.14 Compiler Support for Privacy and Security

Emerging directions include:

- Constant-time compilation.
- Information-flow enforcement.
- Secure enclave compilation.
- Homomorphic computation.
- Side-channel-aware optimization.
- Cryptographic circuit compilation.

A compiler must be careful not to introduce transformations that violate security properties such as constant-time execution.

### Recall

*Modern compiler research combines optimization, formal correctness, AI, heterogeneous hardware, and security.*

---

## 8.18 Practical Compiler Engineering

### Exercise 1 — Build a simple lexer

Implement a tokenizer supporting:

- Identifiers.
- Keywords.
- Integers.
- Strings.
- Operators.
- Parentheses.
- Semicolons.
- Whitespace.
- Comments.

Test:

- Invalid characters.
- Unterminated strings.
- Longest-match behavior.
- Unicode input, if supported.

### Exercise 2 — Build a recursive-descent parser

Create a grammar for arithmetic expressions:

```text
Expression -> Term { (+ | -) Term }

Term -> Factor { (* | /) Factor }

Factor -> NUMBER | ( Expression )
```

Generate an AST and evaluate it.

Test precedence:

```text
1 + 2 * 3
(1 + 2) * 3
10 - 4 - 2
```

### Exercise 3 — Add semantic analysis

Extend the language with:

- Variables.
- Assignments.
- Types.
- Functions.
- Scope.
- Return statements.

Implement:

- Symbol tables.
- Name resolution.
- Type checking.
- Duplicate declaration checks.
- Undefined variable detection.

### Exercise 4 — Implement an interpreter

Support:

- Integer and Boolean values.
- Variables.
- Arithmetic.
- Conditions.
- Loops.
- Functions.
- Return statements.
- Runtime errors.

### Exercise 5 — Generate three-address code

Translate:

```text
x = a + b * c
```

Expected form:

```text
t1 = b * c
t2 = a + t1
x = t2
```

### Exercise 6 — Implement basic optimizations

Implement:

- Constant folding.
- Constant propagation.
- Dead-code elimination.
- Common subexpression elimination.

Compare the original and optimized IR.

### Exercise 7 — Explore SSA

Convert conditional assignments into SSA form.

Understand:

- Basic blocks.
- Dominators.
- Phi nodes.
- Liveness.
- Definition-use chains.

### Exercise 8 — Inspect compiler output

Using GCC or Clang:

```bash
gcc -E source.c
gcc -S -O0 source.c
gcc -S -O2 source.c
gcc -c source.c
```

Compare:

- Preprocessed source.
- Assembly.
- Object file.
- Optimization effects.

### Exercise 9 — Explore LLVM IR

Compile a small C program to LLVM IR.

```bash
clang -S -emit-llvm source.c -o source.ll
```

Inspect:

- Functions.
- Basic blocks.
- Instructions.
- SSA variables.
- Branches.
- Memory operations.

### Exercise 10 — Inspect linking

Create two C source files.

- One file defines a function.
- Another calls it.

Compile separately and link them.

Investigate:

- Undefined symbols.
- Symbol resolution.
- Relocation.
- Static and dynamic linking.

### Exercise 11 — Study a JIT runtime

Use a language runtime with JIT compilation.

Investigate:

- Interpreter execution.
- Profiling.
- Hot function detection.
- Optimized compilation.
- Deoptimization.

### Exercise 12 — Cross-compile an embedded program

Use a cross-compiler targeting ARM or RISC-V.

Investigate:

- Target triple.
- Sysroot.
- Linker script.
- Startup code.
- ABI.
- Memory layout.
- Generated assembly.

### Exercise 13 — Compiler security

Investigate:

- Reproducible builds.
- Compiler version pinning.
- Dependency verification.
- Sanitizers.
- Static analysis.
- Build provenance.
- Supply-chain integrity.

### Exercise 14 — Build a small domain-specific compiler

Choose one domain:

- Mathematical expressions.
- Configuration language.
- Query language.
- State-machine descriptions.
- Simple workflow definitions.

Implement:

```text
Source
  |
  v
Lexer
  |
  v
Parser
  |
  v
AST
  |
  v
Semantic Analysis
  |
  v
IR
  |
  v
Interpreter or Code Generator
```

---

## 8.19 Compiler Engineering Mastery Checklist

### Frontend

- [ ] Explain compiler and interpreter architectures.
- [ ] Understand lexical analysis.
- [ ] Understand tokens, lexemes, and token patterns.
- [ ] Explain DFA-based lexing.
- [ ] Understand context-free grammars.
- [ ] Distinguish top-down and bottom-up parsing.
- [ ] Understand LL and LR parser families.
- [ ] Explain AST and CST.
- [ ] Understand recursive-descent parsing.
- [ ] Explain ambiguity and operator precedence.
- [ ] Understand semantic analysis.
- [ ] Explain symbol tables and name resolution.
- [ ] Understand type checking and inference.
- [ ] Explain static analysis.

### Middle-end

- [ ] Explain intermediate representations.
- [ ] Understand three-address code.
- [ ] Explain SSA and phi functions.
- [ ] Understand control-flow graphs.
- [ ] Explain basic blocks.
- [ ] Understand dataflow analysis.
- [ ] Explain local and global optimization.
- [ ] Understand loop transformations.
- [ ] Explain alias and escape analysis.
- [ ] Understand program slicing.

### Backend

- [ ] Explain instruction selection.
- [ ] Understand register allocation.
- [ ] Explain interference graphs.
- [ ] Understand register spilling.
- [ ] Explain instruction scheduling.
- [ ] Understand peephole optimization.
- [ ] Explain target-specific code generation.

### Toolchain

- [ ] Understand assembly and object files.
- [ ] Explain symbols and relocations.
- [ ] Distinguish static and dynamic linking.
- [ ] Explain loaders and runtime startup.
- [ ] Understand ABI and calling conventions.
- [ ] Explain cross-compilation.
- [ ] Understand sysroots and linker scripts.

### Runtime

- [ ] Explain virtual machines.
- [ ] Distinguish stack-based and register-based VMs.
- [ ] Understand bytecode.
- [ ] Explain garbage collection algorithms.
- [ ] Understand JIT compilation.
- [ ] Explain deoptimization and speculative optimization.
- [ ] Understand interpreter architectures.
- [ ] Explain runtime profiling.

### Advanced

- [ ] Understand LLVM and MLIR.
- [ ] Explain WebAssembly and WASI.
- [ ] Understand SQL query compilation.
- [ ] Explain regex compilation.
- [ ] Understand tensor and GPU compilers.
- [ ] Understand hardware synthesis.
- [ ] Explain compiler correctness.
- [ ] Understand translation validation.
- [ ] Recognize verified compilation approaches.
- [ ] Understand compiler security and reproducible builds.
- [ ] Recognize AI-assisted and heterogeneous compiler research.

---

## 8.20 Recall Questions

1. What is the difference between a compiler and an interpreter?
2. What is hybrid execution?
3. What are the major stages of a compiler?
4. What is lexical analysis?
5. What is a token, lexeme, and token type?
6. How do regular expressions and DFAs support lexical analysis?
7. What is the longest-match rule?
8. What is a context-free grammar?
9. How do LL and LR parsing differ?
10. What is the difference between recursive-descent and shift-reduce parsing?
11. What are grammar ambiguity and left recursion?
12. What is the difference between an AST and a CST?
13. What is semantic analysis?
14. What is a symbol table?
15. How does type inference differ from type checking?
16. What is an intermediate representation?
17. What is three-address code?
18. What is SSA?
19. What is the purpose of a phi function?
20. What is a control-flow graph?
21. What is a basic block?
22. What are constant folding and constant propagation?
23. How does common subexpression elimination work?
24. What are loop invariant code motion and loop unrolling?
25. What is link-time optimization?
26. What is alias analysis?
27. What is register allocation?
28. How does graph coloring support register allocation?
29. What is register spilling?
30. What is instruction scheduling?
31. What is peephole optimization?
32. What is an object file?
33. What are symbols and relocations?
34. How do static and dynamic linking differ?
35. What does a loader do?
36. What is an ABI?
37. What is the difference between a process VM and a system VM?
38. How do stack-based and register-based VMs differ?
39. What is bytecode verification?
40. How do mark-sweep and mark-compact garbage collection differ?
41. What is generational garbage collection?
42. What is JIT compilation?
43. What is deoptimization?
44. What is an inline cache?
45. What are AST and bytecode interpreters?
46. What is the role of LLVM IR?
47. What problem does MLIR address?
48. How does WebAssembly execution work?
49. How does a SQL query optimizer transform a query?
50. What is the difference between NFA and DFA regex matching?
51. How do tensor compilers optimize computation?
52. What is abstract interpretation?
53. What is program slicing?
54. How does taint analysis work?
55. What is translation validation?
56. What makes a compiler formally verified?
57. What is cross-compilation?
58. What is a sysroot?
59. What are reproducible and hermetic builds?
60. How can AI assist compiler optimization?
61. Why must compiler-generated optimizations preserve semantic correctness?
62. How do compiler backends support different hardware architectures?

---
**Key takeaway:** Compiler engineering is the process of transforming program meaning into executable instructions. The frontend understands the source, the middle-end analyzes and optimizes representations, the backend maps computation onto hardware, and the runtime manages execution. Mastering these layers explains how programming languages become efficient, portable, and reliable software.
