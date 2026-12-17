# mathbook .ipynb $\leftrightarrow$ .md

A very simple static jupyter notebook to .md and .md to jupyter notebook.

```bash
# clone then
pip install .
cd examples/
# then either of these examples creates an .ipynb
jupyter mathbook Gamma_.md 
jupyter mathbook Entropy.md
```
- [examples/Entropy.md](examples/Entropy.md) only `numpy` and `matplotlib`
- [examples/Gamma_.md](examples/Gamma_.md) # also uses `torch` and `sympy`

Adds 2 commands to bash
```python
jupyter mathbook <file.{md, ipynb}> # bidirectional conversion, .ipynb <-> .md static mirror
jupyter kernels [args] # list or stop hanging kernels (!= `jupyter kernel` which starts a new kernel).
```

### 1. `jupyter mathbook <file>.<md|ipynb>`

Built to prevent hanging kernels and avoid .ipynb execution state mess in git.

```bash
# freeze a .ipynb for distribution, see example
jupyter mathbook <file>.ipynb   # copies outputs to: <file>.md

# or write ```python``` fences and run
jupyter mathbook <file>.md      # creates and runs <file>.ipynb, and copies outputs to <file>.md

# On failure, `<file>_partial.ipynb` and `.md` up to failed cell are written.
# Subsequent successful rerun overwites `<file>.ipynb` and `<file>.md`, and removes partials

# If opposite md<->ipynb exists nothing is run unless:
jupyter mathbook <file>.{ipynb|md} --force  # Overwrites old
jupyter mathbook <file>.ipynb --force  --no-mirror # restores .md to unrun state
```
### Other optional args
```bash
--out <path>         # .ipynb dir, ["."] # `Path(<file>.md).parent/out` unless `out` is absolute
--images <path>      # images dir, ["."] # `<out>/images/<name>/` unless `images` is absolute
--compress-fmt <fmt> # compression format for high bpp (>.45) images  ["webp"] | "jpeg"
--quality <90>       # compression quality for webp and jpeg
--validate           # writes <file>.validate.ipynb & .validate.md # does not touch existing .md and .ipynb
                     # successful rerun w/o --validate to overwrite
# Only ,.md -> .ipynb
--no-run             # output .ipynb without running.
--reuse              # only runs changed code
```


### Ctrl-C
1. first Ctrl-C interrupts  kernel like jupyter's stop button. Cell keeps output + KeyboardInterrupt traceback.
2. second Ctrl-C, kills the kernel. The cell gets the error KeyboardInterrupt.
3. Ctrl-C during kernel startup	Kills the kernel straight away.

After any of these:
* `<file>_partial.` files are written and the failure banner prints.
* `<file>.ipynb`, `<file>.md` and the images stay unchanged.


### 2. `jupyter kernels`
Utility to inspect and/or shutdown jupyter kernels.
```bash
jupyter kernels                           # list jupyter kernels
jupyter kernels --stop                    # stop inactive kernels
jupyter kernels --stop --all               # stop all kernels
jupyter kernels --stop --older-than <int> # stop older than <int> minutes
jupyter kernels --stop --pid <int>        # stop by <int> pid
jupyter kernels --stop --parent <name>    # started by <name> parent process
```
