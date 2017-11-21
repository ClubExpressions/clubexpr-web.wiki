# Règles de calcul

Pour tout `a`, `b`, `c`…

* `(Somme a b)` =  `(Somme b a)`, généralisé à plusieurs termes
* `(Produit a b)` =  `(Produit b a)`, généralisé à plusieurs termes
* `(Diff b a)` -> `(Opposé (Diff a b))`
* `(Quotient b a)` -> `(Inverse (Quotient a b))`
* `(Diff a (Somme b c))` -> `(Diff (Diff a b) c)`
* `(Diff a (Diff b c))` -> `(Somme (Diff a b) c)`
* `(Quotient (Produit a b) (Produit a c))` -> `(Quotient b c)`