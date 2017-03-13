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
Variables `<var>` may not appear free in types and terms. They must either have been defined in a previous declaration or appear in the head of an enclosing forall or lambda expression. There are further restrictions on valid expressions that are a bit too involved for this short introduction.

### Examples: Void
```
Void :: Type := forall a. a ;
```
declares the type `Void`. Its definition is such that it is impossible to define a term of this type. You are welcome to try!
```
undefined :: Void := <nothing can fit here and typecheck> ;
```
The type `Void` represents a false-hood, a statement that cannot possibly have a proof. It is an essentially unique type. One may introduce another declaration
```
Null :: Type := forall b. b ;
```
and prove it an equal type to `Void`.
```
VoidEqualsNull :: Eq Void Null := refl ;
```
The mysterious `refl` term will be explained later, together with the equality type `Eq`. This type-checked declaration _proves_ that `Void` and `Null` are indeed equal types.

