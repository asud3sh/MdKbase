# **3. THEORY OF COMPUTATION**

Theory of Computation studies the mathematical foundations of computation: what can be computed, how computation can be represented, what resources computation requires, and which problems cannot be solved algorithmically.

It establishes the theoretical limits behind programming languages, compilers, algorithms, cryptography, artificial intelligence, and computer architecture.

The subject is organized into four major areas:

1. **Automata and Formal Languages:** What computational models recognize languages?
2. **Computability Theory:** Which problems can and cannot be computed?
3. **Computational Complexity:** How much time and memory does computation require?
4. **Advanced Complexity Theory:** How do randomness, interaction, quantum computation, and structural complexity change our understanding of computation?

```
                       THEORY OF COMPUTATION
                                |
             +------------------+------------------+
             |                  |                  |
        AUTOMATA            COMPUTABILITY       COMPLEXITY
       & LANGUAGES              THEORY             THEORY
             |                  |                  |
       Finite Automata      Turing Machines       P, NP
       Regular Languages    Decidability          NP-Complete
       CFG and PDA          Reductions            PSPACE
       Formal Grammars      Undecidability        Approximation
             |                  |                  |
             +------------------+------------------+
                                |
                       ADVANCED COMPLEXITY
                                |
              +-----------------+----------------+
              |                 |                |
         Randomized          Quantum        Interactive
         Complexity         Complexity         Proofs
              |                 |                |
          Parameterized     Fine-Grained     Meta-Complexity
```

# **3.1 Automata & Formal Languages**

Automata theory studies abstract machines that process sequences of symbols according to defined rules.

Formal language theory studies collections of strings and the mathematical rules that describe them.

These concepts are fundamental to:

- Compiler construction.
- Programming language design.
- Parsing and syntax analysis.
- Regular expressions.
- Protocol validation.
- Text processing.
- Formal verification.

## **3.1.1 Mathematical Foundations of Formal Languages**

**Alphabet**

An alphabet is a finite, nonempty set of symbols.

It is usually represented by:

\\[ \Sigma \\]

Examples:

\\[ \Sigma=\\{0,1\\} \\]

\\[ \Sigma=\\{a,b,c\\} \\]

\\[ \Sigma=\\{+,-,\*,/,(,)\\} \\]

**String**

A string is a finite sequence of symbols from an alphabet.

If:

\\[ \Sigma=\\{0,1\\} \\]

then:

```
0
1
01
10
101
11001
```

are strings over the alphabet.

**Empty string**

The empty string contains no symbols and is represented by:

\\[ \varepsilon \\]

Its length is:

\\[ |\varepsilon|=0 \\]

It is different from the empty language.

**Kleene closure**

The set of all finite strings over an alphabet is represented by:

\\[ \Sigma^\* \\]

For a binary alphabet:

\\[ \Sigma^\*=\\{\varepsilon,0,1,00,01,10,11,\ldots\\} \\]

The set of nonempty strings is:

\\[ \Sigma^+=\Sigma^\*-\\{\varepsilon\\} \\]

**Formal language**

A language is any set of strings over an alphabet.

\\[ L\subseteq\Sigma^\* \\]

Examples:

\\[ L_1=\\{0,00,000,0000,\ldots\\} \\]

\\[ L_2=\\{w\in\\{0,1\\}^\*:w\text{ ends in }1\\} \\]

A language can be finite or infinite.

### **Language operations**

**Union**

Contains strings belonging to either language:

\\[ L_1\cup L_2 \\]

**Intersection**

Contains strings belonging to both:

\\[ L_1\cap L_2 \\]

**Difference**

Contains strings belonging to L1 but not L2:

\\[ L_1-L_2 \\]

**Complement**

Contains all strings over the chosen alphabet that are not in L:

\\[ \overline L=\Sigma^\*-L \\]

**Concatenation**

Combines strings from two languages:

\\[ L_1L_2=\\{xy\mid x\in L_1,y\in L_2\\} \\]

**Kleene star**

Allows zero or more concatenations:

\\[ L^\*=\\{\varepsilon\\}\cup L\cup L^2\cup L^3\cup\cdots \\]

**Kleene plus**

Allows one or more concatenations:

\\[ L^+=LL^\* \\]

### **Example**

Suppose:

\\[ L_1=\\{a,b\\} \\]

Then:

\\[ L_1^\*= \\{\varepsilon,a,b,aa,ab,ba,bb,aaa,\ldots\\} \\]

**Why it matters**

Formal languages allow us to describe exactly which sequences of symbols are valid.

For example, a programming language defines which sequences of tokens form valid expressions, statements, and programs.

## **3.1.2 Formal Language Classification — Chomsky Hierarchy**

The Chomsky hierarchy classifies formal languages according to the computational power required to recognize them.

| Type   | Language class         | Grammar                   | Recognizer               |
| ------ | ---------------------- | ------------------------- | ------------------------ |
| Type 3 | Regular                | Regular grammar           | Finite automaton         |
| Type 2 | Context-free           | Context-free grammar      | Pushdown automaton       |
| Type 1 | Context-sensitive      | Context-sensitive grammar | Linear bounded automaton |
| Type 0 | Recursively enumerable | Unrestricted grammar      | Turing machine           |

The hierarchy is:

```
+---------------------------------------+
|       Type 0: Recursively Enumerable  |
|                                       |
|  +--------------------------------+   |
|  |  Type 1: Context-Sensitive     |   |
|  |                                |   |
|  |  +-------------------------+   |   |
|  |  | Type 2: Context-Free    |   |   |
|  |  |                         |   |   |
|  |  |  +------------------+   |   |   |
|  |  |  | Type 3: Regular |   |   |   |
|  |  |  +------------------+   |   |   |
|  |  +-------------------------+   |   |
|  +--------------------------------+   |
+---------------------------------------+
```

The inclusions are strict:

\\[ REG\subset CFL\subset CSL\subset RE \\]

Examples:

| Language                         | Class                                 |
| -------------------------------- | ------------------------------------- |
| Strings ending in 01             | Regular                               |
| Balanced parentheses             | Context-free                          |
| \\(\\{a^nb^nc^n\mid n\geq0\\}\\) | Context-sensitive, not context-free   |
| Halting problem language         | Recursively enumerable, not decidable |

**Why it matters**

The hierarchy helps identify the computational model needed to recognize a language and understand the limitations of different parsing techniques.

## **3.1.3 Finite Automata**

A finite automaton is an abstract machine with a finite number of states that processes an input string symbol by symbol.

It is commonly used to recognize regular languages.

### **Deterministic Finite Automaton (DFA)**

A DFA is formally represented by a five-tuple:

\\[ M=(Q,\Sigma,\delta,q_0,F) \\]

Where:

- Q: Finite set of states.
- \\(\Sigma\\): Input alphabet.
- \\(\delta\\): Transition function.
- \\(q_0\\): Initial state.
- F: Set of accepting states.

The transition function is:

\\[ \delta:Q\times\Sigma\rightarrow Q \\]

For every current state and input symbol, exactly one next state exists.

**Example: DFA accepting binary strings ending in 1**

States:

- \\(q_0\\): Initial state; current string does not end in 1.
- \\(q_1\\): Current string ends in 1.

Accepting state:

\\[ F=\\{q_1\\} \\]

Transition diagram:

```
                1
          +------------+
          |            |
          v            |
       +------+  1   +------+
  ---> | q0   | ---> | q1   |
       +------+      +------+
          ^             |
          |             |
          +-------------+
                 0

Transitions:
q0 --0--> q0
q0 --1--> q1
q1 --0--> q0
q1 --1--> q1
```

The DFA accepts:

```
1
01
101
1101
```

It rejects:

```
0
10
100
110
```

**Transition table**

| State | Input 0 | Input 1 |
| ----- | ------- | ------- |
| q0    | q0      | q1      |
| q1    | q0      | q1      |

### **Nondeterministic Finite Automaton (NFA)**

An NFA allows multiple possible transitions for a state and input symbol.

Its transition function is:

\\[ \delta:Q\times\Sigma\rightarrow\mathcal P(Q) \\]

An NFA may also include epsilon transitions:

\\[ \varepsilon \\]

An epsilon transition changes state without consuming an input symbol.

**DFA vs NFA**

| Feature             | DFA                     | NFA                         |
| ------------------- | ----------------------- | --------------------------- |
| Next state          | Exactly one             | Zero, one or multiple       |
| Epsilon transitions | Not permitted           | May be permitted            |
| Computation         | One active state        | Set of possible states      |
| Acceptance          | Final state after input | At least one accepting path |
| Expressive power    | Regular languages       | Regular languages           |

**Important:** NFA and DFA have equal expressive power. Every NFA can be converted into an equivalent DFA.

### **Subset construction**

The subset construction converts an NFA into a DFA.

Each DFA state represents a set of NFA states.

If the NFA has n states, the equivalent DFA may have up to:

\\[ 2^n \\]

states.

The conversion process:

1. Calculate the epsilon closure of the NFA start state.
2. Treat that set as the DFA start state.
3. Calculate possible transitions for each input symbol.
4. Create a DFA state for each newly encountered set.
5. Mark sets containing an NFA accepting state as accepting.
6. Continue until no new state sets appear.

### **Epsilon closure**

The epsilon closure of a state is the set of states reachable using zero or more epsilon transitions.

It always includes the original state.

### **Automaton minimization**

DFA minimization reduces the number of states while preserving the accepted language.

Important approaches:

- State equivalence.
- Partition refinement.
- Myhill–Nerode equivalence.

A minimal DFA has the smallest possible number of states among all DFAs recognizing the same language.

**Why it matters**

Finite automata are used in:

- Lexical analysis.
- Input validation.
- Network protocol state machines.
- Regular expression engines.
- Digital control systems.
- Text-processing systems.

## **3.1.4 Regular Languages and Regular Expressions**

