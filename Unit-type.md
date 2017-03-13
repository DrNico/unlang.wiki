# Unit type

## Type Definition
```
Unit :: Type := forall a. a ;
unit :: Unit := \x. x ;
elimUnit :: forall r. r -> Unit -> r := \r u. r ;
idUnit :: Unit -> Unit := elimUnit unit ;
```

## Properties
```
unitIsUnique :: forall u. Eq unit (idUnit u) := refl ;
```
