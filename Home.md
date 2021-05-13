Welcome to the hanspi42/sympy wiki!

# My projects

## Heaviside(0)=1/2

under review: https://github.com/sympy/sympy/pull/21452

## Fixing DiracDelta

### collecting issues ...

* Problems connected to `deltaintegrate`
  * https://github.com/sympy/sympy/issues/21372 Laplace transform
  * https://github.com/sympy/sympy/issues/20872 stats module
* Integrating with $0^{-}$; Laplace transform boundaries in the presence of delta
  * https://github.com/sympy/sympy/issues/10840
* Delta and Fourier transform
  * https://github.com/sympy/sympy/issues/2803
* Masking properties
  * https://github.com/sympy/sympy/issues/17383 in antiderivatives of f()*delta()
  * https://github.com/sympy/sympy/issues/13996 `x*DiracDelta(x)==0`
* Should delta(0) be oo or nan?
  * https://github.com/sympy/sympy/issues/19780 or even positive?
* `DiracDelta.evalf()`?
  * https://github.com/sympy/sympy/issues/17546 should raise an exception
* Delta as derivative of step, floor, Heaviside ...
  * https://github.com/sympy/sympy/issues/9230 floor
* Multidimensional integrals
  * https://github.com/sympy/sympy/issues/6427

### First attempt: limit with `dir='-'`

Now that Heaviside is fixed in https://github.com/sympy/sympy/pull/21452, I have checked how this behaves together with jksuom's `dir='-'` idea from https://github.com/sympy/sympy/issues/10840. It works.

```
from sympy import DiracDelta, symbols, integrate, oo, limit
t,tau = symbols('t,tau',real=True)
r = integrate(DiracDelta(t),(t,0,oo))
s = limit( integrate(DiracDelta(t),(t,tau,oo)), tau, 0, dir='-')
print(r)
print(s)
```