A regular language is a language recognized by a finite automaton.

It can also be described using regular expressions or equivalent regular grammars.

### **Regular expression syntax**

| Expression        | Meaning                  |
| ----------------- | ------------------------ |
| \\(\emptyset\\)   | Empty language           |
| \\(\varepsilon\\) | Empty string             |
| \\(a\\)           | Symbol a                 |
| \\(R_1\cup R_2\\) | Union                    |
| \\(R_1R_2\\)      | Concatenation            |
| \\(R^\*\\)        | Zero or more repetitions |
| \\(R^+\\)         | One or more repetitions  |
| \\(R?\\)          | Optional occurrence      |

In programming tools, the syntax often uses different symbols:

- `|` for alternation.
- `*` for zero or more.
- `+` for one or more.
- `?` for optional.

### **Examples**

Binary strings ending in 01:

```
(0|1)*01
```

Strings containing only zero or more `a` characters:

```
a*
```

Strings containing one or more digits:

```
[0-9]+
```

A simple identifier pattern:

```
[A-Za-z_][A-Za-z0-9_]*
```

Actual regex engines often support additional features beyond classical regular expressions, so not every practical regex feature corresponds directly to the classical regular-language model.

### **Kleene's theorem**

Kleene's theorem establishes the equivalence between:

- Regular expressions.
- Deterministic finite automata.
- Nondeterministic finite automata.

They describe exactly the same class of languages.

### **Pumping lemma for regular languages**

The pumping lemma gives a necessary property of regular languages.

If L is regular, there exists a pumping length p such that every string s in L with:

\\[ |s|\geq p \\]

can be divided into:

\\[ s=xyz \\]

such that:

1. \\(|y|>0\\)
2. \\(|xy|\leq p\\)
3. \\(xy^iz\in L\\) for every \\(i\geq0\\)

**Purpose**

It is commonly used to prove that a language is not regular.

It is a necessary condition, not a sufficient condition. Satisfying the pumping property alone does not prove that a language is regular.

### **Example: Proving a language is not regular**

Consider:

\\[ L=\\{0^n1^n\mid n\geq0\\} \\]

Assume L is regular and let p be its pumping length.

Choose:

\\[ s=0^p1^p \\]

Since:

\\[ |xy|\leq p \\]

the substring y consists only of zeroes.

Since:

\\[ |y|>0 \\]

pumping y down to zero repetitions produces fewer zeroes than ones.

Therefore:

\\[ xz\notin L \\]

This contradicts the pumping lemma.

Hence:

\\[ L\text{ is not regular} \\]

### **Myhill–Nerode theorem**

The Myhill–Nerode theorem provides a precise characterization of regular languages.

Two strings x and y are equivalent with respect to L if, for every possible suffix z:

\\[ xz\in L\iff yz\in L \\]

A language is regular if and only if this equivalence relation has finitely many equivalence classes.

The number of equivalence classes equals the number of states in the minimal DFA.

**Why it matters**

Regular languages and expressions are used in:

- Compiler lexical analysis.
- Log parsing.
- Input validation.
- Text search.
- Protocol recognition.
- Pattern matching.

## **3.1.5 Context-Free Grammars (CFG)**

A context-free grammar describes languages containing recursive and nested structures.

It is more powerful than a regular grammar because it can describe dependencies that require a stack-like memory structure.

A CFG is a four-tuple:

\\[ G=(V,\Sigma,R,S) \\]

Where:

- V: Variables or nonterminals.
- \\(\Sigma\\): Terminals.
- R: Production rules.
- S: Start symbol.

A production rule has the general form:

\\[ A\rightarrow\alpha \\]

where A is a single nonterminal and \\(\alpha\\) is a string of terminals and nonterminals.

### **Example: Balanced parentheses**

Grammar:

\\[ S\rightarrow(S)S\mid\varepsilon \\]

Possible generated strings:

```
ε
()
()()
(())
(()())
```

Invalid examples:

```
)(
(()
())
```

### **Derivation**

A derivation is a sequence of production-rule applications.

For example:

\\[ S\Rightarrow(S)S \\]

\\[ \Rightarrow()S \\]

\\[ \Rightarrow() \\]

The grammar has generated a balanced-parentheses string.

### **Parse trees**

A parse tree represents the grammatical structure of a derivation.

Example:

```
          S
        / | \
       (  S  ) S
          |    |
          ε    ε
```

The tree shows how the start symbol expands into terminal symbols.

### **Leftmost and rightmost derivation**

- Leftmost derivation: Expand the leftmost nonterminal first.
- Rightmost derivation: Expand the rightmost nonterminal first.

### **Ambiguous grammars**

A grammar is ambiguous if at least one string has multiple distinct parse trees.

Example:

\\[ E\rightarrow E+E\mid E\*E\mid id \\]

The expression:

```
id + id * id
```

can have different parse structures depending on the expansion order.

One structure means:

```
id + (id * id)
```

Another means:

```
(id + id) * id
```

The grammar does not establish precedence or associativity.

A grammar can be rewritten to enforce precedence.

For example:

\\[ E\rightarrow E+T\mid T \\]

\\[ T\rightarrow T\*F\mid F \\]

\\[ F\rightarrow id\mid(E) \\]

This gives multiplication higher precedence than addition.

### **Chomsky Normal Form (CNF)**

A CFG is in Chomsky Normal Form when its production rules have the forms:

\\[ A\rightarrow BC \\]

or:

\\[ A\rightarrow a \\]

where A, B and C are nonterminals and a is a terminal.

The start symbol may also have:

\\[ S\rightarrow\varepsilon \\]

when the language contains the empty string, subject to the usual CNF restrictions.

CNF is useful for formal proofs and parsing algorithms.

### **Greibach Normal Form (GNF)**

A CFG is in Greibach Normal Form when productions have the general form:

\\[ A\rightarrow aA_1A_2\ldots A_k \\]

where a is a terminal and the remaining symbols are nonterminals.

### **Context-free pumping lemma**

Every context-free language has a pumping length p such that sufficiently long strings can be decomposed into:

\\[ s=uvxyz \\]

with conditions including:

\\[ |vxy|\leq p \\]

\\[ |vy|>0 \\]

and:

\\[ uv^ixy^iz\in L \\]

for every \\(i\geq0\\).

This lemma can be used to prove that certain languages are not context-free.

### **Closure properties**

Context-free languages are closed under:

- Union.
- Concatenation.
- Kleene star.
- Reversal.
- Intersection with regular languages.

They are not generally closed under:

- Intersection with another context-free language.
- Complement.
- Difference.

**Why it matters**

CFGs are essential for:

- Programming language syntax.
- Compiler parsing.
- Expression evaluation.
- JSON and structured document grammars.
- Nested data structures.
- Formal language analysis.

## **3.1.6 Pushdown Automata (PDA)**

A pushdown automaton is a finite automaton equipped with a stack.

The stack provides additional memory, enabling recognition of context-free languages.

```
             Input
               |
               v
       +---------------+
       | Finite Control|
       +---------------+
               |
               v
       +---------------+
       |     Stack     |
       |               |
       |      A        |
       |      B        |
       |      Z0       |
       +---------------+
```

### **Stack operations**

A PDA can:

- Push a symbol.
- Pop a symbol.
- Inspect the top symbol.
- Change its control state.
- Consume an input symbol.
- Make an epsilon transition.

### **Formal definition**

A PDA can be represented by a seven-tuple:

\\[ M=(Q,\Sigma,\Gamma,\delta,q_0,Z_0,F) \\]

Where:

- Q: States.
- \\(\Sigma\\): Input alphabet.
- \\(\Gamma\\): Stack alphabet.
- \\(\delta\\): Transition relation.
- \\(q_0\\): Start state.
- \\(Z_0\\): Initial stack symbol.
- F: Accepting states.

Different conventions define the transition function and acceptance modes slightly differently.

### **Acceptance methods**

A PDA may accept by:

1. Final state.
2. Empty stack.

For nondeterministic PDAs, these acceptance methods recognize the same class of languages.

### **Example: Balanced parentheses**

A PDA can recognize balanced parentheses by:

1. Pushing a marker when it encounters `(`.
2. Popping a marker when it encounters `)`.
3. Rejecting if a closing parenthesis appears without a matching opening one.
4. Accepting if the input ends with the stack in the required initial condition.

### **CFG and PDA equivalence**

The central equivalence is:

\\[ CFG\equiv PDA \\]

Every context-free grammar has an equivalent nondeterministic PDA, and every nondeterministic PDA has an equivalent CFG.

**Important distinction:** A deterministic PDA is less powerful than a general nondeterministic PDA. Not every context-free language can be recognized by a deterministic PDA.

**Applications**

- Syntax parsing.
- Nested structures.
- Expression evaluation.
- Recursive programming constructs.
- Compiler design.
- Protocol processing.

## **3.1.7 Deterministic and Nondeterministic Context-Free Languages**

A deterministic context-free language is one recognized by a deterministic pushdown automaton.

These languages form a proper subset of context-free languages.

**Why the distinction matters**

Many practical programming language grammars can be designed for deterministic parsing.

This enables efficient parser implementations.

Important deterministic parsing approaches include:

- LL parsing.
- LR parsing.
- LALR parsing.
- SLR parsing.

### **LL parsing**

LL parsers process input:

- Left to right.
- Producing a leftmost derivation.

They commonly use predictive parsing and lookahead.

### **LR parsing**

LR parsers process input:

- Left to right.
- Constructing a rightmost derivation in reverse.

They are widely used in parser generators and can handle a broader range of deterministic grammars than typical LL parsers.

### **Parsing strategies**

