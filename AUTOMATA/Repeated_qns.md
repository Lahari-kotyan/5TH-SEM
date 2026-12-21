# 📚 Automata Theory and Computability (ATC) – Previous Year Questions

**Subject Code:** 21CS53  
**Course:** Fifth Semester B.E.  
**College:** Sahyadri College of Engineering & Management, Mangaluru  
**Source:** Previous Year Question Papers (2024–2026)

---

## 📌 About This Repository

This repository contains a consolidated collection of Automata Theory and Computability (ATC) previous year examination questions.

The questions are organised module-wise to make exam preparation easier. Repeated questions and frequently tested concepts are highlighted separately to help students prioritise their preparation.

### What's included?

- Complete module-wise question bank.
- Frequently repeated questions.
- Important DFA, NFA and regular expression problems.
- CFG and PDA construction questions.
- CNF, GNF and Turing Machine questions.
- Computability and complexity theory questions.
- Exam preparation priorities.

---

## 📑 Table of Contents

1. [Frequently Repeated Questions](#-frequently-repeated-questions)
2. [Module 1 – Finite Automata](#-module-1--finite-automata)
3. [Module 2 – Regular Expressions](#-module-2--regular-expressions)
4. [Module 3 – Context-Free Grammar and PDA](#-module-3--context-free-grammar-and-pda)
5. [Module 4 – Normal Forms and Turing Machines](#-module-4--normal-forms-and-turing-machines)
6. [Module 5 – Computability Theory](#-module-5--computability-theory)
7. [Important Questions for Exam Preparation](#-important-questions-for-exam-preparation)

---

# 🔁 Frequently Repeated Questions

The following questions represent recurring question patterns identified across the available question papers. Similar questions with different input languages or examples are grouped together.

## Module 1 – Finite Automata

| No. | Question | Priority |
|---|---|---|
| 1 | Construct DFA for strings ending with `ab` or `ba`. | High |
| 2 | Convert NFA into equivalent DFA. | High |
| 3 | Compare DFA, NFA and ε-NFA. | High |
| 4 | Construct DFA for strings containing three consecutive zeros. | High |
| 5 | Construct DFA for binary strings divisible by 4. | Medium |
| 6 | Construct DFA for even number of a's and b's. | Medium |
| 7 | Construct DFA for strings starting with `ab`. | Medium |
| 8 | Construct DFA for strings not containing substring `aab`. | Medium |
| 9 | Explain alphabet, string, language and power of an alphabet. | High |
| 10 | Explain the language accepted by a DFA. | Medium |

## Module 2 – Regular Expressions

| No. | Question | Priority |
|---|---|---|
| 1 | Construct regular expressions for given languages over `{a,b}`. | High |
| 2 | Construct RE for strings ending with `b` and having no substring `aa`. | High |
| 3 | Construct RE for strings having no two consecutive zeros. | High |
| 4 | Construct RE for strings starting with `a` and ending with `b`. | High |
| 5 | Construct RE where the second symbol from the right is `a`. | High |
| 6 | Construct RE where the tenth symbol from the right is `a`. | Medium |
| 7 | Obtain regular expression from a given FSM. | High |
| 8 | Construct ε-NFA for a given regular expression. | Medium |
| 9 | State and prove the pumping lemma for regular languages. | High |
| 10 | Prove that a given language is not regular using pumping lemma. | High |
| 11 | Minimize DFA using the table-filling method. | High |
| 12 | Construct RE for even-length and odd-length strings. | Medium |

## Module 3 – Context-Free Grammar and PDA

| No. | Question | Priority |
|---|---|---|
| 1 | Define CFG and construct CFG for given languages. | High |
| 2 | Construct PDA for L = {aⁿbⁿ \| n ≥ 1}. | High |
| 3 | Convert a given CFG into equivalent PDA. | High |
| 4 | Find leftmost derivation, rightmost derivation and parse tree. | High |
| 5 | Define ambiguous grammar and prove a given grammar is ambiguous. | High |
| 6 | Construct PDA for L = {wcwᴿ}. | High |
| 7 | Construct CFG for palindrome languages. | Medium |
| 8 | Construct CFG for equal number of a's and b's. | Medium |
| 9 | Explain PDA and languages accepted by PDA. | Medium |
| 10 | Construct PDA for balanced parentheses. | Medium |

## Module 4 – Normal Forms and Turing Machines

| No. | Question | Priority |
|---|---|---|
| 1 | Define CNF and convert a given CFG into CNF. | High |
| 2 | Design TM for L = {aⁿbⁿcⁿ \| n ≥ 1}. | High |
| 3 | Design TM for L = {0ⁿ1ⁿ \| n ≥ 1}. | High |
| 4 | Design TM for palindrome language L = {wwᴿ}. | High |
| 5 | Explain construction and working of Turing Machine with diagram. | High |
| 6 | Write instantaneous descriptions for a given input string. | High |
| 7 | Simplify grammar by removing useless symbols. | Medium |
| 8 | Convert a given CFG into GNF. | Medium |
| 9 | Prove closure properties of CFL. | Medium |
| 10 | Explain multi-tape TM and its equivalence with single-tape TM. | Medium |

## Module 5 – Computability Theory

| No. | Question | Priority |
|---|---|---|
| 1 | Explain P and NP classes with examples. | High |
| 2 | Explain Linear Bounded Automata (LBA) with diagram. | High |
| 3 | Explain Post Correspondence Problem (PCP) with example. | High |
| 4 | Explain the Halting Problem of Turing Machine. | High |
| 5 | Explain recursively enumerable languages. | High |
| 6 | Explain decidable and undecidable languages. | High |
| 7 | Explain Church-Turing Thesis. | High |
| 8 | Explain quantum computation and quantum computers. | Medium |
| 9 | Explain nondeterministic Turing Machine. | Medium |
| 10 | Explain multi-tape Turing Machine. | Medium |
| 11 | Explain growth rate of functions. | Medium |

---

# 📘 Module 1 – Finite Automata

## A. Theory Questions

1. Define DFA with a suitable example.
2. Define NFA with a suitable example.
3. Define ε-NFA with a suitable example.
4. Compare DFA, NFA and ε-NFA with suitable examples.
5. Explain the steps involved in converting NFA into DFA.
6. Explain the hierarchy of language classes in Automata Theory.
7. Describe the applications of finite-state machines.
8. Define the following with examples:
   - Alphabet
   - String
   - Language
   - Power of an alphabet
   - Substring
9. Explain distinguishable and indistinguishable states.
10. Explain DFA minimization.

## B. DFA Construction Questions

1. Construct DFA for strings of 0's and 1's containing three consecutive zeros.
2. Construct DFA for binary strings divisible by 4.
3. Construct DFA for binary strings divisible by 5.
4. Construct DFA for strings ending with `ab` or `ba`.
5. Construct DFA for strings ending with `ab`.
6. Construct DFA for strings starting with `ab`.
7. Construct DFA for strings starting with `a` and ending with `b`.
8. Construct DFA for strings starting with `b` and ending with `a`.
9. Construct DFA for strings containing substring `ab`.
10. Construct DFA for strings not containing substring `aab`.
11. Construct DFA for strings having an even number of a's and an even number of b's.
12. Construct DFA for strings where the number of a's and b's has an odd product.
13. Construct DFA for strings having even length and beginning with `01`.
14. Construct DFA for strings ending with `01` or `10`.
15. Construct DFA for strings starting and ending with `0`.
16. Construct DFA for strings where the first and last symbols are equal.
17. Construct DFA for strings containing at least one `a` and exactly two `b`'s.
18. Construct DFA for strings having an optional `1` followed by `01`, followed by zero or more zeros.
19. Construct DFA for strings satisfying specified modulo conditions.
20. Construct DFA for strings whose length is divisible by 3.

## C. NFA Construction and Conversion

1. Construct NFA for strings ending with `ab`.
2. Construct NFA for strings ending with `ab` or `ba`.
3. Construct NFA for strings starting and ending with the same symbol.
4. Construct NFA for strings whose third symbol from the right is `a`.
5. Construct NFA for strings whose third symbol from the right is `0`.
6. Construct NFA for strings containing substring `abba`.
7. Construct NFA for strings starting with `0` and ending with `0`.
8. Convert a given NFA transition table into an equivalent DFA.
9. Find ε-closure of each state and convert ε-NFA into DFA.
10. Convert a given ε-NFA diagram into an equivalent DFA.

---

# 📗 Module 2 – Regular Expressions

## A. Regular Expression Construction

1. Construct RE for odd-length strings.
2. Construct RE for even-length strings.
3. Construct RE for strings ending with `b` and having no substring `aa`.
4. Construct RE for strings having no two consecutive zeros.
5. Construct RE for strings starting with `a` and ending with `b`.
6. Construct RE where the second symbol from the right is `a`.
7. Construct RE where the tenth symbol from the right is `a`.
8. Construct RE where the third symbol from the right is `a` and the fourth symbol from the right is `b`.
9. Construct RE where every `a` is immediately preceded and followed by `b`.
10. Construct RE for strings that do not end in `ba`.
11. Construct RE for strings containing `001` as a substring.
12. Construct RE for strings containing exactly two occurrences of substring `aa`.
13. Construct RE for strings with at most one pair of consecutive zeros and at most one pair of consecutive ones.
14. Construct RE for strings with two or more letters, beginning and ending with the same letter.
15. Construct RE for strings of a's and b's having no more than three a's.
16. Construct RE for strings where every block of four consecutive symbols contains at least two a's.
17. Construct RE for strings where the length is even or a multiple of 3 or both.
18. Construct RE for L = {aᵐbⁿ | m+n is even}.
19. Construct RE for L = {aⁿbᵐ | n ≥ 1, m ≥ 1, nm ≥ 3}.
20. Construct RE for L = {a²ⁿb²ᵐ | n,m ≥ 0}.
21. Construct RE for L = {aⁿbᵐ | n > 4, m ≥ 3}.
22. Construct RE for strings whose length is divisible by 3.
23. Construct RE for strings containing exactly one double letter.
24. Construct RE for a given finite-state machine.

## B. FSM and NFA

1. Obtain RE from a given FSM using state elimination.
2. Obtain RE from a given FSM using Kleene's method.
3. Construct NFA for a* + b* + c*.
4. Construct NFA for ab(a+b)*.
5. Construct ε-NFA for 0 + 01* + 1*2*3*.
6. Construct ε-NFA for 10 + (0+11)0*1.
7. Construct finite automata for a given regular expression.
8. Explain the applications of regular expressions.

## C. Pumping Lemma and DFA Minimization

1. State and prove pumping lemma for regular languages.
2. Prove that L = {aⁿbⁿ | n ≥ 0} is not regular.
3. Prove that L = {0ⁿ1²ⁿ | n ≥ 1} is not regular.
4. Prove that L = {aᵐbⁿ | m > n} is not regular.
5. Prove that a given language is not regular using pumping lemma.
6. Explain DFA minimization.
7. Minimize a given DFA using the table-filling method.
8. Find distinguishable and indistinguishable states.
9. Prove that regular languages are closed under intersection and difference.

---

# 📙 Module 3 – Context-Free Grammar and PDA

## A. CFG Construction

1. Define CFG with an example.
2. Construct CFG for palindrome strings over {a,b}.
3. Construct CFG for equal number of a's and b's.
4. Construct CFG for balanced parentheses.
5. Construct CFG for L = {0ᵐ1ᵐ2ⁿ | m ≥ 1, n ≥ 0}.
6. Construct CFG for L = {aⁿb²ⁿ | n ≥ 0}.
7. Construct CFG for L = {aⁿ⁺²bⁿ | n ≥ 0}.
8. Construct CFG for L = {aⁿbⁿ⁺³ | n ≥ 0}.
9. Construct CFG for L = {aᵐbⁿ | m > n}.
10. Construct CFG for strings whose number of a's is greater than the number of b's.
11. Construct CFG for strings whose number of a's is not equal to the number of b's.
12. Construct CFG for strings containing exactly one `0`.
13. Construct CFG for L = {w#wᴿ | w ∈ {a,b}*}.
14. Construct CFG for palindrome strings.
15. Construct CFG for L = {0ᵐ1ᵐ2ⁿ | m,n ≥ 1}.

## B. Derivation and Ambiguity

1. Define ambiguous grammar.
2. Prove that a given grammar is ambiguous.
3. Write an unambiguous grammar for a given ambiguous grammar.
4. Find leftmost derivation (LMD).
5. Find rightmost derivation (RMD).
6. Construct a parse tree for a given string.
7. Check whether a given grammar is ambiguous.
8. Find LMD, RMD and parse tree for arithmetic expressions.
9. Perform derivations using the following grammar:

```text
S → aB | bA
A → aS | bAA | a
B → bS | aBB | b
```

## C. PDA Construction

1. Define PDA and explain its components.
2. Explain languages accepted by PDA.
3. Design PDA for L = {aⁿbⁿ | n ≥ 1} by final state.
4. Design PDA for L = {wcwᴿ}.
5. Design PDA for L = {wwᴿ}.
6. Construct PDA for balanced parentheses.
7. Convert a given CFG into equivalent PDA.
8. Construct CFG for a given PDA.
9. Draw PDA transition diagram and show instantaneous descriptions.
10. Design PDA for strings having equal numbers of a's and b's.
11. Construct PDA for a language defined by nₐ(w) = nᵦ(w).

---

# 📕 Module 4 – Normal Forms and Turing Machines

## A. Grammar Simplification and Normal Forms

1. Define Chomsky Normal Form (CNF).
2. Define Greibach Normal Form (GNF).
3. Convert a given CFG into CNF.
4. Convert a given CFG into GNF.
5. Remove ε-productions from a given grammar.
6. Remove unit productions.
7. Remove useless productions.
8. Remove unproductive symbols.
9. Remove unreachable symbols.
10. Simplify grammar by removing useless and unreachable symbols.
11. Explain the steps involved in converting CFG into CNF.
12. Prove CFL closure under reversal and concatenation.
13. Prove closure properties of context-free languages.
14. Prove that CFLs are not closed under intersection and complement.
15. Prove that if L is CFL and R is regular, then L ∩ R is CFL.

## B. Pumping Lemma for CFL

1. State pumping lemma for context-free languages.
2. Prove that L = {aⁿbⁿcⁿ | n ≥ 1} is not context-free.
3. Prove that L = {aⁿbⁿcⁿ | n ≥ 0} is not context-free.
4. Prove that a given language is not context-free using pumping lemma.

## C. Turing Machine

1. Define Turing Machine with a neat diagram.
2. Explain the basic working of Turing Machine.
3. Explain the formal definition of TM.
4. Explain instantaneous description of TM.
5. Design TM for L = {aⁿbⁿcⁿ | n ≥ 1}.
6. Design TM for L = {0ⁿ1ⁿ | n ≥ 1}.
7. Design TM for L = {0ⁿ1ⁿ2ⁿ | n ≥ 0}.
8. Design TM for L = {1ⁿ2ⁿ3ⁿ | n ≥ 1}.
9. Design TM for L = {wwᴿ | w ∈ {a,b}*}.
10. Design TM for odd-length palindrome strings.
11. Design TM for strings of a's and b's ending with `ab` or `ba`.
12. Design TM for strings having equal numbers of a's and b's.
13. Design TM for strings of the form 0ⁿ1ⁿ.
14. Draw the transition diagram and transition table for a given TM.
15. Show the sequence of moves for a given input string using instantaneous descriptions.
16. Explain multi-tape TM and prove that it is equivalent to single-tape TM.

---

# 📒 Module 5 – Computability Theory

1. Explain nondeterministic Turing Machine.
2. Prove that for every nondeterministic TM, there exists an equivalent deterministic TM.
3. Explain recursively enumerable languages.
4. Explain decidable languages.
5. Explain undecidable languages.
6. Differentiate decidable and undecidable problems.
7. Explain the Halting Problem of TM.
8. Prove that the Halting Problem is undecidable.
9. Explain Post Correspondence Problem (PCP) with a suitable example.
10. Solve a given PCP instance and determine whether a solution exists.
11. Explain P and NP complexity classes.
12. Differentiate P and NP with suitable examples.
13. Explain Linear Bounded Automata (LBA) with a neat diagram.
14. Explain the model of LBA.
15. Explain Church-Turing Thesis.
16. Explain quantum computation.
17. Explain quantum computers.
18. Explain growth rate of functions.
19. Explain multi-tape Turing Machine with a diagram.
20. Prove that the language accepted by multi-tape TM is also accepted by single-tape TM.

---

# ⭐ Important Questions for Exam Preparation

The following checklist can be used to track preparation.

## Module 1

- [ ] DFA, NFA and ε-NFA comparison.
- [ ] NFA to DFA conversion.
- [ ] ε-closure and ε-NFA conversion.
- [ ] DFA ending with `ab` or `ba`.
- [ ] DFA for three consecutive zeros.
- [ ] DFA for binary strings divisible by 4.
- [ ] Alphabet, string, language and power of alphabet.

## Module 2

- [ ] Regular expression construction.
- [ ] RE for no consecutive zeros.
- [ ] RE for strings starting with `a` and ending with `b`.
- [ ] RE from FSM.
- [ ] ε-NFA construction.
- [ ] Pumping lemma for regular languages.
- [ ] Proving a language is not regular.
- [ ] DFA minimization.

## Module 3

- [ ] CFG construction.
- [ ] PDA for aⁿbⁿ.
- [ ] CFG to equivalent PDA.
- [ ] Leftmost and rightmost derivations.
- [ ] Parse tree construction.
- [ ] Ambiguous grammar.
- [ ] PDA for palindrome languages.

## Module 4

- [ ] CNF conversion.
- [ ] GNF conversion.
- [ ] Removal of useless symbols.
- [ ] Pumping lemma for CFL.
- [ ] TM for aⁿbⁿcⁿ.
- [ ] TM for palindrome.
- [ ] Instantaneous descriptions.
- [ ] Multi-tape Turing Machine.

## Module 5

- [ ] P and NP classes.
- [ ] Linear Bounded Automata.
- [ ] Post Correspondence Problem.
- [ ] Halting Problem.
- [ ] Decidable and undecidable languages.
- [ ] Recursively enumerable languages.
- [ ] Church-Turing Thesis.
- [ ] Quantum computation.
- [ ] Growth rate of functions.

---

## 📝 Notes

- Questions with similar concepts have been grouped together.
- Some questions may have different input strings, alphabets or grammar productions in different examinations.
- The repeated-question section represents recurring patterns, not verified exact sentence-by-sentence frequency counts.
- Refer to the original question papers for the exact diagrams, transition tables, input strings and mark distribution.
- This question bank is intended as a preparation resource and does not guarantee future examination questions.

---

## 🤝 Contributions

If you find any missing questions, corrections or additional previous year papers, feel free to contribute.

1. Fork this repository.
2. Add or correct the questions.
3. Submit a pull request.

**Happy Learning and All the Best for Your Examinations!** 🎓
