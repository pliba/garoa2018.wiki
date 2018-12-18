A linguagem do capítulo 1 de Samuel Kamin, _Programming Languages: an Interpreter Based Approach_ (PLIBA) é Turing-completa e inspirada em Pascal, mas implementa apenas uma pequena parte da funcionalidade de Pascal. O único tipo de dado suportado são números inteiros. Kamin denomina a linguagem "chapter 1 language". Aqui vamos chamá-la de **SubPascal**.

Como ocorre com todas as linguagens em PLIBA, a sintaxe de SubPascal é construída com _s-expressions_. Eis um exemplo de programa que computa o Máximo Divisor Comum iterativamente:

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
3
```

## Sintaxe de SubPascal

### `(f e₁ e₂ e₃ …)`

**Aplicação de função**: as expressões `e₁`, `e₂`, `e₃` etc. são avaliadas, e a função `f` é aplicada a elas. Note que os operadores aritméticos em SubPascal são funções com nomes como `+`, `/`, `=`, `>`.

Por exemplo, `(* 2 3)` devolve o valor 6, e o valor de `(> 3 5)` é 0 (falso), porque 3 não é maior que 5.

### `(if e₁ e₂ e₃)`

**Condicional**: a expressão `e₁` é avaliada, e será considerada "falsa" se for igual a 0, ou "verdadeira" em qualquer outro caso. Se `e₁` é verdadeira, `e₂` será avaliada; caso contrário, `e₃` será avaliada. Note que, diferente da *aplicação de funcão*, o comando `if` apenas avalia 2 de seus 3 argumentos. Em muitos casos de uso, as expressões `e₂` e `e₃` serão construídas com `begin` (ver abaixo).

O valor da expressão `if` completa é o valor da expressão foi avaliada após `e₁`: `e₂` ou `e₃`.

### `(set x e)`

**Atribuição a variável**: a expressão `e` é avaliada e seu valor é atribuido a variável `x`. Note que `x` não é uma expresão a ser avaliada — é apenas o símbolo que dará nome à variável.

O valor da expressão `set` completa é o valor atribuído a `x`.

### `(while e₁ e₂)`

**Laço**: a expressão `e₁` é avaliada. Se `e₁` for "verdadeira" (diferente de 0), `e₂` será avaliada. O processo se repete, avaliando `e₁` e `e₂` enquanto `e₁` for "verdadeira". Quando `e₁` resultar 0, o laço se encerra sem que `e₂` seja avaliada. Na maioria dos casos de uso, a expressão `e₂` será uma expressão `begin` (ver a seguir).

O valor da expressão `while` completa é sempre 0.

### `(begin e₁ e₂ e₃ …)`

**Sequência de expressões**: avaliar as expressões `e₁`, `e₂`, `e₃` etc. uma depois da outra.

O valor da expressão `begin` completa é o valor da última expressão avaliada. Por isso a última linha do comando `begin` no exemplo `mdc` iterativo acima é a expressão `n`.

### `(define f (a₁ a₂ …) e)`

**Definição de função**: definir uma função com nome `f` que aceitará os argumentos `a₁`, `a₂` etc. Os símbolos `f`, `a₁`, `a₂` etc. são apenas nomes, e não serão avaliados. A expressão `e` será avaliada somente quando `f` for invocada. Exemplo de uso, definindo uma função recursiva para computar fatoriais:

```lisp
> (define ! (n) (if (< n 1) 1 (* n (! (- n 1)))))
!
> (! 5)
120
> (! 42)
1405006117752879898543142606244511569936384000000000
```

O comando `define` devolve o nome da função definida — `!` no exemplo acima.

Em PLIBA, o comando `define` é tratado diretamente pelo REPL (o interpretador interativo), e não pela função `eval`. Isso significa que há uma separação entre `define` e os demais comandos, e um `define` não pode ocorrer dentro de outro comando. Até porque, `define` devolve uma string como resultado (o nome da função), e SubPascal não lida com esse tipo de dado, apenas inteiros.

Essa separação imita a estrutura de um programa em Pascal: dentro do bloco do programa principal não podem existir definições de funções.