| Strategy           | Approach                                 |
| ------------------ | ---------------------------------------- |
| Recursive descent  | Uses recursive procedures                |
| Predictive parsing | Chooses productions using lookahead      |
| Shift-reduce       | Shifts symbols and reduces grammar rules |
| LR                 | Uses parser states and lookahead         |
| LALR               | Combines compatible LR states            |
| Earley             | General CFG parsing                      |
| CYK                | Dynamic programming for grammars in CNF  |

**Why it matters**

Understanding deterministic parsing explains how programming languages can be parsed efficiently and why grammar design matters.

## **3.1.8 Context-Sensitive Grammars**

Context-sensitive grammars are more expressive than context-free grammars.

A production can depend on the surrounding context.

A common production form is:

\\[ \alpha A\beta\rightarrow\alpha\gamma\beta \\]

where \\(\gamma\\) is nonempty.

In standard context-sensitive grammars, productions do not decrease string length, with a conventional exception for the start symbol generating the empty string.

### **Example language**

\\[ L=\\{a^nb^nc^n\mid n\geq1\\} \\]

This language requires equal numbers of a, b and c in the correct order.

It is:

- Not regular.
- Not context-free.
- Context-sensitive.

### **Linear bounded automata**

A linear bounded automaton is a restricted Turing machine whose usable tape is bounded by a linear function of the input length.

Context-sensitive languages are exactly the languages recognized by nondeterministic linear bounded automata.

**Applications**

Context-sensitive language theory is important in:

- Formal language classification.
- Advanced grammar theory.
- Computational linguistics.
- Complexity theory.

## **3.1.9 Grammars and Compiler Design**

Formal language theory has a direct relationship with compiler architecture.

A compiler commonly uses different language-processing stages.

```
Source Code
    |
    v
Lexical Analysis
    |
    v
Tokens
    |
    v
Syntax Analysis
    |
    v
Parse Tree / AST
    |
    v
Semantic Analysis
    |
    v
Intermediate Representation
    |
    v
Optimization
    |
    v
Code Generation
```

**Lexical analysis**

Uses finite-state techniques and regular expressions to recognize tokens.

Examples:

- Identifiers.
- Keywords.
- Integer literals.
- Operators.
- Punctuation.

**Syntax analysis**

Uses grammars and parsing algorithms to determine whether the token sequence follows the language's grammatical rules.

**Semantic analysis**

Checks properties not necessarily captured by context-free syntax alone.

Examples:

- Variable declaration before use.
- Type compatibility.
- Function argument count.
- Scope rules.
- Access restrictions.

**Abstract syntax tree**

An AST represents the essential grammatical structure of source code without preserving every syntactic detail.

**Why it matters**

Automata and grammar theory provide the formal foundations of programming-language implementation.

**Recall:** Language = set of strings; DFA/NFA = finite memory; CFG/PDA = stack memory; Turing machine = general computation.

# **3.2 Computability Theory**

Computability theory investigates which mathematical problems can be solved by algorithms.

It distinguishes between:

- Problems that can be solved algorithmically.
- Problems that can be recognized but not always conclusively decided.
- Problems that cannot be computed by any algorithm under the chosen model.

This is the mathematical foundation of the limits of computation.

## **3.2.1 Computational Models**

A computational model is an abstract representation of how computation occurs.

Important models include:

| Model               | Main idea                                                |
| ------------------- | -------------------------------------------------------- |
| Finite automaton    | Finite control and states                                |
| Pushdown automaton  | Finite control plus stack                                |
| Turing machine      | Finite control plus unbounded tape                       |
| Lambda calculus     | Computation through function abstraction and application |
| Recursive functions | Computation through mathematical function definitions    |
| Register machines   | Computation through registers and instructions           |
| RAM model           | Abstract random-access machine                           |

Different models provide different levels of computational power.

The Turing machine is a standard mathematical model for general-purpose computation.

## **3.2.2 Turing Machines**

**Definition:** A Turing machine is an abstract computational model consisting of a finite control unit and an unbounded read/write tape.

A deterministic Turing machine is commonly represented as:

\\[ M=(Q,\Sigma,\Gamma,\delta,q_0,q\_{accept},q\_{reject}) \\]

Where:

- Q: Finite set of states.
- \\(\Sigma\\): Input alphabet.
- \\(\Gamma\\): Tape alphabet.
- \\(\delta\\): Transition function.
- \\(q_0\\): Initial state.
- \\(q\_{accept}\\): Accepting state.
- \\(q\_{reject}\\): Rejecting state.

The tape alphabet contains the input alphabet and a blank symbol:

\\[ \Sigma\subseteq\Gamma \\]

The transition function is commonly defined as:

\\[ \delta: (Q-\\{q\_{accept},q\_{reject}\\})\times\Gamma \rightarrow Q\times\Gamma\times\\{L,R\\} \\]

Some formal definitions also permit a stationary head movement.

### **Turing machine architecture**

```
               Finite Control
                    |
                    v
       +-----+-----+-----+-----+-----+
Tape:  |  0  |  1  |  1  |  B  |  B  |
       +-----+-----+-----+-----+-----+
                    ^
                 Head
```

### **Basic operation**

At each computational step, a Turing machine:

1. Reads the current tape symbol.
2. Examines its current state.
3. Determines the transition.
4. Writes a symbol.
5. Moves the tape head.
6. Changes state.

The computation continues until it enters a halting state or runs forever.

### **Deterministic Turing machine**

For a given state and tape symbol, there is at most one applicable transition.

### **Nondeterministic Turing machine**

A nondeterministic Turing machine may have several possible transitions.

It accepts an input if at least one computation branch accepts.

Nondeterminism is a mathematical computational model. It does not mean that an ordinary computer literally performs infinitely many computations simultaneously.

### **Universal Turing machine**

A Universal Turing Machine (UTM) can simulate another Turing machine when given:

- A description of that machine.
- Its input.

This is the theoretical basis of general-purpose programmable computation.

The same physical computing system can execute different programs because programs are encoded as data and interpreted by a general computational mechanism.

### **Multi-tape Turing machines**

A multi-tape Turing machine has multiple tapes and corresponding heads.

It can simplify algorithm descriptions.

For standard computability and complexity theory, a fixed finite number of tapes does not change the class of computable languages, although it may affect running time.

### **Why it matters**

Turing machines establish a rigorous model for:

- Algorithms.
- Computability.
- Undecidability.
- Complexity theory.
- Programming languages.
- Limits of computation.

## **3.2.3 Church–Turing Thesis**

**Statement:** Every function that is effectively computable by an algorithm can be computed by a Turing machine.

The Church–Turing thesis is a foundational principle rather than a formally proven mathematical theorem because "effective computation" is an informal concept.

### **Equivalent computational formalisms**

Several computational models have been shown to have equivalent computability power:

- Turing machines.
- Lambda calculus.
- General recursive functions.
- Register-machine models.
- Other sufficiently expressive programming models.

### **Strong Church–Turing ideas**

The extended or strong Church–Turing thesis concerns the efficiency with which computational models simulate one another.

It should not be confused with the original thesis.

Quantum computation raises important questions about efficient simulation, but standard quantum computers are not believed to compute functions beyond the Turing-computable functions.

Their potential advantage concerns computational efficiency rather than ordinary computability.

### **Why it matters**

The Church–Turing thesis gives a common framework for understanding what it means for a problem to be algorithmically computable.

## **3.2.4 Encoding and Computation as Data**

Computability theory relies on representing computational objects as finite strings.

Examples:

- A Turing machine can be encoded as a binary string.
- A program can be encoded as data.
- An input can be encoded as a string.
- A machine-input pair can be represented as a combined encoding.

Notation:

\\[ \langle M,w\rangle \\]

represents an encoding of machine M and input w.

This allows a Turing machine to receive another machine's description as input.

**Self-reference**

Self-reference becomes important in undecidability proofs.

A program can reason about another program, including a description of itself.

**Why it matters**

Encoding provides the formal basis for:

- Universal computation.
- Program analysis.
- Reductions.
- The halting problem.
- Undecidability proofs.

## **3.2.5 Decidable and Recognizable Languages**

A language is decidable if an algorithm can always determine whether a given string belongs to it.

### **Decidable language**

A language L is decidable if there exists a Turing machine that:

- Accepts every string in L.
- Rejects every string not in L.
- Halts on every input.

Such a language is also called recursive.

### **Turing-recognizable language**

A language L is recognizable if there exists a Turing machine that:

- Accepts every string in L.
- May reject or loop forever on strings not in L.

It is also called recursively enumerable (RE).

### **Difference**

| Property                               | Decidable | Recognizable       |
| -------------------------------------- | --------- | ------------------ |
| Input belongs to L                     | Accepts   | Accepts            |
| Input does not belong to L             | Rejects   | May reject or loop |
| Always halts                           | Yes       | Not necessarily    |
| Membership can be conclusively decided | Yes       | Not always         |

### **Co-recognizable languages**

A language L is co-recognizable if its complement is recognizable.

The main relationships are:

\\[ DECIDABLE\subseteq RE \\]

\\[ DECIDABLE\subseteq coRE \\]

\\[ RE\cap coRE=DECIDABLE \\]

A language is decidable if and only if both it and its complement are recognizable.

### **Important distinction**

If a machine recognizes L, it does not necessarily decide L.

For a string outside L, the machine may run forever.

**Why it matters**

This distinction explains why some problems can be answered positively when a solution exists but cannot always be answered negatively in finite time.

## **3.2.6 The Halting Problem**

The halting problem asks:

Given a program M and input w, will M eventually halt when executed on w?

Formally:

\\[ HALT=\\{\langle M,w\rangle\mid M\text{ halts on }w\\} \\]

Alan Turing proved that no algorithm can decide this problem for every possible machine and input.

### **Proof by contradiction and diagonalization**

Assume a hypothetical program H exists that correctly decides whether any program halts on any input.

Construct another program D that uses H as follows:

```
D(program X):

    if H(X, X) says "halts":
        loop forever

    otherwise:
        halt
```

