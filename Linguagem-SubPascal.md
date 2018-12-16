A linguagem do capítulo 1 de Samuel Kamin, _Programming Languages: an Interpreter Based Approach_ (PLIBA) é Turing-completa e inspirada em Pascal, mas implementa apenas uma pequena parte da funcionalidade de Pascal. O único tipo de dado suportado são números inteiros. Kamin denomina a linguagem "chapter 1 language". Aqui vamos chamá-la de **SubPascal**.

Como ocorre com todas as linguagens em PLIBA, a sintaxe de SubPascal construída com _s-expressions_. Eis um exemplo de programa que computa o Máximo Divisor Comum iterativamente:

```
(define <> (x y) (if (= x y) 0 1))
(define mod (m n) (- m (* n (/ m n))))
(define mdc (m n)
      (begin
          (set r (mod m n))
          (while (<> r 0)
               (begin
                    (set m n)
                    (set n r)
                    (set r (mod m n))))
          n))
(mdc 6 15)
3
```

SubPascal também suporta funções recursivas. Eis uma `mdc` recursiva, usando a função `mod` definida acima:

```
(define mdc (m n)
      (if (= n 0) m (mdc n (mod m n))))
(mdc 6 15)
```

## Sintaxe de SubPascal

### `(fn a b c …)`

Aplicação de função: os argumentos `a`, `b`, `c` etc. são avaliados, e a função `fn` é aplicada a eles. Note que os operadores aritméticos em SubPascal são apenas funções. Por exemplo, a expressão `(* 2 3)` tem valor `6`. 

