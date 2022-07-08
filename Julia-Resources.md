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