Now execute D on itself:

```
D(D)
```

There are two possibilities:

1. H predicts that D(D) halts. D therefore loops forever.
2. H predicts that D(D) does not halt. D therefore halts.

Both contradict H's prediction.

Therefore, H cannot exist.

### **Consequences**

- There is no universal program that perfectly decides termination for all programs and inputs.
- Static analysis cannot be both completely general and perfectly precise for every undecidable program property.
- Some program verification problems are fundamentally undecidable.
- Practical tools must use restrictions, approximations, conservative analyses, or bounded reasoning.

### **Important qualification**

The halting problem does not mean that termination cannot be analyzed.

Many restricted classes of programs can be analyzed, and many individual programs can be proven terminating.

It means there is no algorithm that correctly decides termination for all possible program-input pairs.

## **3.2.7 Rice's Theorem**

Rice's theorem establishes that every nontrivial semantic property of recursively enumerable languages recognized by Turing machines is undecidable.

A semantic property concerns what a program computes or recognizes, rather than merely its textual structure.

Examples of properties in the scope of Rice's theorem include:

- Does this program recognize the empty language?
- Does this program recognize a finite language?
- Does this program accept at least one input?
- Does this program recognize a particular nontrivial language?

### **Nontrivial property**

A property is nontrivial if:

- At least one recognizable language has the property.
- At least one recognizable language does not have the property.

### **What Rice's theorem does not say**

It does not imply that every property of source code is undecidable.

Syntactic properties can be decidable.

For example:

- Does the source code contain a particular keyword?
- Does a program have a specified number of lines?
- Does a syntax tree contain a particular node?

Rice's theorem applies to nontrivial semantic properties of the recognized or computed behavior.

**Why it matters**

Rice's theorem explains fundamental limitations of fully general static program analysis.

## **3.2.8 Reductions**

A reduction transforms one computational problem into another.

It is one of the most important techniques for proving undecidability and computational hardness.

### **Many-one reduction**

A language A is many-one reducible to B if there exists a total computable function f such that:

\\[ x\in A\iff f(x)\in B \\]

Notation:

\\[ A\leq_m B \\]

The reduction transforms an instance of A into an instance of B while preserving the yes/no answer.

### **Turing reduction**

A is Turing reducible to B if a machine can decide A using an oracle that answers queries about B.

Notation:

\\[ A\leq_T B \\]

Turing reductions are generally more flexible than many-one reductions.

### **Reduction direction**

To prove B is undecidable:

1. Start with a known undecidable problem A.
2. Construct a computable transformation from A to B.
3. Show that solving B would allow us to solve A.
4. Conclude that B cannot be decidable.

```
Known undecidable problem A
             |
             v
       Transformation
             |
             v
       New problem B

If B were decidable,
then A would be decidable.

But A is undecidable.

Therefore B is undecidable.
```

**Critical rule:**

\\[ A\leq B \\]

and A is hard implies B is at least as hard under the chosen reduction.

The direction must not be reversed.

### **Example: Halting problem reduction**

Suppose a problem asks whether a given program ever prints a particular output.

A suitable construction can simulate a machine and produce that output exactly when the simulated machine halts.

A hypothetical decider for the output problem would therefore decide the halting problem.

Consequently, the output problem is undecidable.

### **Common reduction techniques**

- Mapping reductions.
- Turing reductions.
- Polynomial-time reductions.
- Log-space reductions.
- Parameterized reductions.
- Approximation-preserving reductions.

**Why it matters**

Reductions allow researchers to transfer known hardness results to new problems.

## **3.2.9 Other Undecidable Problems**

Several classical problems demonstrate the limits of computation.

### **Post's Correspondence Problem (PCP)**

Given a finite collection of pairs of strings:

\\[ (u_1,v_1),(u_2,v_2),\ldots,(u_n,v_n) \\]

determine whether there exists a nonempty sequence of indices:

\\[ i_1,i_2,\ldots,i_k \\]

such that:

\\[ u\_{i_1}u\_{i_2}\cdots u\_{i_k} = v\_{i_1}v\_{i_2}\cdots v\_{i_k} \\]

The general PCP is undecidable.

It is useful for proving the undecidability of other formal language and program-analysis problems.

### **Equivalence of Turing machines**

Given two Turing machines, determining whether they recognize exactly the same language is undecidable in general.

### **Universality problem**

Given a Turing machine or suitable grammar, determining whether it recognizes every possible string over its alphabet is undecidable in the general case.

### **Busy Beaver function**

The Busy Beaver function describes the maximum number of steps a halting Turing machine with a specified number of states can execute, under a fixed machine model and convention.

It is an uncomputable function.

Its growth eventually exceeds every total computable function.

### **Why it matters**

These problems show that computational limitations are not simply caused by slow hardware or inefficient algorithms. Some problems have no general algorithmic solution.

## **3.2.10 Recursive and Recursively Enumerable Sets**

The terminology can be summarized as follows:

| Term                   | Meaning                                      |
| ---------------------- | -------------------------------------------- |
| Recursive              | Decidable language                           |
| Recursively enumerable | Turing-recognizable language                 |
| Co-RE                  | Complement is recursively enumerable         |
| Non-RE                 | Not Turing-recognizable                      |
| Undecidable            | No machine decides membership for all inputs |

A recognizable language need not be decidable.

Some languages are recognizable but not co-recognizable.

Others are neither recognizable nor co-recognizable.

### **Computability classification**

```
                 All Languages
                       |
             +---------+---------+
             |                   |
            RE                 Non-RE
             |
       +-----+-----+
       |           |
  Decidable       RE but
  (RE ∩ coRE)     undecidable
```

The diagram is schematic: the full relationship is best understood through the intersection of RE and co-RE, with some languages outside both.

**Recall:** Turing machine = general computation; decidable = always halts; recognizable = accepts yes-instances; halting problem = undecidable; reductions = transfer hardness.

# **3.3 Computational Complexity**

Computability asks:

> Can a problem be solved by an algorithm?

Computational complexity asks:

> How much computational resources are required to solve it?

The main resources are:

- Time.
- Memory.
- Randomness.
- Communication.
- Parallel processors.
- Query access to external information.

Complexity theory provides a framework for comparing algorithms and classifying problems by computational difficulty.

## **3.3.1 Measuring Computational Resources**

### **Input size**

Let n represent the size of an input.

For example:

- Number of array elements.
- Number of graph vertices and edges.
- Number of bits in an integer.
- Length of a string.
- Number of variables in a formula.

The definition of input size depends on the problem.

### **Time complexity**

Time complexity measures the number of computational steps as a function of input size.

\\[ T(n) \\]

Examples:

- Constant time.
- Linear time.
- Polynomial time.
- Exponential time.

### **Space complexity**

Space complexity measures the amount of memory used by an algorithm.

\\[ S(n) \\]

It commonly excludes or includes input storage according to the adopted convention.

### **Worst-case complexity**

Measures the maximum resource consumption over all inputs of a given size.

### **Average-case complexity**

Measures expected resource consumption under a specified input distribution.

### **Best-case complexity**

Measures the minimum resource consumption for inputs of a given size.

### **Amortized complexity**

Measures average cost across a sequence of operations without assuming a probability distribution.

### **Output-sensitive complexity**

Measures complexity in relation to both input size and output size.

This is useful for algorithms whose output can vary significantly.

## **3.3.2 Asymptotic Notation**

Asymptotic notation describes the growth rate of an algorithm as input size becomes large.

It abstracts away machine-specific constants and lower-order terms.

### **Big-O**

An asymptotic upper bound.

\\[ f(n)=O(g(n)) \\]

if there exist positive constants c and \\(n_0\\) such that:

\\[ f(n)\leq cg(n) \\]

for all \\(n\geq n_0\\).

### **Big-Omega**

An asymptotic lower bound.

\\[ f(n)=\Omega(g(n)) \\]

if:

\\[ f(n)\geq cg(n) \\]

for suitable positive constants and sufficiently large n.

### **Big-Theta**

A tight asymptotic bound.

\\[ f(n)=\Theta(g(n)) \\]

when f is both O(g) and \\(\Omega(g)\\).

### **Little-o**

A strict asymptotic upper bound.

\\[ f(n)=o(g(n)) \\]

if:

\\[ \lim\_{n\rightarrow\infty}\frac{f(n)}{g(n)}=0 \\]

when the limit is defined in the usual setting.

### **Little-omega**

A strict asymptotic lower bound.

\\[ f(n)=\omega(g(n)) \\]

if:

\\[ \lim\_{n\rightarrow\infty}\frac{f(n)}{g(n)}=\infty \\]

### **Common growth rates**

| Complexity       | Name         | Example                         |
| ---------------- | ------------ | ------------------------------- |
| \\(O(1)\\)       | Constant     | Array indexing                  |
| \\(O(\log n)\\)  | Logarithmic  | Binary search                   |
| \\(O(n)\\)       | Linear       | Linear scan                     |
| \\(O(n\log n)\\) | Linearithmic | Merge sort                      |
| \\(O(n^2)\\)     | Quadratic    | Basic nested-loop comparisons   |
| \\(O(n^3)\\)     | Cubic        | Classical matrix multiplication |
| \\(O(2^n)\\)     | Exponential  | Enumerating all subsets         |
| \\(O(n!)\\)      | Factorial    | Enumerating all permutations    |

Growth comparison:

```
Better scalability
       |
       v
   O(1)
   O(log n)
   O(n)
   O(n log n)
   O(n²)
   O(n³)
   O(2ⁿ)
   O(n!)
       |
       v
Worse scalability
```

The ordering describes asymptotic growth, not necessarily the actual runtime for every finite input.

### **Why it matters**

Asymptotic analysis helps:

- Compare algorithms.
- Predict scalability.
- Identify bottlenecks.
- Evaluate data structures.
- Estimate computational feasibility.

