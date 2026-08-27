# Experiment 10 – Compiler Backend / 8086 Code Generation

## Aim

To write a program to generate 8086 assembly code from Three Address
Code (TAC) using FLEX and BISON.

## Files

- `backend.l` – FLEX lexical analyzer
- `backend.y` – BISON parser
- `output.txt` – Program execution output

## Compilation

```bash
flex backend.l
bison -d backend.y
gcc lex.yy.c backend.tab.c -o backend -lfl