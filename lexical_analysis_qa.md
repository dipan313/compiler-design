# Lexical Analysis - Unit 2 MAKAUT University
## Compiler Design - Comprehensive Question Bank

---

## SHORT ANSWER QUESTIONS (2-4 Marks)

### Role and Functions of Lexical Analyzer

1. **Define lexical analysis and explain the role of the lexical analyzer in compilation.**
   - What are the primary responsibilities of a lexical analyzer?
   - How does it interact with the parser and symbol table?

2. **What is the relationship between the lexical analyzer, parser, and symbol table?**
   - Explain the flow of information between these components.

3. **List the main functions/tasks performed by a lexical analyzer.**
   - Removing whitespace and comments
   - Token recognition and generation
   - Error detection and reporting
   - Symbol table interaction

4. **Why is lexical analysis separated from syntax analysis?**
   - Advantages of this separation
   - How does it simplify compiler design?

5. **Explain the role of lexical analyzer in error detection and reporting.**
   - What types of errors can a lexical analyzer detect?

### Tokens, Patterns, and Lexemes

6. **Define token, pattern, and lexeme with examples.**
   - Give examples from a simple program statement

7. **What is the difference between a token and a lexeme?**
   - Provide examples to illustrate the difference

8. **Explain what a token pattern is and how it is specified.**
   - Role of regular expressions in defining patterns

9. **For the statement `int count = 42;`, identify all tokens, lexemes, and their patterns.**

10. **Define the term "attribute value" in the context of tokens.**
    - How is it used and why is it important?

11. **What is the format of a token produced by the lexical analyzer?**
    - Explain the pair format: <Token Name, Attribute Value>

12. **Distinguish between reserved words (keywords) and identifiers at the lexical level.**
    - How are they recognized differently?

### Regular Expressions and Patterns

13. **What is a regular expression and why is it used in lexical analysis?**

14. **Write regular expressions for the following patterns:**
    - Identifiers (starting with letter or underscore, followed by alphanumerics)
    - Integer constants
    - Floating-point numbers
    - String literals
    - Comments (single-line and multi-line)

15. **Explain the following regular expression operators:**
    - Concatenation (.)
    - Alternation (|)
    - Kleene star (*)
    - Plus (+)
    - Question mark (?)

16. **Construct regular expressions for the following languages:**
    - All strings of 0s and 1s
    - Strings that start with 'a' and end with 'b'
    - Strings that do not contain the substring "011"
    - All binary strings of odd length

### Finite Automata - Basic Concepts

17. **Define Deterministic Finite Automata (DFA) and Non-deterministic Finite Automata (NFA).**
    - What are the key differences?

18. **What is the difference between DFA and NFA?**
    - Provide examples of each

19. **Define the formal mathematical model of a finite automaton.**
    - Q, Σ, δ, q0, F

20. **What is an epsilon (ε) transition?**
    - Why is it allowed in NFAs but not in DFAs?

21. **Explain the concept of "look-ahead" in finite automata.**
    - Why is it important in lexical analysis?

22. **What is the relationship between regular languages and finite automata?**
    - Can DFAs and NFAs recognize the same set of languages?

23. **Explain ε-closure in the context of NFAs.**
    - Why is it important during NFA to DFA conversion?

### Input Buffering

24. **Explain the need for input buffering in lexical analysis.**
    - What problem does it solve?

25. **Describe the one-buffer scheme for input buffering.**
    - What are its limitations?

26. **Describe the two-buffer (paired buffer) scheme.**
    - How does it improve upon the one-buffer scheme?
    - What are sentinels and their role?

27. **What is a sentinel in the context of input buffering?**
    - Why is it used and what character is typically used as a sentinel?

28. **Explain how the forward pointer (fp) and lexeme-begin pointer (bp) work in input buffering.**

29. **What are the advantages and disadvantages of buffering techniques?**

30. **How does input buffering improve the efficiency of lexical analysis?**

---

## LONG ANSWER QUESTIONS (6-10 Marks)

### Conversion and Construction Questions

31. **Explain Thompson's construction algorithm with examples.**
    - Convert the regular expression `(a|b)*abb` to NFA using Thompson's construction
    - Show step-by-step process

32. **Describe the process of converting a regular expression to an NFA.**
    - Explain the algorithm
    - Provide a detailed worked example

