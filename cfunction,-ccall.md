### cfunction

```julia
help?> cfunction

  cfunction(function::Function, ReturnType::Type, (ArgumentTypes...))

  Generate C-callable function pointer from Julia function. Type annotation of
  the return value in the callback function is a must for situations where
  Julia cannot infer the return type automatically.

  For example:

  function foo()
      # body

      retval::Float64
  end

  bar = cfunction(foo, Float64, ())
```

### ccall
```julia
help?> ccall

  ccall((symbol, library) or function_pointer, ReturnType, (ArgumentType1, ...), ArgumentValue1, ...)

  Call function in C-exported shared library, specified by (function name,
  library) tuple, where each component is a string or symbol.

  Note that the argument type tuple must be a literal tuple, and not a
  tuple-valued variable or expression. Alternatively, ccall may also be used
  to call a function pointer, such as one returned by dlsym.

  Each ArgumentValue to the ccall will be converted to the corresponding
  ArgumentType, by automatic insertion of calls to
  unsafe_convert(ArgumentType, cconvert(ArgumentType, ArgumentValue)). (See
  also the documentation for each of these functions for further details.) In
  most cases, this simply results in a call to convert(ArgumentType,
  ArgumentValue).
```