## **3.3.3 Complexity Classes**

A complexity class groups computational problems according to the resources required to solve them.

### **TIME(f(n))**

The class TIME(f(n)) contains languages decidable by deterministic Turing machines within time \\(O(f(n))\\), subject to the adopted machine model.

### **SPACE(f(n))**

Contains languages decidable using \\(O(f(n))\\) space.

### **P**

P is the class of decision problems solvable by deterministic algorithms in polynomial time.

\\[ P=\bigcup\_{k\geq1}TIME(n^k) \\]

Examples:

- Graph connectivity.
- Shortest path.
- Minimum spanning tree.
- Primality testing.
- Sorting, when viewed through related decision formulations.

### **NP**

NP is the class of decision problems whose yes-instances have certificates verifiable in polynomial time by a deterministic algorithm.

Equivalently, NP is the class decidable by nondeterministic polynomial-time Turing machines.

**Example: SAT**

Given a Boolean formula, the question is whether there exists an assignment making the formula true.

A satisfying assignment can be checked in polynomial time.

### **co-NP**

co-NP contains complements of languages in NP.

A language belongs to co-NP if its no-instances for the corresponding NP problem have efficiently verifiable certificates.

### **PSPACE**

PSPACE contains problems solvable using polynomial space, without necessarily requiring polynomial time.

### **EXP**

EXP contains problems solvable in deterministic exponential time.

A common definition is:

\\[ EXP=\bigcup\_{k\geq1}TIME(2^{n^k}) \\]

### **BPP**

BPP is the class of decision problems solvable by randomized polynomial-time algorithms with bounded error probability, conventionally at most 1/3 on each input.

The error can be reduced through repetition.

### **Other important classes**

| Class   | Meaning                                           |
| ------- | ------------------------------------------------- |
| L       | Deterministic logarithmic space                   |
| NL      | Nondeterministic logarithmic space                |
| RP      | Randomized polynomial time with one-sided error   |
| co-RP   | Complement of RP                                  |
| ZPP     | Zero-error randomized polynomial time             |
| PH      | Polynomial hierarchy                              |
| EXPTIME | Common name for deterministic exponential time    |
| NEXP    | Nondeterministic exponential time                 |
| #P      | Counting problems associated with NP computations |

### **Basic relationships**

Known inclusions include:

\\[ P\subseteq NP\subseteq PSPACE\subseteq EXP \\]

Also:

\\[ P\subseteq BPP\subseteq PSPACE \\]

And:

\\[ P\subseteq coNP \\]

However, several important relationships remain unresolved.

For example:

- Is P equal to NP?
- Is NP equal to co-NP?
- Is P equal to BPP?
- Is PSPACE equal to EXP?

The exact relationships between many classes are open research questions.

## **3.3.4 P vs NP**

The P versus NP problem asks whether every decision problem whose solution can be verified efficiently can also be solved efficiently.

\\[ P\stackrel{?}{=}NP \\]

### **P**

Problems that can be solved in polynomial time.

### **NP**

Problems whose proposed yes-solutions can be verified in polynomial time.

### **Example: Sudoku**

A completed Sudoku board can be checked efficiently:

- Each row satisfies the rules.
- Each column satisfies the rules.
- Each subgrid satisfies the rules.

But finding a valid solution may require substantial search for generalized Sudoku instances.

This illustrates the distinction between finding and verifying a solution.

### **What if P = NP?**

If P = NP, every NP problem would have a polynomial-time algorithm.

Consequences would be enormous for:

- Optimization.
- Automated theorem proving.
- Scheduling.
- Cryptography.
- Artificial intelligence.
- Scientific discovery.

However, a polynomial-time algorithm might still have a very large exponent or constant factor, so P = NP would not automatically make every problem practically easy.

### **What if P ≠ NP?**

Some efficiently verifiable problems would not have polynomial-time algorithms.

This is the prevailing conjecture among complexity researchers, but it remains unproved.

### **Millennium Prize**

P vs NP is one of the Clay Mathematics Institute Millennium Prize Problems, with a prize of US$1 million for a valid solution.

**Recall:** P = solve efficiently; NP = verify efficiently; equality remains unknown.

## **3.3.5 NP-Hardness and NP-Completeness**

### **Polynomial-time reduction**

A language A is polynomial-time many-one reducible to B if there is a polynomial-time computable function f satisfying:

\\[ x\in A\iff f(x)\in B \\]

Notation:

\\[ A\leq_p B \\]

A polynomial reduction converts instances of one problem into instances of another while preserving their answers.

### **NP-hard**

A problem is NP-hard if every problem in NP can be polynomial-time reduced to it.

An NP-hard problem does not necessarily belong to NP.

It may be:

- An optimization problem.
- A search problem.
- A decision problem.
- A problem outside NP.

### **NP-complete**

A decision problem is NP-complete if:

1. It belongs to NP.
2. It is NP-hard.

Therefore:

\\[ NPC=NP\cap NP\text{-hard} \\]

### **Cook–Levin theorem**

The Cook–Levin theorem establishes that Boolean satisfiability (SAT) is NP-complete.

It was a foundational result in complexity theory.

### **Classic NP-complete problems**

| Problem           | Main question                                            |
| ----------------- | -------------------------------------------------------- |
| SAT               | Is there a satisfying Boolean assignment?                |
| 3-SAT             | Is there a satisfying assignment for a 3-CNF formula?    |
| CLIQUE            | Does a graph contain a clique of size at least k?        |
| Vertex Cover      | Is there a vertex cover of size at most k?               |
| Hamiltonian Cycle | Does a graph contain a cycle visiting every vertex once? |
| Subset Sum        | Is there a subset with the target sum?                   |
| TSP decision      | Is there a tour with cost at most k?                     |
| 3-Coloring        | Can vertices be colored using three colors?              |

### **How to prove NP-completeness**

```
Problem B
    |
    +--> Show B belongs to NP
    |
    +--> Choose known NP-complete problem A
    |
    +--> Construct polynomial reduction A <=p B
    |
    +--> Prove correctness of transformation
    |
    v
B is NP-complete
```

**Critical rule:** To prove B is NP-hard, reduce a known hard problem A to B, not B to A.

### **Why it matters**

NP-completeness helps identify problems for which polynomial-time exact algorithms are unlikely under the assumption \\(P\neq NP\\).

It guides the use of:

- Approximation.
- Heuristics.
- Parameterized algorithms.
- Special-case algorithms.
- Randomization.
- Constraint-solving techniques.

## **3.3.6 Approximation Algorithms**

Approximation algorithms produce solutions close to optimal when exact optimization is computationally difficult.

They are particularly useful for NP-hard optimization problems.

### **Approximation ratio**

For a minimization problem, an algorithm has approximation ratio \\(\rho\\) if:

\\[ \frac{ALG(I)}{OPT(I)}\leq\rho \\]

for every valid instance I, where:

- ALG(I): Algorithm's solution cost.
- OPT(I): Optimal solution cost.

For maximization problems, the ratio is commonly defined with the optimal value in the numerator, with conventions chosen to make the ratio at least one.

### **PTAS**

A Polynomial-Time Approximation Scheme provides an approximation within a factor of \\(1+\varepsilon\\) for minimization problems, for every fixed \\(\varepsilon>0\\).

Its running time is polynomial in input size for each fixed epsilon, but may depend non-polynomially on \\(1/\varepsilon\\).

### **FPTAS**

A Fully Polynomial-Time Approximation Scheme runs in time polynomial in both:

- Input size.
- \\(1/\varepsilon\\).

### **APX**

APX is a class of optimization problems that admit polynomial-time constant-factor approximation algorithms.

### **Common techniques**

**Greedy approximation**

Makes locally attractive choices according to a rule.

**LP relaxation**

Relaxes integer constraints to obtain a linear programming problem.

**LP rounding**

Converts a fractional solution into an integer solution.

**Primal-dual method**

Constructs primal and dual solutions together to derive approximation guarantees.

**Local search**

Improves a candidate solution through a sequence of local modifications.

**Randomized approximation**

Uses randomness to construct or improve approximate solutions.

### **Inapproximability**

Some problems cannot be approximated beyond particular thresholds unless widely believed complexity assumptions fail.

The PCP theorem provides foundational tools for proving many such inapproximability results.

**Why it matters**

Approximation algorithms are used in:

- Logistics.
- Scheduling.
- Resource allocation.
- Network design.
- Data clustering.
- Large-scale optimization.

## **3.3.7 Randomized Algorithms**

Randomized algorithms use random choices during computation.

They can provide better expected performance, simpler algorithms, or efficient probabilistic guarantees.

### **Las Vegas algorithms**

Las Vegas algorithms always return a correct answer, but their running time is random.

Example:

Randomized quicksort.

Its expected running time is:

\\[ O(n\log n) \\]

under the usual random-pivot model.

### **Monte Carlo algorithms**

Monte Carlo algorithms have a bounded running time but may return an incorrect answer with a small probability.

Example:

Miller–Rabin primality testing.

The error probability can be reduced by repeating independent rounds.

### **Comparison**

| Property     | Las Vegas            | Monte Carlo                 |
| ------------ | -------------------- | --------------------------- |
| Correctness  | Always correct       | May be wrong                |
| Running time | Random               | Bounded by algorithm design |
| Error        | Runtime variability  | Output error probability    |
| Example      | Randomized quicksort | Miller–Rabin                |

### **Randomized quicksort**

Random pivot selection helps avoid consistently poor pivot choices.

Expected complexity:

\\[ O(n\log n) \\]

Worst-case complexity remains:

\\[ O(n^2) \\]

### **Miller–Rabin**

A probabilistic primality test.

It can establish that a number is composite or report that it is probably prime.

For odd composite inputs, each independent round has a bounded false-prime probability, and repeated rounds reduce the error exponentially.