33. **Explain the subset construction algorithm for converting NFA to DFA.**
    - What is the mathematical principle behind it?
    - Show with an example

34. **Convert the following NFA to an equivalent DFA:**
    - Provide state transitions for NFA accepting strings ending with "01"
    - Show the subset construction process

35. **Demonstrate the conversion from regular expression to DFA.**
    - Example: Regular expression `1(0|1)*0`
    - Show intermediate NFA and final DFA

36. **What is the relationship between NFA and DFA in terms of:**
    - Recognizing power
    - Number of states
    - Complexity of implementation

### Design and Implementation Questions

37. **Design a DFA that accepts:**
    - All strings of 0s and 1s ending with "00"
    - All strings over {a,b} that do not contain "ab" as a substring
    - Identifiers (starting with letter, followed by alphanumerics or underscores)
    - Numbers with optional decimal points

38. **Discuss the design of a lexical analyzer generator (Lex).**
    - Architecture and components
    - How it works

39. **Explain the structure of a Lex specification file.**
    - Three sections and their purposes
    - Give examples of each section

40. **Design a Lex program to recognize:**
    - Keywords (if, else, while, for, etc.)
    - Identifiers
    - Numbers
    - Operators
    - Comments

41. **Explain the concept of ambiguity in lexical analysis.**
    - How does Lex resolve ambiguities?
    - Longest match rule and rule order precedence

42. **Describe the implementation of a table-driven lexical analyzer.**
    - How DFA transition tables are used
    - Performance considerations

43. **Discuss the implementation of lookahead in lexical analysis.**
    - Why is it necessary?
    - Examples where lookahead is critical

### Error Handling and Recovery

44. **Explain different error recovery strategies in lexical analysis.**
    - Panic mode recovery
    - Transposition of adjacent characters
    - Deletion of characters
    - Insertion of characters
    - Replacement of characters
    - Provide examples for each

45. **How should a lexical analyzer handle the following errors:**
    - Invalid identifiers (e.g., `2var`, `var@name`)
    - Unterminated string literals
    - Invalid escape sequences
    - Unexpected characters

46. **Discuss the role of the error handler in lexical analysis.**
    - Detection, reporting, and recovery

### Symbol Table and Lexical Analysis

47. **Explain the interaction between the lexical analyzer and symbol table.**
    - When and how are identifiers inserted?
    - What information is stored?

48. **Describe the structure of symbol table entries created during lexical analysis.**
    - What attributes are stored for identifiers?
    - How are multiple declarations handled?

49. **How does the lexical analyzer use the symbol table to distinguish between keywords and identifiers?**
    - Give examples

---

## PROBLEM-SOLVING QUESTIONS (8-15 Marks)

### Regular Expression Problems

50. **Construct regular expressions for the following languages:**
    - All identifiers in C (start with letter or underscore)
    - All integer constants (including hexadecimal with 0x prefix)
    - All floating-point numbers in scientific notation
    - Single and multi-line comments
    - String literals with escape sequences

51. **Write a regular expression that accepts:**
    - Binary strings with even number of 0s
    - All strings over {a,b,c} that contain at least one 'a'
    - Strings that start and end with the same character
    - No consecutive repeated characters

52. **Analyze the ambiguity in the following scenario:**
    - Input: `abc123def`
    - Patterns: `[a-z]+`, `[0-9]+`, `[a-zA-Z]+`
    - How would a lexical analyzer tokenize this?

### NFA and DFA Construction Problems

53. **Construct NFA for the regular expression `(a|b)*a(a|b)` using Thompson's construction.**

54. **Given an NFA, convert it to an equivalent DFA for the language accepting strings with "01" as substring.**

55. **Design a DFA that accepts all strings over {0,1}:**
    - Containing exactly two 0s
    - Having length ≥ 2
    - With odd number of 1s
    - Not containing substring "11"

56. **Minimize the following DFA (merge equivalent states if possible).**
    - Provide a state transition diagram for a complete example

57. **Construct a DFA for recognizing the following tokens:**
    - Keywords: `if`, `else`, `while`
    - Identifiers
    - Integer and floating-point numbers
    - Operators: `+`, `-`, `*`, `/`, `=`, `==`

### Lex Implementation Problems

