![Julia logo](https://github.com/JuliaLang/julia-logo-graphics/blob/master/images/julia-logo-color.png)

* [Official website](https://www.julialang.org)
* [Official documentation](https://docs.julialang.org/en/v1)
* [JuliaAcademy online courses](https://juliaacademy.com)
* [A Concise Tutorial](https://syl1.gitbook.io/julia-language-a-concise-tutorial)
* [Think Julia: How to Think Like a Computer Scientist](https://benlauwens.github.io/ThinkJulia.jl/latest/book.html)
* [The Fast Track to Julia (cheat sheet)](https://juliadocs.github.io/Julia-Cheat-Sheet)
* [Learn X in Y minutes: Julia](https://learnxinyminutes.com/docs/julia)
* [Learn Julia the Hard Way](https://github.com/chrisvoncsefalvay/learn-julia-the-hard-way)
* [More resources and tutorials](https://julialang.org/learning)

# Julia environments

Julia environments are walled gardens in which you can install a set of packages to work on a specific project.

In order to avoid installing packages globally and running into version conflicts later, only install globally those packages that you will import while working on every project.
For example:

* [`Revise`](https://github.com/timholy/Revise.jl): a module to help reload the module you are currently developing without quitting/reloading Julia
* [`OhMyREPL`](https://github.com/KristofferC/OhMyREPL.jl): a module to add syntax highlighting and automatically close parentheses at the REPL
* [`IJulia`](https://github.com/JuliaLang/IJulia.jl): a module to work on Jupyter notebooks.

Use environments to work on projects and install dependencies:
```julia
pkg> activate my_environment
pkg> add NLPModels JSOSolvers
julia> using NLPModels JSOSolvers
```

See the [`Pkg.jl`](https://github.com/JuliaLang/Pkg.jl) documentation for more information on environments.

# Julia startup file

When started, Julia reads and executes the startup file `$HOME/.julia/config/startup.jl` (on Linux and macOS).
Here is an example of a startup file that always loads the [`Revise`](https://github.com/timholy/Revise.jl) and [`OhMyREPL`](https://github.com/KristofferC/OhMyREPL.jl) modules:

```julia
atreplinit() do repl
  try
    @info "importing Revise"
    @eval using Revise
    if VERSION < v"1.7"
      @async Revise.wait_steal_repl_backend()
    end
  catch e
    @error "error while importing Revise" e
  end

  try
    @info "importing OhMyREPL"
    @eval using OhMyREPL
    @async begin
      # reinstall keybindings to work around https://github.com/KristofferC/OhMyREPL.jl/issues/166
      sleep(1)
      OhMyREPL.Prompt.insert_keybindings()
      OhMyREPL.enable_autocomplete_brackets(false)
    end
  catch e
    @error "error while importing OhMyREPL" e
  end
end
```

If you want, say, `LinearAlgebra` and `SparseArrays` to be loaded automatically each time you start Julia, they could be added in the same way to `startup.jl`.

You can add to `startup.jl` functions that you expect to use often and that do not quite fit in a package.
For instance, here is a function that runs a shell command and returns the standard output, standard error, and return code:
```julia
function run_shell_cmd(cmd::Cmd)
  out = Pipe()
  err = Pipe()

  process = run(pipeline(cmd, stdout=out, stderr=err), wait=false)
  close(out.in)
  close(err.in)

  stdout = @async String(read(out))
  stderr = @async String(read(err))
  wait(process)
  return (
    stdout = fetch(stdout),
    stderr = fetch(stderr),
    code = process.exitcode
  )
end
```

# Performance, Profiling and Benchmarking

## Performance

The first document to read is https://docs.julialang.org/en/v1/manual/performance-tips

There is also a `performance-helpdesk` on the Julia Slack.

## Profiling

Profiling means gathering statistics on how much time each part of your code consumes.
Once the most time-consuming parts have been identified, we can try and improve them to make them faster.

* There is a [profiling](https://docs.julialang.org/en/v1/manual/profile) section in the Julia documentation;
* The [ProfileView.jl](https://github.com/timholy/ProfileView.jl) module produces a visualization of the profiling statistics&mdash;it is a good idea to familiarize yourself with it as it can point you quickly to the bottlenecks of your code;
* ProfileView.jl is [integrated with the Julia VSCode extension](https://www.julia-vscode.org/docs/stable/userguide/profiler).

## Benchmarking

Benchmarking your code helps you keep track of how fast your code is and how much memory it allocates.
Memory allocation is usually a rather slow operation and should be avoided if possible. 
In order to do so, code can be rearranged to preallocate vectors, matrices, etc., that we know in advance will be required and will be filled out by a solver or inside a model.
That includes temporary storage, but also final values such as the final solution, the final multiplier estimates, and so forth.

* Julia has a simple [`@time`](https://docs.julialang.org/en/v1/base/base/#Base.@time) macro that reports execution time&mdash;beware however that the first time you run a function, the timing will include the time taken by the compiler;
* Julia has a simple [`@allocated`](https://docs.julialang.org/en/v1/base/base/#Base.@allocated) macro that reports the total memory allocated by an instruction or a function call;
* while `@allocated` can be useful in unit tests, the [BenchmarkTools.jl](https://github.com/JuliaCI/BenchmarkTools.jl) package provides much more robust benchmark macros.

Please become familiar with ProfileView and BenchmarkTools, and make it a habit to profile and benchmark your functions.

# Style

Please read https://docs.julialang.org/en/v1/manual/style-guide

In addition, each JSO package tries to adhere to a certain style.
The style rules are enforced by the [JuliaFormatter.jl](https://github.com/domluna/JuliaFormatter.jl) package and are defined in the [`.JuliaFormatter.toml`](https://github.com/JuliaSmoothOptimizers/LinearOperators.jl/blob/main/.JuliaFormatter.toml) found in most repositories.

JuliaFormatter.jl integrates with various editors, including VSCode and Vim, so that you can format code locally before submitting a pull request.
Please see https://github.com/domluna/JuliaFormatter.jl#editor-plugins for more information.

# Logging

Logging is an instrument that any function can use to display information as it progresses.
It is extremely useful to display clean and clear information at each iteration of a solver to understand its behavior.
Properly used logging can also help diagnose issues and identify bugs and delay the use of the debugger.

* There is a [logging](https://docs.julialang.org/en/v1/stdlib/Logging) section in the Julia documentation;
* The [SolverCore.jl](https://github.com/JuliaSmoothOptimizers/SolverCore.jl) module provides facilities to instrument your solver with logging.

# Debugging

Debugging is often a last resort but an extremely powerful tool to track sneaky hard to find bugs.
There is a learning curve to learning how to properly use a debugger, but once understood, a few basic commands, discipline and some determination can help you find the toughest bugs.

* The main package is [Debugger.jl](https://github.com/JuliaDebug/Debugger.jl);
* The Julia debugger is [integrated with the Julia VSCode extension](https://www.julia-vscode.org/docs/stable/userguide/debugging).

Other debugging-related packages are
* [Traceur.jl](https://github.com/JunoLab/Traceur.jl);
* [Cthulhu.jl](https://github.com/JuliaDebug/Cthulhu.jl).
