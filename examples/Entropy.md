## mathbook example
Runing

`jupyter mathbook Entropy.md` 

will create `Entropy.ipynb` and `Entropy/001_figure.png`
After changing either .`md` or `.ipynb` and running

`jupyter mathbook Entropy.md --force`

or the same command on`.ipynb`, will rebuild both. 

Note: the code fence first line `# figure:` will fold the drawing code. Changing the fence to `# figure: entropy` would save the plot as `001_entropy.png`


```python
import numpy as np
import matplotlib.pyplot as plt

def H(p_i, k=1/np.log(2), reduce='sum'):
    out = k*np.stack([p*slog(1/p) for p in p_i])
    if reduce =='sum':
        out = out.sum(axis=0)
    return out

def slog(x, base=np.e):
    return np.where(x>0, np.log(x)/np.log(base), 0)
```
# Entropy
### Information :: Thermodynamic
Entropy of 2 and 3 events, and entropy as compression.
$$H = -\sum p \log(p).$$



Information entropy $H$ is usually graphed using $\log_2$, in bits. 
Max entropy occurs when every state has equal probablity, $1/2$ for a system of two elements, $1/3$ on a system of three and so on.

In the figures **a.** and **b**. I chose instead the natural base and a scale $k$ which by default i set to $k = \frac{1}{\ln e} = 1$. The shared axis verifies that if $k=\frac{1}{\ln(2)}$ and $k=\frac{1}{\ln(3)}$, in bits and trits respectively, max information entropy on either system is $1$. 

Information entropy $H$ is expressed for individual $p$ probabilities summing to $1$, each in the range $(0,1)$ where the regime of the log is negative, hence $-\log(p) > 0$. Boltzmann thermodynamic entropy $S$ is expressed with a positive, $\log W$.

$$S=k_B \log W.$$

There is no discrepancy, only a difference of what is meant by degree of choice reflected in the definition of probability. $W$, Warscheinlichkeit, is used to mean the probability of a macrostate defined by the number of possible microstates in a system, $W \geq 1$ where the regime of the log is positive. The total entropy of a system increases with the number of microstates. The paired graphs with 2 and 3 events reflect both interpretations.

### Entropy as compression
The third graph **c.** , shows the interpretation of $H$ as the limit of information compression in bits. A system with 2 possible events can be compressed using one bit of information, `0` or `1`. As the number of events increases, to compress efficiently the most probable events are represented with the lowest number of bits. The most efficient compression requires that the probabilities follow the $-\log_2$ curve. 

<details class="mathbook-drawing">
<summary>drawing code, 203 lines</summary>

