<div align="center"><img src="http://www.emmettboudreau.com/gallery_gen/264eea1c311d372967c97298b03a367b_120x120.png" /></div>

Lathe is an inclusive predictive learning package for Julia. Lathe consists of 4 main parts with tools for Statistics, Data-Processing, and Machine-Learning.
### Installation
Before installing Lathe.jl, you need to choose between stable, and unstable. Unstable is updated more frequently, and usually includes more features, however, is subject to not work at any given moment in time. \
**Stable** \
To install the stable branch of Lathe.jl, you can either use Pkg inside of the Julia REPL, or install via the Pkg REPL. To install via the Julia REPL, you can use:\
using Pkg \
Pkg.add(url="https://github.com/emmettgb/Lathe.jl") \
You can also enter the Pkg REPL with ] from the Julia REPL, and use: \
] \
add https://github.com/emmettgb/Lathe.jl \
**Unstable** \
To install the unstable version of Lathe, it's as easy as doing above, but switching the branch. \
using Pkg \
Pkg.add(url="https://github.com/emmettgb/Lathe.jl/tree/Unstable") \
Likewise, you can do the same through the Pkg REPL \
] \
add https://github.com/emmettgb/Lathe.jl/tree/Unstable