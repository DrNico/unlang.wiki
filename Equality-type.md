# Equality type

## Type Definition
```
Eq   :: forall a. a -> a -> Type
     := \x y. forall a C. (z : a -> C z z) -> C x y ;
refl :: forall a. x : a -> Eq x x
     := \x. \diag. diag x x ;
J    :: forall a C. (z : a -> C z z) -> Eq x y -> C x y
     := \diag eq. eq diag ;
idEq :: forall x y. Eq x y -> Eq x y
     := J refl ;
```

