### reinterpret
```julia
julia> reinterpret(Int, 3.5)
4615063718147915776

julia> reinterpret(Int, 3)
3
```

### convert
```julia
julia> convert(Int, 3.5)
ERROR: InexactError()
Stacktrace:
 [1] convert(::Type{Int64}, ::Float64) at ./float.jl:679

julia> convert(Int, 3)
3
```

```julia
help?> reinterpret
search: reinterpret

  reinterpret(type, A)

  Change the type-interpretation of a block of memory. For arrays, this constructs an array
  with the same binary data as the given array, but with the specified element type. For
  example, reinterpret(Float32, UInt32(7)) interprets the 4 bytes corresponding to UInt32(7)
  as a Float32.

  julia> reinterpret(Float32, UInt32(7))
  1.0f-44

  julia> reinterpret(Float32, UInt32[1 2 3 4 5])
  1×5 Array{Float32,2}:
   1.4013f-45  2.8026f-45  4.2039f-45  5.60519f-45  7.00649f-45
```

```julia
help?> convert

  convert(T, x)

  Convert x to a value of type T.

  If T is an Integer type, an InexactError will be raised if x is not representable by T, for
  example if x is not integer-valued, or is outside the range supported by T.

  julia> convert(Int, 3.0)
  3

  julia> convert(Int, 3.5)
  ERROR: InexactError()
  Stacktrace:
   [1] convert(::Type{Int64}, ::Float64) at ./float.jl:679

  If T is a AbstractFloat or Rational type, then it will return the closest value to x
  representable by T.

  julia> x = 1/3
  0.3333333333333333

  julia> convert(Float32, x)
  0.33333334f0

  julia> convert(Rational{Int32}, x)
  1//3

  julia> convert(Rational{Int64}, x)
  6004799503160661//18014398509481984

  If T is a collection type and x a collection, the result of convert(T, x) may alias x.

  julia> x = Int[1,2,3];

  julia> y = convert(Vector{Int}, x);

  julia> y === x
  true

  Similarly, if T is a composite type and x a related instance, the result of convert(T, x)
  may alias part or all of x.

  julia> x = speye(5);

  julia> typeof(x)
  SparseMatrixCSC{Float64,Int64}

  julia> y = convert(SparseMatrixCSC{Float64,Int64}, x);

  julia> z = convert(SparseMatrixCSC{Float32,Int64}, y);

  julia> y === x
  true

  julia> z === x
  false

  julia> z.colptr === x.colptr
  true
```