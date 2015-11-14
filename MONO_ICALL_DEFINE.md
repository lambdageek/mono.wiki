Summary
=======

This is documenting the work I'm doing on [my dev/local-handles branch](https://github.com/lambdageek/mono/tree/dev/local-handles)  | [Diff with master](https://github.com/mono/mono/compare/master...lambdageek:dev/local-handles)


The `MONO_ICALL_DEFINE` macro provides a simple way to define icalls that use handles instead of raw pointers to the managed heap.  This is useful in order to make the icalls work better with cooperative GC.

API
----

```
  MONO_ICALL_DEFINE(ReturnSpec, function_name, (ParameterSpecs...), Body)

  ReturnSpec ::= Spec
  ParameterSpecs ::= [ParameterSpec]*
  ParameterSpec ::= Spec

  Spec ::= REF(Type, name) | VAL(Type, name)

  Body ::= /* C block */
```

The `MONO_ICALL_DEFINE` defines a new function named `function_name` that has a return type specified by `ReturnSpec` and parameters specified by `ParameterSpecs...` with the given `Body`.

Each `Spec` is either a `VAL(Typ, Name)` or `REF(Typ, Name)`.  If it is `VAL`, the corresponding parameter or return value is some kind of non-pointer value (for example an `int` or `double` and so forth).  If it is a `REF` then the corresponding return value or parameter is a pointer into the managed heap.

In the `Body`, value parameters can be used with the specified `name` as usual for functions.   Reference parameters, on the other hand, do not have the type `Typ*` as expected, but are instead runtime handles.  They must be accessed using accessor macros `MONO_LH_XXX`.

The `Body` must be single-exit: using `return` is not allowed because the required cleanup will not be carried out.  Instead, the `Body` should assign to variable named by the `ReturnSpec` and control flow must proceed to the end of the body.

Example
------------

An example is given in `locales.c` in the [`ves_icall_System_Globalization_CultureInfo_construct_internal_locale_from_lcid` function](https://github.com/lambdageek/mono/blob/dev/local-handles/mono/metadata/locales.c#L495).


Implementation details
-------------------------------

The `MONO_ICALL_DEFINE` macro is implemented using C99 variadic macros in order to iterate over the parameters, and in order to perform different actions based on whether a `Spec` is `VAL(...)` or `REF(...)`.  The implementation uses techniques found online [1](http://efesx.com/2010/07/17/variadic-macro-to-count-number-of-arguments/) [2](https://gustedt.wordpress.com/2010/06/08/detect-empty-macro-arguments/) [3](https://github.com/pfultz2/Cloak/wiki/C-Preprocessor-tricks,-tips,-and-idioms) and most widely adopted by the `Boost.Preprocessor` library.

The core macro manipulation routines are in [`mono/utils/mono-pp-core.h`](https://github.com/lambdageek/mono/blob/dev/local-handles/mono/utils/mono-pp-core.h) and [`mono/utils/mono-pp-foreach.h`](https://github.com/lambdageek/mono/blob/dev/local-handles/mono/utils/mono-pp-foreach.h) and [`mono/utils/mono-pp-bool.h`](https://github.com/lambdageek/mono/blob/dev/local-handles/mono/utils/mono-pp-bool.h).  To the best of my ability I have tried to make everything work on clang, gcc and Visual C.

For the the expansion of `MONO_ICALL_DEFINE`, the goals are just to mangle the names of all the `REF` parameters, to declare a return value local variable, to initialize a local handle for each `REF` variable that is initialized from the raw pointer (which is simultaneously zeroed out).  Then we include the `Body`, and then clean up the handles and release the return value (if it's a reference) from a handle to a raw pointer and return.

Things that are work-in-progress
--------------------------------------------

1. `REF` return values aren't implemented yet.

2. I also had the idea of `OUTREF` parameters if we need to distinguish parameters that will be assigned from read-only ones.  Not sure.

3. Right now I'm using a dumb home-spun local handles implementation.  Eventually that will have to get switched out for the better one that @ludovic-henry is working on.
