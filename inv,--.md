```julia
julia> inv.([0 1 2])
1×3 Array{Float64,2}:
Inf  1.0  0.5

julia> 1./([0 1 2])
1×3 Array{Float64,2}:
Inf  1.0  0.5
```

```julia
help?> inv

  inv(M)

  Matrix inverse. Computes matrix N such that M * N = I, where I is the identity matrix.
  Computed by solving the left-division N = M \ I.

     Example
    ≡≡≡≡≡≡≡≡≡

  julia> M = [2 5; 1 3]
  2×2 Array{Int64,2}:
   2  5
   1  3

  julia> N = inv(M)
  2×2 Array{Float64,2}:
    3.0  -5.0
   -1.0   2.0

  julia> M*N == N*M == eye(2)
  true
```

```julia
help?> /

  /(x, y)

  Right division operator: multiplication of x by the inverse of y on the right. Gives
  floating-point results for integer arguments.
```