### **Karger's min-cut algorithm**

A randomized graph algorithm that repeatedly contracts randomly selected edges.

It finds a global minimum cut with a probability that can be improved through repetition.

### **Other randomized techniques**

- Random sampling.
- Randomized hashing.
- Monte Carlo simulation.
- Randomized selection.
- Randomized graph algorithms.
- Randomized numerical linear algebra.

**Why it matters**

Randomization can improve practical performance and provide algorithms for problems where deterministic approaches are expensive.

## **3.3.8 Amortized Analysis**

Amortized analysis studies the average cost per operation over a sequence of operations.

It does not require probabilistic assumptions.

An individual operation may be expensive, but a sequence of operations may still have a small average cost.

### **Aggregate method**

If n operations have total cost T(n):

\\[ Amortized\ cost=\frac{T(n)}n \\]

### **Accounting method**

Assign artificial costs to operations.

Some operations pay extra and accumulate credits that can cover future expensive operations.

### **Potential method**

Define a potential function:

\\[ \Phi(D) \\]

where D represents the data structure state.

Amortized cost:

\\[ \hat c_i=c_i+\Phi(D_i)-\Phi(D\_{i-1}) \\]

where:

- \\(c_i\\): Actual cost.
- \\(\hat c_i\\): Amortized cost.

### **Example: Dynamic array**

A dynamic array doubles its capacity when it becomes full.

```
Capacity 4:
[A][B][C][D]

Next insertion:
Allocate capacity 8
Copy existing elements
Insert new element

Capacity 8:
[A][B][C][D][E][ ][ ][ ]
```

An insertion normally costs O(1), but an insertion that triggers resizing costs O(n).

Across n insertions, the total copying cost is O(n).

Therefore:

\\[ \text{Amortized insertion cost}=O(1) \\]

### **Applications**

- Dynamic arrays.
- Hash tables.
- Union-find structures.
- Splay trees.
- Incremental algorithms.
- Memory allocators.

**Recall:** Amortized analysis = sequence-based cost, not average-case probability.

# **3.4 Advanced Complexity Theory**

Advanced complexity theory studies more sophisticated computational resources and models.

It explores how computation behaves under:

- Counting requirements.
- Limited memory.
- Interaction.
- Randomness.
- Quantum mechanics.
- Parameter restrictions.
- Fine-grained algorithmic assumptions.
- Circuit and proof complexity.

## **3.4.1 Counting Complexity — #P**

Decision complexity asks whether a solution exists.

Counting complexity asks how many solutions exist.

### **#P**

\#P is a class of counting problems associated with the number of accepting computation paths of a nondeterministic polynomial-time machine.

### **Example: #SAT**

Given a Boolean formula, #SAT asks:

How many satisfying assignments exist?

Compare:

| Problem | Question                                       |
| ------- | ---------------------------------------------- |
| SAT     | Does at least one satisfying assignment exist? |
| #SAT    | How many satisfying assignments exist?         |

### **Relationship to NP**

The decision version of a #P problem is often in NP, but counting the number of solutions can be substantially harder than merely deciding whether a solution exists.

### **Permanent**

The permanent of a square matrix A is:

\\[ perm(A)=\sum\_{\sigma\in S_n}\prod\_{i=1}^{n}a\_{i,\sigma(i)} \\]

Unlike the determinant, the permanent has no alternating sign factor.

Computing the permanent of a general matrix with nonnegative integer entries is #P-complete under standard reductions.

### **Other counting problems**

- Counting perfect matchings.
- Counting satisfying assignments.
- Counting graph colorings.
- Counting Hamiltonian cycles.
- Counting paths.
- Counting database query results.

### **Why it matters**

Counting complexity is important in:

- Probabilistic inference.
- Statistical physics.
- Bayesian networks.
- Combinatorial enumeration.
- Probabilistic programming.
- Approximate counting.

## **3.4.2 PSPACE and PSPACE-Completeness**

PSPACE contains problems solvable using polynomial memory.

The algorithm may take much longer than polynomial time.

\\[ PSPACE=\bigcup\_{k\geq1}SPACE(n^k) \\]

### **PSPACE-complete**

A problem is PSPACE-complete if:

1. It belongs to PSPACE.
2. Every problem in PSPACE can be reduced to it using an appropriate polynomial-time reduction.

### **Quantified Boolean Formula (QBF)**

QBF extends Boolean satisfiability with universal and existential quantifiers.

Example:

\\[ \forall x\exists y,\quad (x\lor y) \\]

The problem asks whether the quantified formula is true.

The general QBF problem is PSPACE-complete.

### **Why QBF is harder than SAT**

SAT asks whether there exists an assignment satisfying a formula.

QBF allows alternating existential and universal quantifiers, creating a much richer decision structure.

### **Applications and examples**

- Generalized games.
- Planning.
- Model checking.
- Program verification.
- Logical reasoning.
- Configuration analysis.

**Important distinction**

PSPACE-completeness does not imply that every instance is practically impossible. Restricted instances and specialized algorithms can be efficient.

## **3.4.3 Interactive Proof Systems**

Interactive proofs involve communication between two parties:

- Prover: Attempts to convince the verifier.
- Verifier: Checks whether the claim is valid.

The prover may have unlimited computational power in the theoretical model, while the verifier is computationally bounded.

### **Basic structure**

```
       Prover
          |
          | Message
          v
       Verifier
          |
          | Challenge
          v
       Prover
          |
          | Response
          v
       Verifier
          |
          v
      Accept / Reject
```

### **Completeness**

If a statement is true, an honest prover should convince the verifier with high probability.

### **Soundness**

If a statement is false, a dishonest prover should not be able to convince the verifier except with small probability.

### **IP**

IP is the class of problems having interactive proof systems with polynomial-time probabilistic verifiers and polynomially bounded interaction.

### **Shamir's theorem**

A major result establishes:

\\[ IP=PSPACE \\]

This demonstrates the power of interaction in computational proof systems.

### **Arthur–Merlin protocols**

Arthur–Merlin protocols are interactive proof systems where the verifier's random choices are public.

They provide a useful framework for understanding randomized proof systems.

### **Zero-knowledge proofs**

A zero-knowledge proof allows a prover to demonstrate knowledge of a fact without revealing the underlying secret itself.

Important properties:

- Completeness.
- Soundness.
- Zero knowledge.

### **Applications**

- Cryptographic authentication.
- Privacy-preserving verification.
- Secure protocols.
- Blockchain systems.
- Proof systems.
- Computational complexity theory.

## **3.4.4 PCP Theorem**

PCP stands for Probabilistically Checkable Proof.

The PCP theorem establishes a surprising relationship between proof verification and approximation hardness.

A standard characterization is:

\\[ NP=PCP(O(\log n),O(1)) \\]

Informally, every NP language has proofs that can be verified using:

- \\(O(\log n)\\) random bits.
- \\(O(1)\\) queried proof bits.

The verifier has a bounded probability of accepting an invalid proof.

### **Why it is surprising**

A conventional verifier may need to inspect a large portion of a proof.

A PCP verifier can use randomness and inspect only a constant number of proof locations while retaining strong verification guarantees.

### **Implications**

The PCP theorem is central to:

- Approximation hardness.
- Complexity theory.
- Error-correcting codes.
- Proof verification.
- Hardness of approximation.

### **Max-3SAT example**

A well-known consequence concerns the difficulty of approximating Max-3SAT.

The PCP theorem and related hardness results establish approximation thresholds under complexity assumptions.

The exact approximation threshold requires careful specification of the problem variant and assumptions; the theorem is not simply a blanket statement that every Max-3SAT instance has a universal 7/8 approximation barrier.

## **3.4.5 Quantum Complexity Theory**

Quantum complexity studies computational problems using quantum computational models.

Quantum computers use quantum states and operations to process information.

### **Qubits**

A qubit is a two-dimensional quantum state:

\\[ |\psi\rangle=\alpha|0\rangle+\beta|1\rangle \\]

where:

\\[ |\alpha|^2+|\beta|^2=1 \\]

The amplitudes may be complex numbers.

### **Quantum operations**

Quantum computation uses:

- Quantum gates.
- Unitary transformations.
- Measurement.
- Quantum circuits.
- Entanglement.

### **BQP**

BQP is the class of decision problems solvable by a uniform family of polynomial-size quantum circuits with bounded error probability.

It is commonly interpreted as the quantum analogue of efficient randomized computation.

### **QMA**

QMA is a quantum complexity class analogous in some ways to NP.

A quantum verifier checks a quantum proof or witness using a polynomial-time quantum computation.

### **Shor's algorithm**

Shor's algorithm efficiently solves integer factorization and discrete logarithm problems on a sufficiently capable fault-tolerant quantum computer.

This has implications for widely used public-key cryptographic systems.

### **Grover's algorithm**

Grover's algorithm provides a quadratic speedup for unstructured search.

A search problem with N possible candidates can be searched using approximately:

\\[ O(\sqrt N) \\]

oracle queries rather than O(N).

### **Quantum complexity relationships**

Some known relationships include:

\\[ BQP\subseteq PSPACE \\]

and:

\\[ BPP\subseteq BQP \\]

The exact relationships between BQP and other major classes, such as NP, remain unresolved.

### **Quantum advantage**

Quantum advantage refers to a demonstrated computational advantage over classical approaches for a particular task under specified assumptions and performance criteria.

It does not imply that quantum computers outperform classical computers on every problem.

### **Applications**

- Quantum chemistry.
- Quantum simulation.
- Cryptography.
- Optimization research.
- Quantum information.
- Materials science.

**Recall:** BQP = efficient bounded-error quantum computation; QMA = quantum proof verification.

## **3.4.6 Parameterized Complexity**

Parameterized complexity studies whether computationally difficult problems become manageable when some parameter is small.

Instead of measuring complexity only in terms of input size n, it also considers a parameter k.

