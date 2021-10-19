Welcome to the hanspi42/sympy wiki!

# My SymPy projects

## Make the Laplace Transform rule based and treat `Function` objects

https://github.com/sympy/sympy/issues/7219

## Fixing DiracDelta

### collecting issues ...

* Problems connected to `deltaintegrate`
  * https://github.com/sympy/sympy/issues/21372 Laplace transform
  * https://github.com/sympy/sympy/issues/20872 stats module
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

## Done

### made Heaviside work with numpy
https://github.com/sympy/sympy/pull/21573

### inverse_laplace_transform can now transform a wider range of rational functions
https://github.com/sympy/sympy/pull/21566

### laplace_transform(DiracDelta(t),t,s) now gives 1 as expected.
https://github.com/sympy/sympy/pull/21469

### Heaviside(0) now returns 1/2 instead of being undefined.
https://github.com/sympy/sympy/pull/21452
