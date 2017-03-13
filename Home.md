# Welcome to unlang

Unlang is a small formal computer language. Unlang declarations serve both as a proof of some theorem or as a program that can transform data.

### Declarations
All declarations in unlang follow the same simple pattern.
```
<decl>   ::= <var> '::' <type> ':=' <term> ';'
```

The syntax of types and terms is the following.
```
<type>   ::= 'forall' <var>+ '.' <type> | <var> | <type> '->' <type> | 'Type'
<term>   ::= '\' <var>+ '.' <term> | <var> | <term> <term> | <type>
```
Variables `<var>` may not appear free in types and terms. They must either have been defined in a previous declaration or appear in the head of an enclosing forall or lambda expression.