### **Fixed-Parameter Tractable (FPT)**

A problem is fixed-parameter tractable if it can be solved in:

\\[ O(f(k)n^c) \\]

where:

- k: Parameter.
- f(k): Arbitrary computable function of k.
- c: Constant independent of k.

The important feature is that the exponent of n does not depend on k.

### **Example: Vertex Cover**

Given a graph and an integer k, determine whether there is a vertex cover of size at most k.

An FPT algorithm may use a branching strategy whose exponential behavior depends on k rather than the total graph size.

### **Kernelization**

Kernelization reduces an instance to a smaller equivalent instance whose size is bounded by a function of the parameter.

```
Original instance
       |
       v
 Kernelization
       |
       v
 Smaller equivalent instance
       |
       v
 Solve reduced instance
       |
       v
 Translate answer
```

### **W-hierarchy**

The W-hierarchy classifies parameterized problems according to parameterized hardness.

Important classes include:

- FPT.
- W[1].
- W[2].
- W[3].
- Higher W classes.

W[1]-hardness is commonly interpreted as evidence that a problem is unlikely to be FPT, although this is conditional on standard complexity assumptions.

### **Applications**

- Graph algorithms.
- Bioinformatics.
- Scheduling.
- Model checking.
- Constraint satisfaction.
- Network analysis.

## **3.4.7 Fine-Grained Complexity**

Fine-grained complexity studies precise running-time improvements and conditional lower bounds.

Traditional complexity theory may classify a problem as polynomial-time solvable.

Fine-grained complexity asks whether an algorithm can improve from:

\\[ O(n^3) \\]

to:

\\[ O(n^{2.9}) \\]

or whether such an improvement is unlikely under a particular hypothesis.

### **Strong Exponential Time Hypothesis (SETH)**

SETH is a conjecture about the time required to solve k-SAT as k grows.

Informally, it asserts that there is no uniform algorithm that solves all k-SAT instances in time:

\\[ O(2^{(1-\varepsilon)n}) \\]

for a fixed positive epsilon across all sufficiently large k, under the standard formulation.

### **3SUM conjecture**

The 3SUM problem asks whether there exist three values whose sum is zero.

A common version of the conjecture states that no truly subquadratic algorithm exists for the standard problem under an appropriate computational model.

### **Conditional lower bounds**

Researchers use conjectures such as SETH and 3SUM to establish that substantial algorithmic improvements would contradict these assumptions.

### **Why it matters**

Fine-grained complexity helps distinguish between:

- An algorithm that is theoretically polynomial.
- An algorithm that is realistically scalable.
- An algorithm that may be close to the best possible under current assumptions.

Applications include:

- Dynamic programming.
- Graph algorithms.
- Computational geometry.
- String algorithms.
- Database query processing.

## **3.4.8 Meta-Complexity**

Meta-complexity studies the computational difficulty of analyzing the complexity of computational objects.

Instead of only asking how hard a problem is, it asks how difficult it is to determine or characterize that hardness.

### **Kolmogorov complexity**

Kolmogorov complexity measures the length of the shortest program that produces a particular string on a fixed universal computational model.

\\[ K(x)=\min\_{p:U(p)=x}|p| \\]

It is uncomputable in general.

### **Time-bounded Kolmogorov complexity**

Time-bounded Kolmogorov complexity restricts the amount of time allowed for the generating program.

A common notation is:

\\[ K^t(x) \\]

meaning the shortest program that produces x within time t under the chosen definition.

### **Minimum Circuit Size Problem (MCSP)**

Given a Boolean function represented by its truth table and a size bound k, determine whether a Boolean circuit of size at most k computes that function.

MCSP is an important meta-complexity problem.

Its precise complexity status depends on the formulation and representation.

### **Why it matters**

Meta-complexity connects:

- Circuit complexity.
- Cryptography.
- Learning theory.
- Kolmogorov complexity.
- Proof complexity.
- Algorithmic information theory.

## **3.4.9 Circuit Complexity**

Circuit complexity studies the size and depth of Boolean circuits needed to compute functions.

A Boolean circuit is a directed acyclic graph of logic gates.

### **Circuit size**

The number of gates in a circuit.

### **Circuit depth**

The maximum number of gates along a path from an input to an output.

### **Circuit families**

A circuit family is a sequence of circuits, usually one for each input length.

### **Important circuit classes**

| Class  | General description                                                                          |
| ------ | -------------------------------------------------------------------------------------------- |
| AC⁰    | Constant-depth circuits with unbounded-fan-in AND, OR and NOT gates                          |
| NC     | Problems efficiently solvable by uniform polylogarithmic-depth circuits with polynomial size |
| P/poly | Languages with polynomial-size circuit families, not necessarily efficiently constructible   |

### **Circuit lower bounds**

Circuit lower bounds establish that a particular Boolean function requires circuits of at least a certain size or depth.

Strong general circuit lower bounds are a major open area of theoretical computer science.

### **Applications**

- Parallel computation.
- Hardware design.
- Cryptographic security.
- Boolean function analysis.
- Computational complexity research.

## **3.4.10 Proof Complexity**

Proof complexity studies the size and structure of formal proofs.

It asks how many symbols, clauses, or inference steps are needed to prove a statement within a particular proof system.

### **Important proof systems**

- Resolution.
- Extended resolution.
- Cutting planes.
- Polynomial calculus.
- Frege systems.
- Extended Frege systems.

### **Resolution**

Resolution is a rule for deriving clauses from other clauses.

Example:

\\[ (A\lor B) \\]

\\[ (¬A\lor C) \\]

can resolve to:

\\[ (B\lor C) \\]

Resolution is widely used in SAT solving.

### **Proof size**

Proof size measures the amount of representation required for a proof.

Some statements have short proofs in one system but require substantially longer proofs in another.

### **Why it matters**

Proof complexity helps understand:

- SAT solver performance.
- Automated theorem proving.
- Formal verification.
- Logical reasoning.
- Lower bounds in computational complexity.

## **3.4.11 Complexity of Communication**

Communication complexity studies how much information two or more parties must exchange to compute a function when they hold different parts of the input.

### **Basic model**

Two parties, Alice and Bob, receive separate inputs.

They communicate according to a protocol to determine a function:

\\[ f(x,y) \\]

### **Communication cost**

The communication cost is the number of bits exchanged under a specified protocol.

### **Deterministic communication complexity**

Both parties follow a deterministic communication protocol.

### **Randomized communication complexity**

The protocol may use randomness and can have bounded error.

### **Important problem: Equality**

Alice holds x and Bob holds y.

They want to determine whether:

\\[ x=y \\]

The communication required depends on the protocol model and allowed error.

### **Applications**

- Distributed computing.
- Database query processing.
- Parallel algorithms.
- Streaming algorithms.
- Lower bounds for computational problems.

## **3.4.12 Streaming Complexity**

Streaming algorithms process large data sequences using limited memory.

They are useful when storing the entire dataset is impractical.

### **Streaming model**

```
Input Stream
     |
     v
+------------------+
| Streaming        |
| Algorithm        |
|                  |
| Small Memory     |
+------------------+
     |
     v
Approximate Result
```

### **Important problems**

- Counting distinct elements.
- Frequency estimation.
- Heavy-hitter detection.
- Approximate medians.
- Quantile estimation.
- Graph stream analysis.

### **Common techniques**

- Random sampling.
- Hashing.
- Sketching.
- Bloom filters.
- Count-Min Sketch.
- HyperLogLog.
- Reservoir sampling.

### **Space complexity**

The goal is often to use memory much smaller than the input size.

### **Why it matters**

Streaming complexity is important in:

- Network monitoring.
- Large-scale analytics.
- Telemetry.
- Security event processing.
- Real-time data systems.
- IoT systems.

# **3.5 Computational Models and Complexity: An Integrated View**

Different models have different computational power and resource requirements.

| Model                               | Memory capability                | Language or problem class        |
| ----------------------------------- | -------------------------------- | -------------------------------- |
| DFA                                 | Finite state                     | Regular languages                |
| NFA                                 | Finite state with nondeterminism | Regular languages                |
| PDA                                 | Stack                            | Context-free languages           |
| LBA                                 | Linearly bounded tape            | Context-sensitive languages      |
| Turing machine                      | Unbounded tape                   | Recursively enumerable languages |
| Polynomial-time TM                  | Polynomial time                  | P                                |
| Nondeterministic polynomial-time TM | Polynomial-time nondeterminism   | NP                               |
| Polynomial-space TM                 | Polynomial space                 | PSPACE                           |
| Quantum circuit                     | Quantum state and gates          | BQP and related classes          |

## **3.5.1 Automata vs Computability vs Complexity**

| Question                                     | Area                       |
| -------------------------------------------- | -------------------------- |
| What strings are valid?                      | Formal language theory     |
| What machine recognizes a language?          | Automata theory            |
| Can a problem be computed at all?            | Computability theory       |
| Does an algorithm always halt?               | Computability theory       |
| Can a problem be solved efficiently?         | Complexity theory          |
| Is a problem NP-complete?                    | Complexity theory          |
| Can an approximation be guaranteed?          | Approximation complexity   |
| How much memory is needed?                   | Space complexity           |
| Can quantum computation improve performance? | Quantum complexity         |
| Can a proof be checked with few queries?     | Interactive and PCP theory |

## **3.5.2 Practical Applications**

| Application                       | Relevant theory                                      |
| --------------------------------- | ---------------------------------------------------- |
| Compiler lexical analysis         | DFA, NFA, regular expressions                        |
| Compiler parsing                  | CFG, PDA, LL and LR parsing                          |
| Programming language verification | Logic, computability, complexity                     |
| Static analysis                   | Program semantics, undecidability                    |
| SAT and SMT solving               | NP-completeness, logic, proof complexity             |
| Cryptography                      | Number theory, reductions, complexity                |
| Database optimization             | Graphs, complexity, approximation                    |
| Scheduling                        | NP-hardness, approximation, parameterized complexity |
| Network routing                   | Graph algorithms, complexity                         |
| AI planning                       | Search, PSPACE, complexity                           |
| Quantum algorithms                | BQP and quantum complexity                           |
| Big-data analytics                | Streaming complexity                                 |
| Formal verification               | Automata, temporal logic, model checking             |

