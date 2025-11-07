# Lexical Analysis - Unit 2: Quick Reference & Study Guide
## MAKAUT University - Compiler Design

---

## 1. CORE CONCEPTS AT A GLANCE

### Lexical Analysis Overview
```
Source Code → [Lexical Analyzer] → Tokens → Parser
                      ↓
               Symbol Table
```

**Purpose:** Convert stream of characters into stream of meaningful tokens

---

## 2. KEY DEFINITIONS

| Term | Definition | Example |
|------|-----------|---------|
| **Token** | A category/type of lexical unit | `ID`, `NUMBER`, `IF`, `PLUS` |
| **Lexeme** | Actual characters matching a pattern | `count`, `42`, `if`, `+` |
| **Pattern** | Rule describing valid lexemes for a token | `[a-zA-Z_][a-zA-Z0-9_]*`, `[0-9]+` |
| **Attribute** | Additional info associated with token | Symbol table pointer, line number |
| **Regular Expression** | Formal notation for specifying patterns | `(a\|b)*abb` |
| **DFA** | Deterministic Finite Automaton | One transition per state-symbol pair |
| **NFA** | Non-deterministic Finite Automaton | Multiple/zero transitions, ε-moves |
| **ε-transition** | Move without consuming input | Important for NFA, not in DFA |

---

## 3. COMMON REGULAR EXPRESSION PATTERNS

```
Identifiers:           [a-zA-Z_][a-zA-Z0-9_]*
Integer Constants:     [0-9]+
Float Constants:       [0-9]+\.[0-9]+([eE][+-]?[0-9]+)?
String Literals:       "([^"\\]|\\.)*"
Single-line Comment:   //.*
Multi-line Comment:    /\*([^*]|\*[^/])*\*/
Whitespace:            [ \t\n]+
Operators:             +|-|\*|/|=|==|<=|>=
Keywords:              if|else|while|for|int|float
```

---

## 4. THOMPSON'S CONSTRUCTION ALGORITHM

### Converting Regex → NFA

**Basic Building Blocks:**

1. **For ε (empty string):**
   ```
   q1 --ε--> q2
   ```

2. **For symbol 'a':**
   ```
   q1 --a--> q2
   ```

3. **For A|B (alternation):**
   ```
        --ε--> [NFA_A] --ε-->
   q1 |                      | q_f
        --ε--> [NFA_B] --ε-->
   ```

4. **For AB (concatenation):**
   ```
   [NFA_A] --ε--> [NFA_B]
   ```

5. **For A* (Kleene star):**
   ```
        --ε--> [NFA_A] --ε-->
   q1 |                      | q_f
        -----ε (back edge)----
   ```

### Example: Convert `(a|b)*abb` to NFA

1. Create NFAs for `a`, `b`, `a|b`
2. Apply Kleene star to get `(a|b)*`
3. Concatenate with `a`, then `b`, then `b`
4. Result: NFA with multiple ε-transitions

---

## 5. SUBSET CONSTRUCTION (NFA → DFA)

### Algorithm Steps:

1. **Compute ε-closure(initial state)** → Initial DFA state
2. **For each DFA state S and input symbol a:**
   - Find all NFA states reachable from S on 'a'
   - Compute ε-closure of resulting states
   - Create new DFA state representing this set
   - Add transition S --a--> S'
3. **Repeat until no new states generated**
4. **Accepting states:** Any DFA state containing an NFA accepting state

### Example Process:
```
NFA States: {q0, q1, q2, q3, q4}
Initial: ε-closure({q0}) = {q0, q1, q4} → DFA State A

From A on 'a':
  - q0 -a-> q1 (not directly)
  - q4 -a-> q5
  - ε-closure({q5}) = {q5, ...}
  → New DFA State B

(Continue for all states and symbols...)
```

### Key Points:
- Resulting DFA can have up to 2^n states (n = NFA states)
- Every NFA has equivalent DFA
- DFAs may be larger but are faster to execute
- Minimization can reduce DFA size after construction

