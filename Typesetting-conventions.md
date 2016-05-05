### Math typesetting conventions

The following lists contains some conventions for math typesetting. The conventions are guided by how Stata Press books typically look like.

* omit punctuation in display-style equations
* use small caps using the `\stsc{}` command (provided by `author.sty`) for acronyms of estimators and other definitions, such as ARE, ASV, BIC, MM estimator, S estimator, etc.; e.g., type `\stsc{MM} estimator` or `$\stsc{ASV}(...)=...$`
* use boldface lowercase letters for vectors, e.g. type `\stvec{x}` for **x**
* use boldface uppercase letters for matrices, e.g. type `\stmat{X}` for **X**
* use `\boldsymbol` for greek letter vectors/matrices, e.g. type `\boldsymbol\theta`
* use italic _E_(...) for expectation, i.e. type `E(...)`
* use upright Var(...) and Cov(...) for variance and covariance, i.e. type `\mathrm{Var}(...)` and `\mathrm{Cov}(...)`
* use mathcal N for normal distribution, i.e. type `\mathcal{N}(...)`
* use upright Pr(...) for probability, i.e. type `\Pr(...)`
* use `^t` for transposition, as in `\stvec{x}^t`, and ' for first derivative, as in `F'(x)`
* use of parentheses 
  * parentheses ( ): grouping/order of operations, functions, open intervals
  * square brackets [ ]: matrices, closed intervals
  * nested [( )] for grouping/order of operations: may use square brackets as second set of parentheses for visual distinction
  * braces { }: sets

### Commands provided by author.sty and stata.sty

command    | description           | example
-----------|-----------------------|----------------------
`\stsc{}`  | small caps acronyms   | `\stsc{IQR}(X)`
`\sthat{}` | estimation hat        | `\sthat{\theta}`
`\stbar{}` | mean bar              | `\stbar{x}`
`\stvec{}` | vectors               | `\stvec{x}`
`\stmat{}` | matrices              | `\stmat{X}`
`\dif`     | integral dif operator | `int_a^b x \dif F(x)`
`\I`       | indicator function    | `\I(x<y)`
`\sign`    | sign operator         | `\sign(x)`
`\med`     | median operator       | `\med(X)`

### Comments

To leave comments, use the `todo{}` command. This prints a comment box in the margin of the page.

Furthermore, you can also use the `\alert{}` command to leave inline comments. Everything included in `\alert{}` will be printed in red.