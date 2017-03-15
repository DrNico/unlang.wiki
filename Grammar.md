# Formal Grammar

The code at HEAD currently parses the following grammar. Note that it does not yet parse dependent types.

    module       ::= '#module' ident decls '#end'

    decls        ::= ( decls decl )?
    decl         ::= ident '::' type ':=' type ';'

    type         ::= 'forall' var type4 | '\' var type4 | type2 '->' type | type2
    type2        ::= type2 type3 | type3
    type3        ::= 'Type' | var | '(' type ')'
    type4        ::= var type4 | '.' type

    var          ::= ident
    ident        ::= ALPHA (ALPHANUM | '_')*

***
Future versions shall converge towards the following grammar (with some fixes required!).


    module       ::= '#module' ident decls '#end'

    decls        ::= ( decls decl )?
    decl         ::= ident '::' type ':=' term ';'

    type         ::= 'forall' var type4 | type2 '->' type
                   | var ':' type2 '->' type | '(' var ':' type ')' '->' type
                   | type2
    type2        ::= type2 type3 | type3
    type3        ::= 'Type' | var | '(' type ')'
    type4        ::= var type4 | '.' type

    term         ::= '\' var term4 | term2
    term2        ::= term2 term3 | term3
    term3        ::= var | '(' term ')' | type
    term4        ::= var term4 | '.' term

    var          ::= ident
    ident        ::= ALPHA (ALPHANUM | '_')*