---

## 6. FINITE AUTOMATA COMPARISON

| Aspect | DFA | NFA |
|--------|-----|-----|
| **Transitions** | Exactly one per symbol | Zero or multiple |
| **ε-transitions** | Not allowed | Allowed |
| **States needed** | More | Fewer (often) |
| **Execution** | Faster (deterministic) | Requires simulation |
| **Construction** | Harder to build directly | Easier to build |
| **In practice** | Used in lexical analyzers | Intermediate step |

---

## 7. INPUT BUFFERING TECHNIQUES

### One-Buffer Scheme:
```
┌─────────────────────────────────┐
│ a d = b + c                     │ EOF
└─────────────────────────────────┘
  ↑         ↑
 (bp)      (fp) forward pointer
```
**Problem:** If lexeme spans buffer, it gets overwritten on refill

### Two-Buffer (Paired Buffer) Scheme:
```
┌─────────────────┬─────────────────┐
│ Buffer 1: a=b   │ Buffer 2: +c    │
│ ad=b+c (part 1) │ +c (part 2)EOF  │
└─────────────────┴─────────────────┘
         ↑bp,fp move→    ↑fp moves→
```

**Advantages:**
- Lexeme won't be split across buffers if < buffer size
- Both pointers can advance without losing data
- Sentinel (EOF) at each buffer end for quick boundary detection

**Sentinel:**
- Special character (usually EOF marker)
- Placed at buffer end to signal boundary
- Eliminates need for explicit boundary check

---

## 8. LEX TOOL STRUCTURE

### Lex File Format:
```
{D}        [0-9]
{L}        [a-zA-Z_]
{ID}       {L}({L}|{D})*

%%

{ID}       { return(ID); }
{D}+       { return(NUMBER); }
"if"       { return(IF); }
"else"     { return(ELSE); }
[ \t\n]+   { /* skip whitespace */ }
.          { /* error */ }

%%

int main() {
    yylex();
}
```

### Three Sections:
1. **Declarations:** Variable declarations, regular definitions
2. **Rules (separated by %%):** Pattern-action pairs
   - Pattern: Regular expression
   - Action: C code to execute on match
3. **Auxiliary Functions:** Helper functions for actions

### Important Functions:
- `yylex()` - Main scanning function
- `yytext` - Matched lexeme text
- `yyleng` - Length of matched text
- `yylineno` - Current line number
- `yywrap()` - Called at EOF

---

## 9. AMBIGUITY RESOLUTION IN LEX

### Rule 1: Longest Match
```
Input: "abcabc"
Pattern 1: "ab"
Pattern 2: "abc"
Result: "abc" is chosen (longest match)
```

### Rule 2: Rule Order (Priority)
```
Patterns in order:
1. "if"        { return(IF); }
2. [a-zA-Z]+   { return(ID); }

Input: "if"
Result: Matches pattern 1 first (IF token, not ID)
```

### Common Ambiguities:
- `=` vs `==`
- `<` vs `<=`
- `i` vs `if` (keyword vs identifier)

---

## 10. ERROR HANDLING & RECOVERY STRATEGIES

### Error Types in Lexical Analysis:
1. Invalid characters (not matching any pattern)
2. Unterminated strings or comments
3. Invalid identifiers (starting with digit, etc.)
4. Incomplete tokens

### Recovery Strategies:

#### 1. Panic Mode Recovery
```
Approach: Skip characters until valid token found
Example: If '!' is invalid, skip it and continue

Source: x = !y + 3;
Skip '!': x = y + 3;
```

#### 2. Transposition
```
Approach: Swap two adjacent characters
Source: ie (intended: if)
Fix: fi → if
```

#### 3. Insertion
```
Approach: Insert missing character
Source: float x; (missing space before x in some contexts)
Fix: float x;
```

#### 4. Deletion
```
Approach: Remove extra/unknown character
Source: xxy = 5; (extra 'x')
Fix: xy = 5;
```