# **3.6 Practical Tools and Research Environment**

Theory of Computation can be studied through mathematical proofs and small computational experiments.

The following open-source tools are useful.

| Tool           | Purpose                                         |
| -------------- | ----------------------------------------------- |
| JFLAP          | Construct and simulate automata and grammars    |
| Automata Tutor | Practice automata and formal language problems  |
| Graphviz       | Draw state machines and transition graphs       |
| ANTLR          | Generate parsers from grammars                  |
| GNU Bison      | Build LR parsers                                |
| Flex           | Generate lexical analyzers                      |
| Z3             | Solve logical and mathematical constraints      |
| MiniSat        | Solve Boolean satisfiability problems           |
| Lean           | Formalize mathematical proofs                   |
| Coq            | Construct machine-checked proofs                |
| Isabelle       | Formal verification and mathematical proofs     |
| Python         | Implement algorithm simulations and experiments |

### **Suggested laboratory exercises**

**Lab 1 — Finite automata**

- Build a DFA that accepts binary strings ending in `01`.
- Build an automaton that accepts strings containing an even number of zeros.
- Convert an NFA to an equivalent DFA.
- Minimize the resulting DFA.

**Lab 2 — Regular expressions**

- Create expressions for identifiers and integer literals.
- Compare regular expressions with equivalent finite automata.
- Experiment with patterns that cannot be described by classical regular languages.

**Lab 3 — Context-free grammars**

- Write a grammar for arithmetic expressions.
- Construct parse trees.
- Demonstrate ambiguity.
- Rewrite the grammar to enforce precedence.

**Lab 4 — Pushdown automata**

- Construct a PDA for balanced parentheses.
- Simulate push and pop operations.
- Explore the difference between deterministic and nondeterministic PDAs.

**Lab 5 — Turing machines**

- Design a machine that recognizes a simple language.
- Simulate a machine that increments a binary number.
- Explore halting and non-halting executions.

**Lab 6 — Complexity**

- Compare linear search and binary search.
- Measure sorting algorithms across increasing input sizes.
- Explore exponential subset enumeration.
- Compare exact and approximate solutions.

**Lab 7 — SAT and reductions**

- Encode simple logical problems as SAT.
- Solve them with a SAT solver.
- Experiment with reductions between small decision problems.

**Lab 8 — Parameterized algorithms**

- Implement a simple branching algorithm for Vertex Cover.
- Observe how running time changes with parameter k.
- Compare with brute-force enumeration.

# **3.7 Common Misconceptions**

| Misconception                                                                    | Correct understanding                                                                                                |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| NFA is more powerful than DFA                                                    | They recognize exactly the same regular languages                                                                    |
| Every regular expression has a practical engine equivalent to a finite automaton | Classical regular expressions correspond to finite automata; practical regex engines may include additional features |
| Every grammar is context-free                                                    | Grammars can be regular, context-free, context-sensitive, or unrestricted                                            |
| A PDA has unlimited general-purpose memory                                       | A standard PDA has a single stack, which is more restricted than a Turing machine tape                               |
| A Turing machine is a physical machine                                           | It is an abstract mathematical model                                                                                 |
| Every recognizable language is decidable                                         | A recognizer may loop forever on nonmembers                                                                          |
| The halting problem means no program can determine whether another program halts | It means no single algorithm can correctly decide every program-input pair                                           |
| NP means non-polynomial                                                          | NP means nondeterministic polynomial time, equivalently polynomial-time verifiable decision problems                 |
| NP-complete means impossible to solve                                            | It means no polynomial-time algorithm is known; practical instances may still be manageable                          |
| NP-hard problems must be in NP                                                   | NP-hard problems need not belong to NP                                                                               |
| Polynomial time always means practical                                           | High polynomial degrees and large constants can make algorithms impractical                                          |
| Randomized algorithms are incorrect                                              | Some are always correct; others have bounded error                                                                   |
| P vs NP has been solved                                                          | It remains open                                                                                                      |
| Quantum computers solve all NP-complete problems efficiently                     | No such general result is known                                                                                      |
| Undecidable means impossible to solve any instance                               | Some instances can be solved; no general decider exists                                                              |

# **3.8 Suggested Learning and Mastery Checklist**

## **Automata and Formal Languages**

- Explain alphabets, strings, and formal languages.
- Perform language operations.
- Understand the Chomsky hierarchy.
- Construct DFAs.
- Construct NFAs.
- Convert NFAs to DFAs.
- Minimize DFAs.
- Write regular expressions.
- Apply the regular-language pumping lemma.
- Understand Myhill–Nerode equivalence.
- Define context-free grammars.
- Construct derivations and parse trees.
- Detect ambiguous grammars.
- Convert simple grammars to normal forms.
- Construct pushdown automata.
- Understand LL and LR parsing.
- Explain context-sensitive grammars.

## **Computability**

- Define Turing machines.
- Simulate basic Turing machine transitions.
- Explain universal computation.
- Understand the Church–Turing thesis.
- Distinguish decidable and recognizable languages.
- Explain co-recognizability.
- Understand the halting problem proof.
- Explain Rice's theorem.
- Perform basic many-one reductions.
- Understand the Post correspondence problem.
- Explain the Busy Beaver function.
- Distinguish computability from computational efficiency.

## **Complexity**

- Understand time and space complexity.
- Use asymptotic notation.
- Distinguish worst-case, average-case and amortized analysis.
- Explain P, NP, co-NP, PSPACE and EXP.
- Understand the P vs NP problem.
- Distinguish NP-hard and NP-complete.
- Prove basic NP-completeness results using reductions.
- Understand approximation ratios.
- Distinguish PTAS and FPTAS.
- Explain randomized algorithms.
- Apply aggregate, accounting and potential methods.

## **Advanced Complexity**

- Understand #P and #SAT.
- Explain PSPACE-completeness.
- Understand QBF.
- Describe interactive proofs.
- Explain the PCP theorem at a high level.
- Understand BQP and QMA.
- Explain fixed-parameter tractability.
- Understand kernelization.
- Explain SETH and conditional lower bounds.
- Understand circuit complexity.
- Understand proof complexity.
- Explain communication and streaming complexity.
- Recognize major open problems in complexity theory.

# **3.9 Quick Reference**

| Concept                 | Essential takeaway                                                     |
| ----------------------- | ---------------------------------------------------------------------- |
| Formal language         | Set of strings over an alphabet                                        |
| DFA                     | Deterministic finite-state recognizer                                  |
| NFA                     | Nondeterministic finite-state recognizer                               |
| Regular language        | Recognizable by finite automata                                        |
| Regular expression      | Algebraic description of regular languages                             |
| Pumping lemma           | Necessary property useful for proving non-regularity                   |
| CFG                     | Grammar with one nonterminal on each production's left side            |
| PDA                     | Automaton with a stack                                                 |
| Context-free language   | Language recognized by an NPDA                                         |
| Turing machine          | General mathematical model of computation                              |
| Church–Turing thesis    | Effective computation can be modeled by Turing machines                |
| Decidable               | Membership can always be determined with termination                   |
| Recognizable            | Yes-instances can be accepted                                          |
| Halting problem         | Undecidable general termination problem                                |
| Rice's theorem          | Nontrivial semantic properties of recognized languages are undecidable |
| Reduction               | Transform one problem into another                                     |
| P                       | Polynomial-time solvable                                               |
| NP                      | Polynomial-time verifiable                                             |
| co-NP                   | Complements of NP problems                                             |
| PSPACE                  | Polynomial-space solvable                                              |
| EXP                     | Exponential-time solvable                                              |
| NP-hard                 | At least as hard as every NP problem under polynomial reductions       |
| NP-complete             | Both NP and NP-hard                                                    |
| Approximation           | Efficient near-optimal solution                                        |
| Las Vegas               | Always correct, random runtime                                         |
| Monte Carlo             | Bounded runtime, possible error                                        |
| Amortized analysis      | Average cost over an operation sequence                                |
| #P                      | Counting complexity                                                    |
| IP                      | Interactive proof systems                                              |
| PCP                     | Probabilistically checkable proofs                                     |
| BQP                     | Efficient bounded-error quantum computation                            |
| FPT                     | Efficient when a parameter is fixed or small                           |
| Fine-grained complexity | Precise algorithmic upper and conditional lower bounds                 |
| Meta-complexity         | Complexity of measuring computational complexity                       |

## **3.10 The Central Ideas to Remember**

Theory of Computation can be reduced to three fundamental questions:

**1. What can be recognized?**

Automata and formal languages describe the structures that different computational models can recognize.

**2. What can be computed?**

Computability theory establishes whether an algorithm exists at all and identifies problems that are undecidable.

**3. How efficiently can it be computed?**

Complexity theory measures computational resources and classifies problems according to their difficulty.

```
             WHAT CAN BE COMPUTED?
                       |
                       v
              WHAT CAN BE RECOGNIZED?
                       |
                       v
             CAN AN ALGORITHM EXIST?
                       |
                       v
              HOW MUCH DOES IT COST?
                       |
                       v
             CAN IT BE MADE EFFICIENT?
                       |
                       v
          WHAT ARE THE COMPUTATIONAL LIMITS?
```

**Core principle:** An algorithm can be correct but computationally expensive; a problem can be recognizable but undecidable; and some problems cannot be solved by any general algorithm. Theory of Computation provides the mathematical tools to understand these boundaries.