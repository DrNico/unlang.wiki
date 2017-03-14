# Unit type

## Type Definition
```
Unit :: Type := forall a. a ;
unit :: Unit := \x. x ;
elimUnit :: forall r. r -> Unit -> r := \r u. u r ;
idUnit :: Unit -> Unit := elimUnit unit ;
```

## Properties
```
unitIsUnique :: u : Unit -> Eq unit u := refl ;
```
The type system recognizes singleton types!