#### 5. Replacement
```
Approach: Replace wrong character with correct one
Source: ile (intended: if)
Fix: ife → if
```

---

## 11. SYMBOL TABLE MANAGEMENT

### When Created:
- **During:** Lexical Analysis (for identifiers)
- **Updated:** Throughout compilation phases

### Information Stored:
| Attribute | Purpose | Example |
|-----------|---------|---------|
| **Name** | Identifier name | `count`, `pi` |
| **Type** | Data type | `int`, `float`, `array` |
| **Scope** | Visibility range | `local`, `global` |
| **Value** | Runtime/compile-time value | `42`, `3.14` |
| **Address** | Memory/symbol location | `1024` (offset) |
| **Line Declared** | Where identifier first appears | `5` |
| **Line Used** | Where identifier is referenced | `7, 9, 12` |
| **Dimensions** | For arrays | `[10][20]` |

### Token-Symbol Table Interaction:
```
Lexeme: "count"
↓
Token: <ID, ptr1>  (ptr1 points to symbol table entry)
↓
Symbol Table Entry:
  Name: count
  Type: int
  Scope: local
  Address: 1024
```

---

## 12. IMPORTANT FORMULAS & CALCULATIONS

### NFA to DFA States:
- **Minimum DFA states:** Related to reachability
- **Maximum DFA states:** 2^(number of NFA states)
- **Practical:** Usually much fewer than theoretical maximum

### Regex Complexity:
- **Simple regex:** Small NFA (linear states)
- **Complex regex:** Exponential NFA states after conversion
- **Kleene star:** Adds ε-transitions (increases states)

### Buffer Size Considerations:
- **Too small:** Frequent refills, overhead
- **Too large:** Memory usage, reduced efficiency
- **Optimal:** Typically 1KB-8KB for modern systems

---

## 13. LOOKAHEAD CHALLENGES

### When Lookahead Needed:
1. **Distinguishing similar tokens:**
   ```
   Patterns: "=" (assign), "==" (equal)
   Input: "x = y"
   After reading '=', need lookahead to check next char
   If next is '=', token is EQ; else ASSIGN
   ```

2. **Identifier vs Keyword:**
   ```
   Pattern: Keywords are reserved, identifiers are general
   "if" → IF keyword
   "ifx" → ID identifier
   ```

3. **Floating point vs Integer:**
   ```
   "123" → NUMBER
   "123." → need lookahead to check for digits after '.'
   ```

### PL/I Case (Context Sensitivity):
```
DECLARE (ARG1, ARG2)
Cannot determine if DECLARE is keyword until after ')'
Requires arbitrary lookahead (not practical for lexical phase)
```

---

## 14. DFA CONSTRUCTION EXAMPLES

### Example 1: Accept strings ending with "01"

**States:**
- q0: Initial (no progress)
- q1: Seen prefix of "01" (seen "0")
- q2: Seen "01" (accepting)

**Transitions:**
```
q0 -0-> q1
q0 -1-> q0
q1 -0-> q1
q1 -1-> q2 (final)
q2 -0-> q1
q2 -1-> q0
```

### Example 2: Reject strings with "11"

**States:**
- q0: Initial
- q1: Seen one "1"
- q2: Seen "11" (rejecting, trap state)

**Transitions:**
```
q0 -0-> q0
q0 -1-> q1
q1 -0-> q0
q1 -1-> q2
q2 -0,1-> q2
```

---

## 15. QUICK DECISION TREE

### When should I use...?

```
NFA vs DFA for implementation?
├─ NFA: Easier to construct from regex
├─ DFA: Faster execution, lexical analysis standard
└─ Typical flow: Build NFA first, convert to DFA

One vs Two Buffer?
├─ One Buffer: Simple, limited lexeme size
├─ Two Buffer: Better performance, flexible
└─ Modern: Two-buffer with sentinel

Regular Expression vs State Diagram?
├─ Regex: Formal specification, tool input
├─ DFA: Implementation representation
└─ Both needed: Regex → NFA → DFA → Implementation

Error Recovery Strategy?
├─ Panic Mode: Simple, skip chars until valid token
├─ Transposition: Good for typos
├─ Insertion: Handles missing chars
├─ Deletion: Handles extra chars
└─ Choose: Based on common error patterns
```