58. **Write a complete Lex specification to recognize:**
    - All C language keywords
    - Identifiers
    - Integer and floating-point constants
    - Strings with proper escape sequence handling
    - Single and multi-line comments
    - All operators and punctuation

59. **Design a Lex program for a simple calculator language that recognizes:**
    - Numbers (with optional decimal point)
    - Operators: +, -, *, /, ^
    - Parentheses
    - Assignment operator =
    - Comments

60. **Explain how Lex would handle the following ambiguous patterns:**
    - `if` vs. identifier starting with `if`
    - `=` vs. `==`
    - Integer vs. floating-point number

### Comprehensive Scenario Problems

61. **Analyze the lexical analysis of the statement: `int x = 42.5; // This is a comment`**
    - Identify all tokens
    - Show lexemes
    - Describe the role of each component
    - Explain error handling if any invalid token appears

62. **Design a complete lexical analyzer for a subset of Java including:**
    - All required data structures
    - Token types
    - Pattern recognition strategy
    - Symbol table management
    - Error handling mechanism

63. **Discuss the lexical analysis challenges in:**
    - PL/I (where keywords are not reserved)
    - FORTRAN (space significance)
    - Languages with significant indentation (Python)
    - Languages with template syntax (C++)

---

## COMPARISON AND ANALYSIS QUESTIONS (4-6 Marks)

64. **Compare DFA and NFA in terms of:**
    - States required
    - Transitions
    - Execution speed
    - Ease of construction
    - Space complexity

65. **Compare Thompson's construction vs. direct DFA construction from regex.**

66. **Analyze the trade-offs between:**
    - Using NFA directly vs. converting to DFA
    - Single buffer vs. dual buffer schemes
    - Table-driven vs. code-driven lexical analyzers

67. **Compare different error recovery strategies and their suitability for different scenarios.**

68. **Analyze the performance impact of lookahead in lexical analysis.**

---

## DEFINITION AND EXPLANATION QUESTIONS (1-2 Marks)

69. **Define:** Token, Lexeme, Pattern, Attribute Value, Token Name

70. **Define:** DFA, NFA, Regular Expression, ε-transition, ε-closure

71. **Define:** Input Buffer, Sentinel, Lookahead, Lexeme-begin Pointer, Forward Pointer

72. **Define:** Thompson's Construction, Subset Construction, Lex Tool

73. **Define:** Panic Mode Recovery, Maximal Munch, Longest Match Rule

---

## MULTIPLE CHOICE AND FILL-IN-THE-BLANKS (1 Mark Each)

74. **The lexical analyzer is also known as:**
    - (A) Parser  (B) Scanner  (C) Compiler  (D) Interpreter

75. **Which phase of compilation immediately follows lexical analysis?**
    - (A) Semantic Analysis  (B) Syntax Analysis  (C) Code Generation  (D) Optimization

76. **The primary output of a lexical analyzer is:**
    - (A) Parse Tree  (B) AST  (C) Stream of Tokens  (D) Machine Code

77. **Regular expressions are primarily used in lexical analysis to:**
    - (A) Perform parsing  (B) Define token patterns  (C) Generate code  (D) Optimize code

78. **A DFA differs from an NFA primarily in:**
    - (A) Number of accepting states  (B) Presence of ε-transitions  (C) Deterministic transitions  (D) All of the above

79. **Thompson's construction is used to convert:**
    - (A) DFA to NFA  (B) Regex to NFA  (C) NFA to DFA  (D) Tokens to Lexemes

80. **The subset construction algorithm is used to:**
    - (A) Minimize DFA  (B) Convert NFA to DFA  (C) Construct regex  (D) Parse expressions

81. **In input buffering, a sentinel is used to:**
    - (A) Store tokens  (B) Detect buffer boundary  (C) Generate errors  (D) Manage symbols

82. **Lex tool generates lexical analyzer in which language?**
    - (A) Python  (B) Java  (C) C  (D) Assembly

83. **The ambiguity in lexical analysis is resolved using:**
    - (A) Longest match rule  (B) Priority order  (C) Backtracking  (D) Both A and B

84. **The symbol table is primarily maintained for:**
    - (A) Storing keywords  (B) Storing identifiers and their attributes  (C) Error reporting  (D) Token generation

---

## DIAGRAM AND ILLUSTRATION QUESTIONS (6-10 Marks)

