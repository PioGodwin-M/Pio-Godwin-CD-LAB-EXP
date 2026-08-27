# CS4501 – Compiler Design Lab

**Chennai Institute of Technology — Department of Computer Science & Engineering**
Course: CS4501 – Compiler Design | July–December 2026

This repository contains the LEX/YACC (FLEX/BISON) programs and outputs for all 10
experiments in the Compiler Design lab, organized into two top-level folders:

```
CS4501-Compiler-Design-Lab/
├── Program/     -> source code for each experiment (one subfolder per experiment)
├── Output/      -> terminal output / result for each experiment (one file per experiment)
├── README.md
└── .gitignore
```

## Program/ (source code)

| S.No | Experiment | Folder |
|------|------------|--------|
| 1 | Lexical analyzer recognizing identifiers, constants, comments, operators + symbol table | `Program/Exp1_Lexical_Analyzer_SymbolTable` |
| 2 | Lexical analyzer using LEX tool (keywords, identifiers, numbers, operators, delimiters) | `Program/Exp2_Lexical_Analyzer_LEX` |
| 3 | Recognize a valid arithmetic expression (+, -, *, /) | `Program/Exp3_Arithmetic_Expression` |
| 4 | Recognize a valid variable name | `Program/Exp4_Valid_Variable` |
| 5 | Recognize valid C control structures (for, while, if-else, switch-case) | `Program/Exp5_Control_Structures` |
| 6 | Calculator using LEX and YACC | `Program/Exp6_Calculator` |
| 7 | Generate three-address code (TAC) | `Program/Exp7_Three_Address_Code` |
| 8 | Type checking using symbol table | `Program/Exp8_Type_Checking` |
| 9 | Code optimization (constant folding, strength reduction, algebraic simplification) | `Program/Exp9_Code_Optimization` |
| 10 | Compiler back-end: TAC → 8086 assembly | `Program/Exp10_Backend_8086` |

Each experiment folder contains its `.l` (FLEX) file, `.y` (BISON) file where applicable,
and a sample input file where used.

## Output/ (results)

Each experiment's terminal output and result statement is in a matching file:

```
Output/Exp1_Lexical_Analyzer_SymbolTable_output.txt
Output/Exp2_Lexical_Analyzer_LEX_output.txt
Output/Exp3_Arithmetic_Expression_output.txt
Output/Exp4_Valid_Variable_output.txt
Output/Exp5_Control_Structures_output.txt
Output/Exp6_Calculator_output.txt
Output/Exp7_Three_Address_Code_output.txt
Output/Exp8_Type_Checking_output.txt
Output/Exp9_Code_Optimization_output.txt
Output/Exp10_Backend_8086_output.txt
```

## How to compile & run (example)

```bash
cd Program/Exp3_Arithmetic_Expression
flex art_expr.l
bison -d art_expr.y          # skip this line for experiments using only LEX (Exp1, Exp2)
gcc lex.yy.c art_expr.tab.c -o art_expr -lfl
./art_expr
```

For Exp1 and Exp2 (LEX only, no YACC):

```bash
cd Program/Exp1_Lexical_Analyzer_SymbolTable
flex symtab.l
gcc lex.yy.c -o symtab -lfl
./symtab input.c
```

## Requirements

- `flex`
- `bison`
- `gcc`

Install on Ubuntu/Debian:
```bash
sudo apt-get install flex bison gcc
```