```python
# figure: 

# the graphs are pretty, but the code to make them isn't. I drew this to understand the relationships described above.
x = np.linspace(0.0001,0.9999,1000)
y = 1-x
h = - (x*slog(x,2) + y*slog(y,2))
xy = x*y

_base = {'e':('log', 1, np.log),  2:('log_2', 1/np.log(2), np.log2)}
_b = 'e'
# _b = 2
# Base 2 needs some fixing in the ticks

_l = _base[_b][0]
_k = _base[_b][1]
_f = _base[_b][2]
_xmargin = 0.05
_ymargin = 0.05
_c = 1/2#_f(3)/2
_lims = {'xlim':(0.5 -_c-_xmargin, 0.5+_c+_xmargin),
         'ylim':(-_ymargin,_f(3)+_ymargin)}

_legend_fontsize=8

plt.figure(figsize=(11,4.8))
suptitle = 'Entropy, $H=-k\\sum_{i=1}^n p_i $'+_l+ '$p_i$;  $H =k$' +_l + \
    '$n$  @ $p_i = \\frac{1}{n}$;   $k=1/\log( {base})$'

plt.suptitle(suptitle)
plt.subplot(1,3,1)
plt.title('2 events, $(p_x, p_y)/p_x$')
py = 1-x
linestyles = ['--', ':']
linewidths = [1.5,2]
alphas = [0.85, 0.5]

h = H([x, 1-x], reduce = None, k=_k)
labels = [f'$H_x=-k p_x \{_l} p_x$', f'$H_y=-k p_y \{_l} p_y$']

# Probabilities
plt.plot(x, x, color='black', linestyle=linestyles[0], linewidth=1.5, markevery=[499], marker='o', markersize=5, label='$p_x$')
plt.plot(x,py, color='black', linestyle=linestyles[0], linewidth=1.5, alpha=0.4, label='$p_y =  1-p_x$')
plt.plot(x, x+py, color='gray', linewidth=4, alpha=0.6, linestyle='--', label='$p_x + p_y = 1$')


plt.grid()
plt.axis('equal')
plt.ylim(_lims['ylim'])
yticks = [[0, 1/2, 1], [0, '1/2', 1]]
plt.yticks(*yticks)

plt.legend(loc=2, title='probability', fontsize=_legend_fontsize)
plt.xlabel('$p_x$')

plt.text(-0.13, 0.62, 'probability', rotation=90)
plt.text(-.05, -.22, 'a.')


# Entropies
ax = plt.twinx()
ax.plot(x, -_f(x), color='black', linewidth=1, label=f'$L=-k\{_l} p_x$', markevery=[367], marker='o', markersize=3)
ax.plot(x, h[0], linestyle=linestyles[0] , linewidth=linewidths[0]+0.5, color='teal', alpha=alphas[0], 
         markevery=[367], marker='o', markersize=5, label=labels[0])

ax.plot(x, h[1], linestyle=linestyles[0] , linewidth=linewidths[0]+0.5, color='teal', alpha=alphas[1],
         label=labels[1])
ax.plot(x, h.sum(axis=0), color='orange', linewidth=4, label=f"$H=-k\\sum p_i \\{_l} p_i$", markevery=[500], marker='o', markersize=6)



plt.grid()
yticks = [[0, np.exp(-1), 1], ['   0','  $k/e$','   $k$']]
if _b == 'e':
    yticks[0].append(h.sum(axis=0).max())
    yticks[1].append(f"$k\{_l} 2$")
else:
    yticks[0]+= [h[0].max(), 1/np.log(2)]
    yticks[1] += ["", f'$/\{_l}$']

ax.set_yticks(*yticks)
ax.axis('equal')
ax.set(**_lims)

p = 0.567143
ax.set_xticks((0, np.exp(-1), 1/2, p, 1), (0,  '$1/e$', '1/2', '           $e^{-\mathbf{W}(1/k)}$', 1))

ax.set_ylabel('entropy')#, rotation = 45)
ax.yaxis.set_label_coords(1.08, 0.2)
ax.legend(loc=1, title='entropy, len', fontsize=_legend_fontsize)

## 3 events
plt.subplot(1,3,2)
plt.title('3 events  $(p_x, p_y, p_z)/p_x$')
plt.text(-0.05, -.22, 'b.')
a = x
b = (1-x)**(np.e)
c = 1 - (a+b)

# Entropies
_h =  H([a,b,c], reduce=None, k=_k)
_hsum = _h.sum(axis=0)
plt.plot(x, -_f(x), color='black', linewidth=1, label=f'$L=-k\{_l} p_x$', markevery=[367], marker='o', markersize=3)

plt.plot(x, _h[0], color='teal', linestyle='--', linewidth=2, markevery=[367], marker='o', markersize=5,label=f'$H_i = -k p_i \\{_l} p_i$')
plt.plot(x, _h[1], color='teal', linestyle='--', linewidth=2, alpha=0.3)
plt.plot(x, _h[2], color='teal', linestyle='--', linewidth=2, alpha=0.6)
plt.plot(x, _hsum, color='orange', linewidth=3, label=f"$H=-k\\sum p_i \\{_l} p_i$", markevery=[333], marker='o', markersize=6)

yticks = [[_hsum.max(), h[0].max()], [f'$k\{_l}3$', ""]]
if _b == 2:
    yticks[-1][-1] = f"$ 1/e_ {_l}$\n"
plt.yticks(*yticks)
plt.xticks((0,1/3, 1/np.e, p, 1), (0,'1/3   ', '     1/e', '           $e^{-\mathbf{W}(1/k)}$', 1))
plt.axis('equal')
plt.xlabel('$p_x$')

plt.grid()
plt.ylim(_lims['ylim'])
plt.legend(loc=6, title='entropy', fontsize=_legend_fontsize)

# Probabilties
ax = plt.twinx()
ax.plot(x, a, color='black', linestyle='--', alpha=0.7, linewidth=1.5, markevery=[333], marker='o', markersize=4)
ax.plot(x, b, color='black', linestyle='--', alpha=0.3, linewidth=1.5, markevery=[333], marker='o', markersize=4)
ax.plot(x, c, color='black', linestyle='--', alpha=0.5, linewidth=1.5, markevery=[333], marker='o', markersize=4,
        label='$p_i = \{p_x, p_y, p_z\}$')
ax.plot(x, a+b+c, color='gray', linewidth=4, alpha=0.6, linestyle='--', label='$p_x + p_y + p_z = 1$')


yticks = [[0, 1/3, 1], [0, '1/3', 1]]

ax.set_yticks(*yticks)
ax.axis('equal')
ax.set(**_lims)
ax.set_ylabel('probability')
ax.yaxis.set_label_coords(1.02, 0.66)
ax.legend(loc=1, title='probability', fontsize=_legend_fontsize)

plt.grid()

plt.subplot(1,3,3)
plt.text(-0.05, -1, 'c.')
plt.title('Message Length / probability')
L = np.array([0,1,2,3,4,5])

plt.step(1/2**L[::-1], L[::-1], label='$L$ in bits', color='black', linewidth=2)
plt.plot(x, -np.log2(x), label='$-\log_2 p$', linestyle='--', color='black', linewidth=1)
plt.xticks([0]+(1/2**L[::-1]).tolist(),
           ['', '...','','1/8', '1/4','1/2', 1])#, fontsize=7, rotation = 0)


xxx = np.linspace(0, 1, 100)
plt.fill_between(
        x= xxx,
        y1 = np.ones(len(xxx)),
        where= (0 <= xxx)&(xxx <= 0.5),
        color= "r",
        alpha= 0.2,
        label = 'cost=$p \\times L$')

plt.text(0.22, 0.4 , '0', rotation=90)
plt.text(0.35, 0.18 , '1/2 bits', rotation=90, fontsize=8)

plt.fill_between(
        x= xxx,
        y1 = 2*np.ones(len(xxx)),
        where= (1/2 <= xxx)&(xxx <= 3/4),
        color= "orange",
        alpha= 0.2)
plt.text(0.6, 0.4 , '10', rotation=90)
plt.text(0.615, 1.15 , '1/2 bits', rotation=90, fontsize=8)

plt.fill_between(
        x= xxx,
        y1 = 3*np.ones(len(xxx)),
        where= (3/4 <= xxx)&(xxx <= 7/8),
        color= "green",
        alpha= 0.2)

plt.text(0.8, 0.4 , '100', rotation=90)
plt.text(0.815, 1.15 , '3/8 bits', rotation=90, fontsize=8)
plt.fill_between(
        x= xxx,
        y1 = 3*np.ones(len(xxx)),
        where= (7/8 <= xxx)&(xxx <= 1),
        color= "purple",
        alpha= 0.2)
plt.text(0.92, 0.4 , '110', rotation=90)
plt.text(0.935, 1.15 , '3/8 bits', rotation=90, fontsize=8)

plt.text(-0.12, 0.35, 'bits', rotation=90)
plt.xlabel('$p = 1/2^L$')
plt.legend( fontsize=_legend_fontsize)
plt.grid()

# plt.axis('equal')
plt.ylim(-_ymargin*7,  5+_ymargin*7)

plt.tight_layout()
plt.subplots_adjust(top=0.83, wspace=0.19, right=.95, left=0.05)
# plt.savefig('entropy_3.pdf')
# plt.savefig('entropy_3.png')
plt.show()
```

</details>

<!-- outputs 1 -->
<details class="mathbook-output">
<summary>stderr: Ignoring fixed y limits to fulfill fixed data aspect with adjustable data limits.</summary>

```text
Ignoring fixed y limits to fulfill fixed data aspect with adjustable data limits.
Ignoring fixed y limits to fulfill fixed data aspect with adjustable data limits.
Ignoring fixed y limits to fulfill fixed data aspect with adjustable data limits.
Ignoring fixed y limits to fulfill fixed data aspect with adjustable data limits.
Ignoring fixed y limits to fulfill fixed data aspect with adjustable data limits.
Ignoring fixed y limits to fulfill fixed data aspect with adjustable data limits.
Ignoring fixed y limits to fulfill fixed data aspect with adjustable data limits.
Ignoring fixed y limits to fulfill fixed data aspect with adjustable data limits.
```

</details>

![001 figure](Entropy/001_figure.png)

<!-- /outputs -->
