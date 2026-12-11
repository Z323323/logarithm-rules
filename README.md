# Logarithm Rules

## Definition

For every $x > 0$, the natural logarithm $\log_{e}(x)$ is the exponent we must give to $e$ to obtain $x$:

```math
\log_{e}(x) = z \iff e^{z} = x
```

All the rules below follow from this definition and from three properties of powers, valid for any real exponents $m$ and $n$:

```math
(e^{m})^{n} = e^{m \cdot n}, \qquad e^{m} \cdot e^{n} = e^{m + n}, \qquad \frac{e^{m}}{e^{n}} = e^{m - n}
```

## Power Rule

For every $x > 0$ and every real $y$,

```math
\log_{e}(x^{y}) = y \cdot \log_{e}(x)
```

### Proof

Let $z = \log_{e}(x)$, so that $e^{z} = x$. Raising both sides to the power $y$ and using the first property of powers:

```math
x^{y} = (e^{z})^{y} = e^{z \cdot y}
```

So $z \cdot y$ is the exponent we must give to $e$ to obtain $x^{y}$, which by definition means

```math
\log_{e}(x^{y}) = z \cdot y = y \cdot \log_{e}(x)
```

<p align="right">□</p>

## Product Rule

For every $x > 0$ and $y > 0$,

```math
\log_{e}(x \cdot y) = \log_{e}(x) + \log_{e}(y)
```

### Proof

Let

```math
m = \log_{e}(x), \qquad n = \log_{e}(y)
```

so that, by definition,

```math
e^{m} = x, \qquad e^{n} = y
```

Then, by the second property of powers,

```math
x \cdot y = e^{m} \cdot e^{n} = e^{m + n}
```

So $m + n$ is the exponent we must give to $e$ to obtain $x \cdot y$:

```math
\log_{e}(x \cdot y) = m + n = \log_{e}(x) + \log_{e}(y)
```

<p align="right">□</p>

## Quotient Rule

For every $x > 0$ and $y > 0$,

```math
\log_{e}\left(\frac{x}{y}\right) = \log_{e}(x) - \log_{e}(y)
```

### Proof

As before, let $m = \log_{e}(x)$ and $n = \log_{e}(y)$, so that $e^{m} = x$ and $e^{n} = y$. By the third property of powers,

```math
\frac{x}{y} = \frac{e^{m}}{e^{n}} = e^{m - n}
```

So $m - n$ is the exponent we must give to $e$ to obtain $\frac{x}{y}$:

```math
\log_{e}\left(\frac{x}{y}\right) = m - n = \log_{e}(x) - \log_{e}(y)
```

<p align="right">□</p>

## Other Bases

Nothing in the proofs above depends on the number $e$: we only used the definition of logarithm and the properties of powers, which hold for any base. Therefore all three rules hold, with exactly the same proofs, for the logarithm $\log_{b}$ in any base $b > 0$ with $b \neq 1$.

> **Why $b > 0$ and $b \neq 1$?** With $b = 1$, every power $1^{z}$ equals $1$, so no exponent gives any $x \neq 1$, and for $x = 1$ every exponent works: the logarithm would not be defined. With $b \leq 0$, powers such as $(-2)^{1/2}$ or $0^{-1}$ are not real numbers, so $b^{z}$ would not be defined for every real $z$.
