A grammar is needed as input to the tool. There's no proper specification for a unified grammar we use, we'd need something closer to an IR for that. Instead, we treat the grammar as a definition of the language with elements that can be shared across different languages. Such elements are usually the ones we need to control in specific ways. For instance, across languages, we want to control the number of gate applications that the circuit uses.

Therefore, all define a rule like below, where we create special nodes with specific constraints as explained [here](https://github.com/QuteFuzz/QuteFuzz2.0/wiki/Ast) to make that happen.

```
compound_stmts = (compound_stmt NEWLINE)*;

compound_stmt = qubit_op
                | if_stmt;
```

Otherwise, each front-end can define rules specific to that language without porting them to other front-ends if not needed. See [here](https://github.com/QuteFuzz/QuteFuzz2.0/tree/main/grammar_definitions) for grammar definitions.