---

## 16. COMMON MISTAKES TO AVOID

1. **Confusing Token and Lexeme:** Token is category; lexeme is actual text
2. **NFA vs DFA arrows:** NFAs have ε-transitions; DFAs don't
3. **Buffer refill:** Old data can be overwritten in one-buffer scheme
4. **Lookahead infinity:** Not practical; should be finite
5. **Greedy matching:** `.*` matches entire input, not minimal
6. **Pattern order in Lex:** Order matters for ambiguity resolution
7. **ε-closure:** Don't forget to compute recursively
8. **Subset states:** Each DFA state represents a SET of NFA states

---

## 17. PRACTICE CHECKLIST

### Before Exam, Ensure You Can:

- [ ] Convert simple regex to NFA (Thompson's construction)
- [ ] Convert NFA to DFA (subset construction)
- [ ] Draw state diagrams for DFAs
- [ ] Explain input buffering (both schemes)
- [ ] Write Lex specifications
- [ ] Identify tokens, lexemes, patterns in code
- [ ] Describe symbol table management
- [ ] Explain error recovery strategies
- [ ] Analyze ambiguities in patterns
- [ ] Compare DFA vs NFA
- [ ] Optimize/minimize DFAs
- [ ] Explain lookahead requirements
- [ ] Design complete lexical analyzers

---

## 18. IMPORTANT THEOREMS & FACTS

1. **Kleene's Theorem:** Every regular language can be recognized by a finite automaton
2. **Equivalence:** Every NFA has an equivalent DFA (subset construction proves this)
3. **State Count:** NFA with n states → DFA with at most 2^n states
4. **ε-closure:** Necessary for proper NFA to DFA conversion
5. **Longest Match Rule:** Resolves most lexical ambiguities in practice
6. **Determinism:** DFAs deterministic (always one transition); NFAs non-deterministic (multiple possible)

---

## 19. FORMULATION TEMPLATES FOR ANSWERS

### Token Question:
"Token is a **(category/type)** represented as **<token_name, attribute>** where token_name is **__(type/keyword)__** and attribute provides **(additional info like symbol table pointer/line number)**."

### Lexeme Question:
"Lexeme is the **actual sequence of characters** from source code that **matches a pattern** and is recognized as an instance of a particular **token type**."

### Pattern Question:
"Pattern is a **formal specification** (usually as regular expression) that **defines the set of strings** that can be recognized as **lexemes** of a particular **token type**."

### Algorithm Description:
"Thompson's Construction works by **recursively building NFAs** for atomic symbols, then **combining them using ε-transitions** for alternation, concatenation, and Kleene star operations."

---

## 20. RECOMMENDED PRACTICE PROBLEMS

### Easy Level:
- Write regex for common tokens (identifiers, numbers)
- Identify tokens in simple code snippets
- Draw simple DFAs

### Medium Level:
- Convert regex to NFA using Thompson's construction
- Convert NFA to DFA using subset construction
- Write small Lex programs

### Hard Level:
- Design complete lexical analyzer
- Optimize/minimize DFAs
- Handle complex error scenarios
- Design for context-sensitive languages

---

## FINAL TIPS FOR MAKAUT EXAM

1. **Time Management:** Short Q (5 min), Long Q (15-20 min), Problems (15-20 min)
2. **Show Work:** All conversions, state diagrams, tables must be shown
3. **Be Precise:** Use formal notation (Q, Σ, δ, q0, F for FAs)
4. **Explain:** Don't just draw; explain your reasoning
5. **Examples:** Use concrete examples to illustrate concepts
6. **Diagrams:** State transition diagrams score well
7. **Algorithms:** Know Thompson's and subset construction well
8. **Lex Syntax:** Practice actual Lex code