85. **Draw and explain:**
    - DFA for accepting strings with "01" as substring
    - NFA for the same using Thompson's construction
    - Show ε-transitions and ε-closure

86. **Draw a state transition diagram for a DFA that accepts:**
    - All identifiers in C
    - All integers and floating-point numbers
    - All valid variable names in a language

87. **Illustrate the conversion process from NFA to DFA using subset construction.**
    - Provide a detailed example

88. **Draw the architecture of a lexical analyzer showing:**
    - Input buffer
    - Scanners
    - Token generation
    - Symbol table interaction

89. **Illustrate the working of two-buffer input buffering scheme with example.**

90. **Draw and explain the structure of a Lex specification file with a complete example.**

---

## PRACTICAL APPLICATION QUESTIONS (8-15 Marks)

91. **Given a simple programming language specification, design its complete lexical analyzer including:**
    - Regular expressions for all tokens
    - DFA/NFA for token recognition
    - Symbol table design
    - Error handling strategy

92. **Implement (or provide pseudocode) a lexical analyzer for:**
    - A simple expression evaluator
    - A calculator language
    - A simple markup language

93. **Analyze and fix the following Lex specification issues:**
    - Ambiguous patterns
    - Incorrect pattern precedence
    - Missing token definitions

94. **Discuss how to extend a lexical analyzer to support:**
    - User-defined tokens
    - Multiple character encodings
    - Different comment styles
    - Preprocessor directives

95. **Design a lexical analyzer for a language with:**
    - Context-sensitive keywords
    - Operator overloading
    - String interpolation
    - Complex escape sequences

---

## INTEGRATION AND CROSS-PHASE QUESTIONS (6-10 Marks)

96. **How does the output of lexical analysis affect:**
    - Syntax analysis
    - Semantic analysis
    - Code generation
    - Compilation efficiency

97. **Explain how information from the symbol table (created during lexical analysis) is used in:**
    - Type checking
    - Scope management
    - Semantic analysis

98. **Discuss how errors detected in lexical analysis phase affect:**
    - Subsequent compilation phases
    - Error recovery strategies in parser
    - Overall compilation process

99. **How does lexical analyzer design impact:**
    - Compiler performance
    - Memory usage
    - Compilation speed

100. **Explain the relationship between:**
     - Lexical analysis and language design
     - Token design and parser complexity
     - Pattern specification and automata complexity

---

## IMPORTANT FORMULAS AND CONCEPTS TO REMEMBER

### Key Formulas:
- **ε-closure:** Set of states reachable from a given state using only ε-transitions
- **Number of possible DFA states from NFA:** Maximum of 2^n (where n = number of NFA states)
- **Subset Construction:** Creates a new state for each subset of NFA states

### Key Concepts:
1. **Longest Match (Maximal Munch):** When multiple patterns match, choose the one that matches the longest string
2. **Rule Order Priority:** When patterns of same length match, use the rule that appears first
3. **Sentinel:** Special character (usually EOF) placed at buffer end to detect boundary without explicit check
4. **ε-transition:** Transition without consuming input character (only in NFA)
5. **Lookahead:** Scanning ahead to determine token boundaries

---

## ANSWERS AND SOLUTIONS GUIDANCE

### Tips for Answering:
1. Always provide clear definitions before explanations
2. Use concrete examples with real code
3. Draw diagrams where possible
4. Show step-by-step processes for construction algorithms
5. Relate concepts to practical compiler implementation
6. Discuss both theoretical concepts and practical implementation
7. Consider edge cases and special scenarios
8. Explain the "why" behind each design decision

---

## RECOMMENDED STUDY APPROACH

1. **Understand Fundamentals First:**
   - Tokens, lexemes, patterns
   - Regular expressions basics
   - Finite automata concepts

2. **Master Conversions:**
   - Regex → NFA (Thompson's)
   - NFA → DFA (Subset construction)
   - Practice multiple examples

3. **Learn Implementation:**
   - Input buffering techniques
   - Lex tool structure
   - Error handling strategies

4. **Integrate Knowledge:**
   - How lexical analysis fits in compilation
   - Symbol table management
   - Error recovery impact

5. **Practice Problems:**
   - Construct NFAs and DFAs regularly
   - Write regex patterns
   - Design complete analyzers
