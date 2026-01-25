---
notion-id: 2970c071-b6a1-81b2-990b-e58f1da3cd26
base: "[[Chapters.base]]"
cover: "[[1 Lex&Sy Analysis.jpeg]]"
Status: Not started
---
![[image 18.png]]

## LEXICAL ANALYSIS

**LEXEME: **Smallest unit of (logic) program.

**TOKENS: **It uniquely represents Lexeme

<!-- Column 1 -->
To design LA, regular expression/finite automata /regular grammar can be used

![[image 19.png]]

<u>**Types of Tokens:**</u>

**Symbol Table:** It is a data structure that stores attributes information of identifiers.→ Is accessible to all phases of compilers





<!-- Column 2 -->
![[image 20.png]]

![[image 21.png]]

![[image 22.png]]


## SYNTAX ANALYSIS

![[image 23.png]]

<!-- Column 1 -->
![[image 24.png]]


<!-- Column 2 -->
![[image 25.png]]




---

### CONTEXT FREE V/S CONTEXT SENSITIVE GRAMMAR?

<!-- Column 1 -->
![[image 26.png]]

<!-- Column 2 -->


<!-- Column 1 -->
## **CONTEXT FREE GRAMMAR:**

It can be used to represent syntax/grammar of a programming language.

CFG = (V,T,P,S)

V ⇒ Set of variables (non-terminals)

T ⇒ Set of Terminals

P ⇒ Set of Rules→(Productions/production rules)

S⇒ Start symbol

V → Any sequence

$V → (V U T)*$

> A→α  where  A∈V , α ∈ (V∪T)*

A: A single non-terminal from the set V

α: A string (sequence) formed from any combination of variables (from V) and/or terminals (from T)

(V∪T)∗: The Kleene star over the union of VV and TT, meaning any finite sequence (including empty string εε) of symbols from V or T.

Only one non-terminal on LHS.


<!-- Column 2 -->

![[image 27.png]]

![[image 28.png]]

![[image 29.png]]

<!-- Column 1 -->
### DERIVATION OF STRING:

LeftMost Derivation vs RightMost Derivation vs Parse Tree Derivation

![[image 30.png]]

<!-- Column 2 -->


DERIVATION LENGTH OF PR = no. of non-leaf nodes

> [!tip] 💡
> Use parse tree ⇒ no. of derivations = no. of PT = no. of LMDs = no. of RMDs 

## AMBIGUOUS V/S UNAMBIGUOUS CFG

<!-- Column 1 -->
Ambiguous grammar is easy

Unambiguous CFG is better

Ambiguous ⇒ more than one 1 PT possible for some string

Unambiguous ⇒ exactly 1

**As a strong heuristic:** When a production has **both left and right recursion with the same non-terminal** (called **symmetric recursion**), it is **almost always ambiguous**.

<!-- Column 2 -->
<!-- Column 1 -->
![[image 31.png]]

<!-- Column 2 -->
![[image 32.png]]




---

# Elimination of Left Recursion

### DIRECT LEFT-RECURSION

<!-- Column 1 -->
![[image 33.png]]

![[image 34.png]]

<!-- Column 2 -->
![[image 35.png]]

![[image 36.png]]

### IN-DIRECT LEFT-RECURSION



## FOLLOW() & FIRST()

First → will have epsilon

Follow →not epsilon. IMP: for Start (S) ⇒ we have ⇒ **Follow(S) = {$}**


## Writing & Finding Ambiguity


## LL(1)

![[image 37.png]]

![[image 38.png]]



## LL(1) Parsing Algorithm:

![[image 39.png]]






## BOTTOM-UP PARSER

<!-- Column 1 -->
![[image 40.png]]

![[image 41.png]]


### LR(0) DFA

![[image 42.png]]

<!-- Column 2 -->
![[image 43.png]]

![[image 44.png]]

![[image 45.png]]

NO LOOK AHEAD in LR(0)

<!-- Column 1 -->

![[image 46.png]]

![[image 47.png]]

LR(0) Item: ⇒ Production along with a dot

<!-- Column 2 -->
![[image 48.png]]

[]()

![[image 49.png]]

<!-- Column 1 -->
**NOTE:** We must focus on the dot and the next symbol after the dot. 

**NOTE: **If non-terminal present after dot then we must add all productions to the same state.


![[image 50.png]]

THESE ARE LR(0) DFA

We dont take 2 S below bcz its DFA

![[image 51.png]]

![[image 52.png]]

<!-- Column 2 -->
![[image 53.png]]

![[image 54.png]]

![[image 55.png]]


## SR vs RR Conflicts

<!-- Column 1 -->
**S’ → S does is acceptance item, (not involved in conflicts)**

State Items do not participate in conflicts.

![[image 56.png]]

![[image 57.png]]

<!-- Column 2 -->

![[image 58.png]]

![[image 59.png]]

![[image 60.png]]

![[image 61.png]]

![[image 62.png]]