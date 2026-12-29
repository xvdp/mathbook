# Gamma function Γ
#### Informal intuitions and some graphs i jotted down when reading on the gamma function
Although containing some notation, this is far from a formal treatment. There is also mixing of notation and typos. But the point of this is to try to understand the intuitions.

```
requires numpy matplotlib scipy sympy torch
    sympy and torch could be removed but theres various versions of the gamma function here, some use torch some sympy.
```

A couple years ago I asked myself, could someone with only highschool maths understand Riemann's hypothesis?
After reading it i realized that the answer is both yes and no. No, someone formally trained would argue, because to understand Riemann's hypothesis one needs a formal understanding of complex analysis, as well as having understood the questions of number theory. Yes, I argue, as complex analysis can also be intutively grasped. The mathematician would counter that a vague understanding is insuficient to properly use it. On that I disagree, we live in a world so seeped in waves, from quantum description of the world to wireless communications that we already have some grasp. Without waves we are nothing and we deserve to understand those. But this is not a mathbook about $i$, the "imaginary" axis of the complex plane, which could be better termed the rotational numbers. They arise very simply from the laws of multiplying binomials learned in basic algbra and it is a disservice that they are never properly explained before university. An eminent explanation can be found in Feynmann's lecture on algebra 22 or 23 depending on where one takes the number from,
https://www.feynmanlectures.caltech.edu/I_22.html and  https://www.feynmanlectures.caltech.edu/flptapes.html Lecture 23, which starting from $a + 1$ he intuitively shows  $x + i y = re^{i\theta}$. Probably most would require a flashier youtube video, but the gist of that lecture suffices to grasp why Complex numbers ... slay. An expression which I take from Iggy Pop.


As I read Riemann, I had to look up a few things and I jotted them down informally. When one reads about it in the general literature, the crux is rarely discussed, instead it is mostly treated as a subject of reverence. While deeply understanding primes, series, analysis and complex fields does require formal teaching, most of the intuition is reachable without so much fuss. Here are some of the notes I took; this is not a formal description but helped me understand the trail of logic.


## $\pi(n)$, intuition on prime counting,  Gauss and Legendre

Before, a quick note on primes. 16 yr old Gauss came up with the intuition that primes were probabilistically distributed. Famously although not necessarily in this order, he extended the existing computation of primes to $n\leq3,000,000$, built a step function, then observed that the curve appeared to be $\frac{n}{\ln n}$.


<details class="mathbook-drawing">
<summary>drawing code, 141 lines</summary>

```python
# figure: Prime counting
import numpy as np
import matplotlib.pyplot as plt
from scipy.special import expi  # For accurate Li(x) computation
e = np.e

def primes(n):
    """ Input n>=6, Returns a array of primes, 1 <= p <= n
        a wheel sieve with sqrt(n)/3 iterations, from  prime gen algorithms in python compared
        https://stackoverflow.com/questions/2068372/fastest-way-to-list-all-primes-below-n/3035188#3035188
        modified: 1 is not a prime number, otherwise |p-^-s| < 1/p ≤ 1/2 does not hold
    """
    n += 1
    sieve = np.ones(n//3 + (n%6==2), dtype=bool)
    for i in range(1,int(n**0.5)//3+1):
        if sieve[i]:
            k=3*i+1|1
            sieve[       k*k//3     ::2*k] = False
            sieve[k*(k-2*(i&1)+4)//3::2*k] = False
    return np.r_[2,3,((3*np.nonzero(sieve)[0][1:]+1)|1)]


def prime_counting(high, pairs=False, max_ticks=31):
    out = primes(high)
    if pairs:
        out = get_pairs(out)
    steps, ticks = get_steps(out, max_ticks)
    return out, steps, ticks

def get_steps(vals, max_ticks=31, mul=1):
    """returns a step and labels
    if too many labels, makes them sparse
    """
    steps = np.arange(len(vals))*mul
    if len(steps) < max_ticks:
        ticks = [vals, vals]
    else:
        ticks = np.round(np.linspace(0, len(vals)-1, max_ticks).astype(np.int64))
        ticks = [vals[ticks], [f"{t:,}" for t in vals[ticks]]]
    return steps, ticks

def get_pairs(vals, sep=2):
    out = []
    for i, p in enumerate(vals[:-1]):
        if p+sep == vals[i+1]:
            out += [p, vals[i+1]]
    return np.array(out)

def logapprox(p):
    """Gauss 1772 proposal for π = n / ln n
    p : prime seq. shuld just pass max prime
    """
    x = np.arange(3,p+1)
    return x, x/np.log(x)

def periodic(n, series=True):
    """dumb periodical, dont use for nchoosek"""
    x = np.arange(n+1)
    x[0] = 1
    out = np.cumprod(x) if series else np.prod(x)
    return out

def logint(fro=5, to=100, k=2):
    """ k: approx terms of log integral k
    """
    start = 5
    x = np.arange(fro, to+1)
    lnx = np.log(x)[None]
    kp = periodic(k)[:, None]
    k = np.arange(k+1)[:, None]
    y = kp*x / lnx**(k+1)
    return x, y.sum(axis=0)

def fact(k): #naive factorial
    return np.prod(np.arange(1,k))

def li(n, k=3):
    out = n/np.log(n)
    for _k in range(1, k):
        out += fact(_k)*n/(np.log(n))**(_k+1)
    return out


def logarithmic_integral(x):
    return expi(np.log(x)) - expi(np.log(2))  # Li(x) = Ei(ln(x)) - Ei(ln(2))



plt.figure(figsize=(15,4))
maxval = 100
p, s, t = prime_counting(maxval, False)
plt.subplot(1,2,1)
plt.title(f'$\pi(n)$ {len(p):,} primes under {maxval}')
plt.step(p,s, label='primes', color='black')
plt.plot(*logapprox(p.max()), label='$\pi(n) = \\frac{n}{\ln n}$', linestyle=':', linewidth=3)
plt.plot(*logint(5, p.max(),2), label='$Li(n) approx. = \sum_{k=0}^2 \\frac{k!n}{(\ln n)^{k+1}} $', linestyle='--',  linewidth=2, alpha=0.5,color='red')

x = np.linspace(2, 97,50)
y = logarithmic_integral(x)
plt.plot(x, y, color='purple',  linewidth=1.5, alpha=1, linestyle="--", label="Li$(x) = \\text{li}(x) -\\text{li}(2) = \int_2^x \\frac{1}{\ln(x)} dx$")

plt.xticks(*t, rotation=80)
plt.legend()
plt.grid()

maxval = 3_000_000
p3, s3, t3 = prime_counting(maxval, False)

plt.subplot(1,2,2)
plt.title(f'$\pi(n)$ {len(p3):,} primes under {maxval:,}')
plt.step(p3,s3, label='primes', color='black')
plt.plot(*logapprox(p3.max()), label='$\pi(n) = \\frac{n}{\ln n}$', linestyle=':', linewidth=3)
plt.plot(*logint(5, p3.max(), 2), label='$Li(n) approx. = \sum_{k=0}^2 \\frac{k!n}{(\ln n)^{k+1}} $', linestyle='--', linewidth=2, alpha=0.5,color='red')
# plt.plot(*logint(p3.max(), 5))
x = np.linspace(2, maxval-1,100)
y = logarithmic_integral(x)
plt.plot(x, y, color='purple',  linewidth=1.5, alpha=1, linestyle="--", label="Li$(x) = \\text{li}(x) -\\text{li}(2) = \int_2^x \\frac{1}{\ln(x)} dx$")

plt.legend()
plt.xticks(*t3, rotation=80)
plt.grid()

plt.show()


def sieve(maxval=100, verbose=True):
    out = []
    ph = np.arange(2, maxval+1)
    out.append(ph[0])
    left = len(ph)
    if verbose:
        print(f"Sieving primes from 2 to {ph[-1]} by")
    while ph[0] <= math.sqrt(maxval):
        ph = ph[np.where(ph%ph[0])]
        if verbose:
            s = ", all of which are prime" if ph[0]**2 > maxval else " candidates"
            print(f" {out[-1]} leaves {len(ph)}{s},  int({left} * (1 - 1/{out[-1]})) = {int(left * (1-1/out[-1]))} ")
            left = len(ph)
        out.append(ph[0])
    return out + ph.tolist()

```

</details>

<!-- outputs 0 -->
![001 prime counting](Gamma_/001_prime_counting.png)

<!-- /outputs -->

First time I read that I wondered how does this leap arrive. It is a remarkable intuition for a teenager, why the logarithm? Manually computing them he would have Eratosthenes' sieve in mind, which removes the multiples of subsequent primes, $2,3,5,7,11,...$ up to $p\leq \sqrt{n}$. Noticing that sieving any prime leaves $(1 - \frac{1}{p})$ remaining numbers,

```python
print(sieve(100))
```

<!-- outputs 1 -->
<samp>
Sieving primes from 2 to 100 by<br>
 2 leaves 49 candidates,  int(99 * (1 - 1/2)) = 49 <br>
 3 leaves 32 candidates,  int(49 * (1 - 1/3)) = 32 <br>
 5 leaves 25 candidates,  int(32 * (1 - 1/5)) = 25 <br>
 7 leaves 21, all of which are prime,  int(25 * (1 - 1/7)) = 21 <br>
[2, 3, 5, 7, 11, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97]
</samp>

<!-- /outputs -->

so 

$$\pi(n) \approx n\cdot \prod_{p\leq\sqrt{n}} \left(1-\frac{1}{p}\right).$$

Would he have seen the similarity to Bernoulli's compound interest in the reverse sense, decaying, and from that reached for logarithms?

$$ e^x=\lim_{n\to\infty} \left(1-\frac{x}{n}\right)^n,$$

or simply computed mean prime gaps and seen that multiplying $n\cdot e$ linearly increased them concluding that the gap tends to to $\ln(n)$? It has to be noted that between when John Napier first described them and the invention of the mechanical calculator, doing arithmetic with logarithms was ubiquitous. 

Gauss would have also been aware of Euler's product mapping primes to natural numbers, which later Riemann used as first stepping stone in his eponymous hypothesis, 

$$\zeta(s)=\sum_{n=1}^\infty\frac{1}{n^s}= \prod_p \frac{1}{1-p^{-s}}.$$

After musing about intuition and Erathostenes sieve, one can see that the same sieve could also have played a role in Euler's mapping $\zeta$ from the sum of fractions of all natural numbers to the product of all of primes,  i.e. since 

$$\zeta(s)=\sum_{n=1}^\infty\frac{1}{n^s}= 1 + \frac{1}{2^s} + \frac{1}{3^s}+ \frac{1}{4^s}+...\qquad\text{ then }\qquad \frac{1}{2}\zeta(s)= \frac{1}{2^s} + \frac{1}{6^s}+ \frac{1}{8^s}+...$$

so 

$$\left(1-\frac{1}{2}\right)\left(1-\frac{1}{3}\right)\zeta(s)= 1+\frac{1}{5^s}+\frac{1}{7^s}+\frac{1}{11^s}+\frac{1}{13^s}+...$$

sieves the first couple of primes, and finally

$$\prod_{p=2}^\infty \left(1-\frac{1}{p}\right)\zeta(s)= 1.$$

The first time one reads this it can look like magic, then as soon as one visualizes it in the mind's eye it becomes evident and one wonders how one didn't see it before. The apparent initial difficulty followed by an apparent subsequent ease exists in every domain of knowledge, yet the flip is nowhere as fast as in maths, from magic to evident in a moment. What is that? 

Voltaire defined an idea as an image that is painted in one's mind. Mathematical logic is fundamental, but understanding involves allowing the concept to paint itself in the mind. Is it in that less defined field that intuitions come from?

Concurrently with Gauss, Legendre also proposed the logarithmic decay of primes, initally 

$$\pi(n) = \frac{n}{\ln \space n}.$$

then subsequently correcting it towards an estimate of and then then the logarithmic integral. Like many ideas before and since, it was *recalled* (using Plato's assertion that mathematics is not learned but recalled since once proved it is true until the end of the universe, and always was) by more than one mind at once.


## Back to $\Gamma$,  a function that doesnt cease to amaze me.

Euler starts by seeking to extend the factorial function $n!= n\cdot (n-1)\cdot(n-2)\cdot...\cdot 2\cdot 1$ to the real numbers. Later Riemann piggybacks Euler's product of gamma, allowing its continuation into the complex plane, gamma becomes the mother of all mermorophic functions. From Greek, partially forming, meromorphic functions are continuously differentiable in the complex space except for some specific points where they result in a division over zero. 

The contitinuous product was described by Euler in 1729 in
['On Transcendental Progressions That Is, Those Whose General Terms Cannot Be Given Algebraically'](http://eulerarchive.maa.org/docs/translations/E019en.pdf), a paper is worth looking at for its infectious enthusiasm, playfullness. Euler calls this function *transcendental* as he realizes that it cannot be described by exponenials alone but it requires integration. The more compact summation notation $\sum$ didn't yet exist, as I was reading his paper I wondered if the mental agility required for manual calculations combined with the expanded series notation could be the basis for intuitions.

Starting from
$$n! =n\cdot (n-1)\cdot(n-2)\cdot... \cdot2\cdot1,\qquad 1,2,6,24,120,...$$

Euler muses that $1+2+6+24+120+...$, would behave like a geometric progression, which leads him to

$$n! = \frac{1 \cdot 2^n}{1 + n}  \cdot  \frac{2^{1-n} \cdot 3^2}{2 + n}  \cdot  \frac{3^{1-n} \cdot 4^n}{3 + n}  \cdot  \frac{4^{1-n} \cdot 5^n}{4 + n} ...$$

Expanding the first terms which do converge but impractially slowly,


$$ 2! = \frac{2 \cdot 2}{1 \cdot 3}  \cdot\frac{3 \cdot 3}{2 \cdot 4}  \cdot\frac{4 \cdot 4}{3 \cdot 5}  \cdot\frac{5 \cdot 5}{4 \cdot 6}  \cdot\frac{6 \cdot 6}{5 \cdot 7}  \cdot\frac{7 \cdot 7}{6 \cdot 8} \cdot... \qquad\text{after 400 terms } 1.995 $$


$$3!=\frac{2 \cdot 2\cdot 2}{1 \cdot 1 \cdot 4}  \cdot\frac{3 \cdot 3\cdot 5}{2 \cdot 2 \cdot 5}  \cdot\frac{4 \cdot 4\cdot 4}{3 \cdot3 \cdot 6}  \cdot\frac{5 \cdot 5\cdot 5}{4 \cdot 4 \cdot 7}  \cdot\frac{6 \cdot6 \cdot 6}{5 \cdot5 \cdot 8}  \cdot...= \qquad \text{after 400 terms }  5.955$$

Setting the $n=\frac{1}{2}$

$$\Gamma(1/2) = \frac{1}{2}! =\sqrt{{\frac{2}{3} \cdot \frac{4}{3}\cdot\frac{4}{5}\cdot\frac{6}{5}\cdot\frac{6}{7}\cdot\frac{8}{7}\cdot\frac{8}{9}}\cdot...}$$

Euler realized the similarity with Wallis's result of the integration of the quarter circle

$$\frac{\pi}{4} =\frac{2}{3} \cdot \frac{4}{3}\cdot\frac{4}{5}\cdot\frac{6}{5}\cdot\frac{6}{7}\cdot\frac{8}{7}\cdot\frac{8}{9}\cdot...$$



### Wallis integration
An older conteporary of Newton, Wallis extended Cavelieri's integration methods in Arithmetica Infinitorum, 1656. https://mathworld.wolfram.com/WallisFormula.html, coined terms *interpolation* as well as the use of $\infty$. 


In studying cuves of form $y=( 1-x^2)^n, n \in \mathbb{Z}$ extending Cavalieri quadrature which had established that for whole number exponents

$$\int_0^1x^n dx = \frac{1}{1+n}$$

Wallis  derived a recurrent form of the integration,

$$I(0)=\int_0^1 (1-x^2)^0 dx = \int_0^1 1 dx = 1, \qquad
I(1)=\int_0^1 (1-x^2)^1 dx = 1 - \frac{1}{3} = \frac{2}{3}$$ 
$$I(2)=\int_0^1 (1-x^2)^2 dx = \int_0^1 1-2x^2+x^4 dx = 1 - \frac{2}{3} + \frac{1}{5} = \frac{8}{15}$$

for any integer $n>=1$,  

$$I(n) = \int_0^1 (1-x^2)^n dx  = \frac{2}{3} \cdot\frac{4}{5}\cdot\frac{6}{7}\cdot\frac{8}{9} \cdot\frac{10}{11}\cdot\cdot\cdot\frac{2n}{(2n+1)} =  \frac{(2n)!!}{(2n+1)!!}$$


The method only worked or whole powers, to solve half exponents it continues with

$$I(p,q) = \int_0^1 (1-x^{1/p})^q dx, \qquad\text{e.g. for } p = \frac{1}{2}, \space  q = n,\quad I(p,q) = \int_0^1 (1-x^2)^n dx$$

expanding the polylomials and leveraging Cavalieri's rule 

$$\int_0^1 x^{k/p} \, dx = \frac{1}{\frac{k}{p} + 1} = \frac{p}{p + k}$$

Wallis built a table of reciprocals to integrals $W(p,q) = \frac{1}{I(p,q)}$ conjecturing that the half powers could be *interpolated*
|q \ p | -1/2 | 0 | 1/2 | 1 | 3/2 | 2 |
|---|---|---|---|---|---|---|
|-1/2 | ∞ | 1 | 1/2 □ | 1/2 | 1/3 □ | 3/8|
|0 | 1 | 1 | 1 | 1 | 1 | 1|
|1/2 | 1/2 □ | 1 |  □ | 3/2 | 4/3 □ | 15/8|
|1 | 1/2 | 1 | 3/2 | 2 | 5/2 | 3|
|3/2 | 1/3 □ | 1 | 4/3 □ | 5/2 | 8/3 □ | 35/8|
| 2 | 3/8 | 1 | 15/8 | 3 | 35/8 | 6|

In this table  $W(\frac{1}{2},\frac{1}{2}) = □$. Glossing over the steps here (If one seeks to understand the intuitions that led to the value of ), the interpolation resulted in

$$I(\frac{1}{2},\frac{1}{2}) = \frac{1}{□}=\int_0^1(1-x^2)^{1/2}dx =\frac{2}{3} \cdot \frac{4}{3}\cdot\frac{4}{5}\cdot\frac{6}{5}\cdot\frac{6}{7}\cdot\frac{8}{7}\cdot\frac{8}{9}\cdot...= \frac{\pi}{4}$$


<details class="mathbook-drawing">
<summary>drawing code, 19 lines</summary>

```python
# figure: Wallis interpolation
def wallpi(n):
    x = np.linspace(0,1, 51)
    return x, (1-x**2)**n
lab = "$\int_0^1(1-x^2)^{%s} dx %s$"
w = 3
plt.plot(*wallpi(0), label=lab%(0, "=1"), linewidth=w*4/3,linestyle=":")
plt.plot(*wallpi(1/2), label=lab%("1/2","=\\frac{2\\cdot 4\\cdot 4 \\cdot 6}{3 \\cdot 3 \\cdot 5 \\cdot 5}...=\\frac{\pi}{4}"), linestyle="--", linewidth=w*np.pi/4, color = 'black')
plt.plot(*wallpi(1), label=lab%("1", "=\\frac{2}{3}"), linewidth=w*2/3)
plt.plot(*wallpi(3/2), label=lab%("3/2","=\\frac{3}{4}\\cdot\\frac{\pi}{4}"), linestyle="--", linewidth=w*3*np.pi/16, color="gray")
plt.plot(*wallpi(2), label=lab%(2, "=\\frac{2\\cdot 4}{3 \\cdot 5}"), linewidth=w*8/15)
plt.plot(*wallpi(3), label=lab%(3, "=\\frac{2\\cdot 4 \\cdot 6}{3 \\cdot 5 \\cdot 7}"), linewidth=w*48/105)
plt.plot(*wallpi(4), label=lab%(4,"=\\frac{2\\cdot 4 \\cdot 6 \\cdot 8}{3 \\cdot 5 \\cdot 7 \\cdot 9}"), linewidth=w*384/945)
# plt.plot(*wallpi(5), label=lab%(5,""), linewidth=2/2)
# plt.plot(*wallpi(3/2), label=lab%("3/2",""), linestyle="--", linewidth=4/2)
plt.legend()
plt.grid()
plt.axis('equal')
plt.show()
```

</details>

<!-- outputs 2 -->
![002 wallis interpolation](Gamma_/002_wallis_interpolation.png)

<!-- /outputs -->

## Back to Gamma function
Using Wallis as the clue, Euler looked at families of integrals that meet the required criteria. Following his reasoning is possible with basic understanding of integrals, algebraic manipulations and series. While worthwile and fun thats not what im doing here. This instead looks at some oddities of the function. First Real Gamma.


$$ \Gamma(s) = \int_0^\infty x^{s-1}e^{-x} dx,\quad \text{Converges in }s \in \mathbb{R} >0, \quad\text{is undefined for } s \in \mathbb{Z} \leq 0$$


```python
# requires sympy and torch only for verification, the
import math
import numpy as np
import matplotlib.pyplot as plt
from functools import partial
import torch
import sympy as sp

G = lambda x,s: x**(s-1)*np.e**(-x) # (t-1)!
Gn = lambda x,s,n: t**(s-1)*np.e**(-x*n)

def gamma_sym(s=2):
    t = sp.symbols('t')
    f = t**(s-1) * sp.exp(-t)
    return sp.integrate(f, (t, 0, sp.oo))
```

With some minor manipulation $\Gamma$ can be expressed as an integral of the logarithm.

let $x =- \ln t, \quad\text{ then } t=e^{-x},$ and $ dt = -e^{-x} dx$.
When $x=\infty,\space e^{-\infty} = 0, \quad x=0,\space e^{0} = 1$.


$$\Gamma(s) =  \int_0^\infty x^{s-1} e^{-x} dx =\int_\infty^0 x^{s-1} e^{-x} (-dx)=  \int_0^1(-\ln t)^{s-1} dt $$



<details class="mathbook-drawing">
<summary>drawing code, 83 lines</summary>

```python
#figure: Gamma Integrals
plt.figure(figsize=(11,4))
plt.subplot(122)

x = np.linspace(0,1,500)[1:]

plt.plot(x, (-np.log(x))**(-1/2), color="black", linewidth=0.7)

plt.fill_between(x, (-np.log(x))**(-1/2), color='gray', alpha=0.3, label="$\Gamma(1/2) = \int_0^1(-\ln t)^{-1/2} dt = \sqrt{\pi}$")
                  # \n          = "+f"{_int_g_1_2:.3f} ="+"$\sqrt{\pi}$" )


plt.plot(x, (-np.log(x))**0,  color="green") #label = "$(-\ln t)^0$",
plt.fill_between([0,1],[1,1], color='green', alpha=0.2, label='$\Gamma(1) = \int_0^1(-\ln t)^{0} dt = 1$')

plt.plot(x, (-np.log(x)), color="magenta", linestyle="--", linewidth=2) # label = "$(-\ln t)^1$",
plt.fill_between(x,(-np.log(x)), color='magenta', alpha=0.2, label='$\Gamma(2) = \int_0^1(-\ln t)^1 dt = 1$')

plt.plot(x, (-np.log(x))**2,  color='violet', linestyle="-.", linewidth=2) #label = "$(-\ln t)^2$",
plt.fill_between(x, (-np.log(x))**2, color='violet', alpha=0.2, label='$\Gamma(3) = \int_0^1(-\ln t)^2 dt = 2$', )

plt.plot(x, (-np.log(x))**3, color='teal', linestyle=":", linewidth=3) #label = "$(-\ln t)^3$"
plt.fill_between(x, (-np.log(x))**3, color='teal', alpha=0.15, label='$\Gamma(4) = \int_0^1(-\ln t)^3 dt = 6$', )

plt.plot(x, (-np.log(x))**4, color='blue', linestyle="-", linewidth=2, alpha=0.5)#, label="$x^{3}e^{-x}$"
plt.fill_between(x, (-np.log(x))**4, color='blue', alpha=0.1, label='$\Gamma(5) = \int_0^1(-\ln t)^4 dt = 24$', )


plt.text(1/3.7, 6.35, s="$\Gamma(s) = \int_0^1(-\ln t)^{s-1} dt$", fontsize=12)
plt.grid()
plt.legend(loc='upper right', framealpha=0.4, bbox_to_anchor=(.94, 0.88), labelspacing=0.2)
# plt.axis('equal')
plt.ylim(-0.25, 7.25)
plt.xticks([0, 1/np.e, 1], [0, "1/e", 1] )


plt.subplot(121)

t = np.linspace(0, 10,500)
plt.text(1, 6.35, "$ \Gamma(s) = \int_0^\infty x^{s-1}e^{-x} dx$", fontsize=12)
_g1_2 = G(t,1/2)
_int_g_1_2 = gamma_sym(1/2)
_g1 = G(t,1)
_g2 = G(t,2)
_g3 = G(t,3)
_g4 = G(t,4)

plt.plot(t,_g1_2,  color='black', linewidth=0.75,) #label="$x^{-1/2}e^{-x}$",
plt.fill_between(t,_g1_2, color='gray', alpha=0.3,
                 label="$\Gamma(1/2) = \int_0^\infty x^{-1/2} e^{-x} dx = \sqrt{\pi}$" )

plt.plot(t,_g1, color='green') #, label="$x^{0}e^{-x}$"
plt.fill_between(t,_g1, color='green', alpha=0.3, label='$\Gamma(1) = \int_0^\infty x^0 e^{-x} dx = 1$')

plt.plot(t,_g2, color='magenta', linestyle="--", linewidth=2)#, label="$x^{1}e^{-x}$"
plt.fill_between(t,_g2, color='magenta', alpha=0.3, label='$\Gamma(2) = \int_0^\infty x^1 e^{-x} dx = 1$', )

plt.plot(t,_g3, color='violet', linestyle="-.", linewidth=2) #, label="$x^{2}e^{-x}$"
plt.fill_between(t,_g3, color='violet', alpha=0.3, label='$\Gamma(3) = \int_0^\infty x^2 e^{-x} dx = 2$', )

plt.plot(t,_g4, color='teal', linestyle=":", linewidth=3)#, label="$x^{3}e^{-x}$"
plt.fill_between(t, _g4, color='teal', alpha=0.2, label='$\Gamma(4) = \int_0^\infty x^3 e^{-x} dx = 6$', )

_g5 = G(t,5)
plt.plot(t,_g5, color='blue', linestyle="-", linewidth=2, alpha=0.5)#, label="$x^{3}e^{-x}$"
plt.fill_between(t, _g5, color='blue', alpha=0.1, label='$\Gamma(5) = \int_0^\infty x^4 e^{-x} dx = 24$', )

plt.grid()
plt.legend(loc='upper right', framealpha=0.4, bbox_to_anchor=(1, 0.88))
plt.xticks(range(0,11))
plt.ylim(-0.1, 7.1)
plt.axis('equal')
plt.tight_layout()

# unnecessary saving pdf, when using mathbook, figures get saved automtically.
# plt.savefig( 
#     'gamma.pdf',
#     format='pdf',
#     dpi=300,
#     bbox_inches='tight',
#     transparent=True
# )
plt.show()
```

</details>

<!-- outputs 4 -->
<details class="mathbook-output">
<summary>stderr: RuntimeWarning: divide by zero encountered in power (+2)</summary>

```text
<cell>:7: RuntimeWarning: divide by zero encountered in power
  plt.plot(x, (-np.log(x))**(-1/2), color="black", linewidth=0.7)
<cell>:9: RuntimeWarning: divide by zero encountered in power
  plt.fill_between(x, (-np.log(x))**(-1/2), color='gray', alpha=0.3, label="$\Gamma(1/2) = \int_0^1(-\ln t)^{-1/2} dt = \sqrt{\pi}$")
<cell>:9: RuntimeWarning: divide by zero encountered in power
  G = lambda x,s: x**(s-1)*np.e**(-x) # (t-1)!
```

</details>

![003 gamma integrals](Gamma_/003_gamma_integrals.png)

<!-- /outputs -->

Integrating the function one sees easilty that the recursive property of the factorial holds: $n! = n \cdot(n-1)!$



Set $u = e^{-x}$ and $dv = x^{s-1}\,dx$ ($v = x^s/s$, $s \ne 0$), then

$$\Gamma(s) = \int_0^\infty x^{s-1}e^{-x}\,dx = \left[\frac{x^s}{s}e^{-x}\right]_0^\infty + \frac{1}{s}\int_0^\infty x^s e^{-x}\,dx = \frac{\Gamma(s+1)}{s}$$

$$\Gamma(s)= (s-1)\Gamma(s-1) =  \frac {\Gamma(s+1)} {s} .$$


$$\Gamma(1/2) = \int_0^{\infty} x^{-1/2} e^{-x} dx  = 2\int_0^{\infty} e^{-x^2} dx = \int_{-\infty}^\infty e^{-x^2} dx = \sqrt{\pi}
$$

$\Gamma$ mirror

$$\Gamma(s)\Gamma(1-s) = \pi/\sin(\pi s)$$

$$\Gamma(1/2)\Gamma(1-1/2) = \Gamma(1/2)^2 = \pi/\sin(\pi/2) = \pi$$

$$\Gamma(1/2)= \sqrt{\pi}$$

$$\Gamma(-1/2) = \Gamma(1/2) /(-1/2) = -2\sqrt{\pi}$$


Gamma function as it reads in Riemann's paper uses Gauss's notation $\prod$ instead of Legendre's $\Gamma$, see https://mathworld.wolfram.com/GammaFunction.html for the difference.

$$\int_0^\infty x^{s-1}e^{-nx} dx = \frac{\prod(s-1)}{n^s},$$

$$\text{let } u = nx, \text{ then } \frac{du}{dx} = n , \text{ and } dx = \frac{du}{n}$$

$$ \int_0^\infty x^{s-1}e^{-nx} dx = \int_0^\infty \left(\frac{u}{n}\right)^{s-1}e^{-u} \left(\frac{du}{n}\right) $$
$$= \frac{1}{n^s} \int_0^\infty u^{s-1}e^{-u} du,$$
$n$ has to be extracted $s$ times, hence:
$$  \frac{ \Gamma(s)}{n^s} = \frac{1}{n^s}\int_0^\infty u^{s-1}e^{-u} du,$$

### Analytic continuation of Gamma

$$\Gamma(s) = \frac {\Gamma(s+1)} {s}$$
$$\Gamma(s) = \frac {\frac{\Gamma(s+2)}{s+1}} {s} = \frac{\Gamma(s+2)} {s^2 + s}$$
$$\Gamma(s) = \frac {\frac{\frac{\Gamma(s+3)}{s+2}}{s+1}} {s} = \frac{\Gamma(s+3)} {s(s+1)(s+2)} = \frac{\Gamma(s+3)}{\prod_{n=0}^2(s + n)},\text{ if  3+s > 1}$$


$$\Gamma(s) = \frac{\Gamma(s+\lceil 1 - s \rceil)}{\prod_{n=0}^{\lceil 0 - s \rceil}(s + n)} $$




```python
# Gamma Continuation
def gamma_cont_to(s_12, G_12, s=-6):
    """\Gamma(s')}{\prod_{n=0}^{\lceil 0 - s \rceil}(s + n)}
    s_12
    G_12
    """
    gslice = slice(1 if s12[0] == 1 else 0,-1 if s12[-1] == 2 else None)

    s12_ = s12[gslice][None,:]
    g12_ = G_12[gslice][None,:]

    steps = math.ceil(1 -s)
    s_ = (s12_ - steps).flip(1,0)
    out_s = torch.arange(steps-1, -1, -1)[:, None] + s_
    _g_scale = torch.cumprod(out_s , dim=0)
    out_gamma = torch


# Gamma Continuation.cat((torch.flip((g12_/_g_scale).reshape(-1), [0]), G_12))
    out_s = torch.cat((torch.flip(out_s.reshape(-1), [0]), s12))
    return out_s, out_gamma

def make_range(start=1, exclude_start=0, end=2, exclude_end=0, steps=10):
    """ linspace [start, end], or (start, end)
    """
    _include = exclude_start + exclude_end
    lip = 0 if not _include else 1/(_include*steps)
    return torch.linspace(start+lip*exclude_start, end-lip*exclude_end, steps)
    
# gamma in torch
def Gamma1_2(gstart=1, gend=2, steps=100, lim=1000, slicemul=1000, exclude_start=1, exclude_end=1):
    """lim = torch.inf, -? 10_000
    Computes {steps} Gamma between 2 points{gstart}{gend}, by estimating integral with slicemul trapezoids
    Gamma1_2 contiains no singularities.
    """
    s_1 = make_range(start=gstart, end=gend, exclude_start=exclude_start, exclude_end=exclude_end, steps=steps) - 1
    x = torch.linspace(0, lim, lim*slicemul)[None]
    y = x**(s_1[:, None]) * torch.exp(-x)
    return s_1 + 1, torch.trapezoid(y, x, dim = -1)
```
## $\Gamma(s)$ in numerically in torch, thru continuation
Although unnecessary to do it in different ways, i was just looking at the function, some of these are straight up integration, others continuation, or mirroring.


<details class="mathbook-drawing">
<summary>drawing code, 147 lines</summary>

```python
# figure: gamma_closeup
from matplotlib import gridspec

s_max = 2
s_min = 1
# Create figure and define grid layout
fig = plt.figure(figsize=(10, 5))
gs = gridspec.GridSpec(2, 2, width_ratios=[6.5, 4.5], height_ratios=[1.2, 0.8])

# Main plot (left, spans all rows)
ax_main = fig.add_subplot(gs[:, 0])  # Takes entire left column
# ax_main.plot([1, 2, 3], label="Main Plot")
# ax_main.set_title("Main Plot")

s12, G_12 = Gamma1_2(gstart=s_min, gend=s_max, steps=101, lim=1000, slicemul=1000, exclude_start=0, exclude_end=0)
S,G = gamma_cont_to(s12, G_12, s=-6)
color = {'1_2': 'coral', 'gamma':'black', '0_1':'forestgreen'}

ax_main.plot(s12, G_12, color=color['1_2'], label="$ \Gamma(s) = \int_0^\infty t^{s-1}e^{-t} dt,$", linewidth=2.5) #, linestyle="--",
# plt.plot(S,G, label="$\Gamma(s) = \\frac{\Gamma(s+\\lceil 1 - s \\rceil)}{\prod_{n=0}^{\\lceil 0 - s \\rceil}(s + n)}$")



_st = s12.clone()
_gt = G_12.clone()
for i in range(1,5):
    _gt *=_st
    _st += 1
    _lab = {"label":"$\Gamma(s) = \\frac {\Gamma(s+1)} {s}$",
            "linewidth":1.5} if i==1 else{ "linewidth":1.5}
    ax_main.plot(_st, _gt, color=color['gamma'], **_lab)

_st = s12.clone()[1:-1]
_gt = G_12.clone()[1:-1]

for i in range(1,-6, -1):
    _st -= 1
    _gt /=_st
    _lab = {"color":color['0_1'], "linewidth":2} if i==1 else{"color":color['gamma'], "linewidth":1.5}
    ax_main.plot(_st, _gt, **_lab)
   
    _gtend = 125  if _gt[0] >0 else -25
    if abs(_gtend) > abs(_gt[0]):
        ax_main.plot([i-1,i-1],[_gt[0],_gtend], color='black', linewidth=1, alpha=0.8, zorder=2 , linestyle="--")
        if i < 1:
            ax_main.plot([i,i],[_gt[-1],_gtend], color='black', linewidth=1, alpha=0.8, zorder=2 , linestyle="--")
        

ax_main.scatter([1,2,3,4,5, 6],[1, 1,2,6,24, 120], s=20,color="black", zorder=2)
ax_main.scatter(3/2, np.sqrt(np.pi)/2, color='magenta', s=30, zorder=2)
ax_main.scatter(1/2, np.sqrt(np.pi), color='darkgreen', s=40, zorder=2)
ax_main.set_yticks([1,24, 120], ['1','24', '120'])
ax_main.set_xticks(list(range(-5,7))+ [0.5, 1.5])

ax_main.set_xticklabels(list(range(-5,7)) +['',''])# ['$\\frac{1}{2}$'])
ax_main.text(2.8, 8, s="(4, 3!)")
ax_main.text(3.8, 25, s="(5, 4!)")
ax_main.text(4.8, 115, s="(6, 5!)")


ax_main.text(-4.7, 95, "$ \Gamma(s) = \int_0^\infty t^{s-1}e^{-t} dt = (s-1) \Gamma(s-1) $\n$\qquad\equiv(s-1)!$", fontsize=12,
             bbox=dict(facecolor='white', alpha=0.8, edgecolor='gray'))
# ax_main.text(-3.2, 98, "$\\frac {\Gamma(s+1)} {s} $", fontsize=16,
#              bbox=dict(facecolor='white', alpha=0.6, edgecolor='none'))


# ax_main.legend()
ax_main.grid()
ax_main.set_ylim(-18, 125)
ax_main.set_xlim(-5.3, 6.3)

ax_main.set_ylabel('Γ(s)', labelpad=-5, rotation=0, fontsize=12)
ax_main.set_xlabel('s', labelpad=4, rotation=0, fontsize=12)



# Top-right plot
ax_1_2 = fig.add_subplot(gs[1, 1])  # First row, right column
s01 = s12[1:] - 1 # skip 0,1 to avoid /0
G_01 = G_12[1:]/s01
 
ax_1_2.plot(s12, G_12, label="$  \Gamma(s), \quad s \in [1,2] $", color=color['1_2'], zorder=1, linewidth=2.5) #, color="black", linestyle="--"
# ax_top.scatter([1],[1], label="$\Gamma(0) \equiv 0! = 1$",color='gray')

ax_1_2.scatter(3/2, np.sqrt(np.pi)/2, label="$\Gamma(1.5) = \sqrt{\pi}/2$",color='crimson', s=50, zorder=2)
ax_1_2.scatter([1,2],[1,1] ,color='black', label="$\Gamma(1) = \Gamma(2) = 1$", zorder=2)
# plt.xticks([1,1.5, 2.])

# gs = float(gamma_sym(0.5))
# gs1p5 = np.pi / (np.sin (np.pi * 1.5) * gs )

# plt.yticks([G_12[10], 1])#, ["$1/\sqrt{\pi}$", 1])
ax_1_2.set_xticks([1,3/2,2], [1, 1.5, 2])
ax_1_2.set_yticks([np.sqrt(np.pi)/2,1],  ["$\sqrt{\pi}/2$", 1])
# plt.yticks([np.sqrt(np.pi)/2,1], ["$\\frac{\sqrt{\pi}}{2}$", 1])

ax_1_2.grid()
# ax_top.set_ylabel('Γ(s)')
# ax_top.set_xlabel('s')
ax_1_2.set_ylabel('Γ(s)', labelpad=-15, rotation=0, fontsize=12)
ax_1_2.set_xlabel('s', labelpad=4, rotation=0, fontsize=12)

ax_1_2.legend()



# Bottom-right plot
ax_0_1 = fig.add_subplot(gs[0, 1])  # Second row, right column

s01 = s01[:-1]
G_01 = G_01[:-1]
ax_0_1.plot(s01, G_01, label="$ \Gamma(s), \quad s \in (0,1] $", color=color['0_1'], linewidth=2.5, zorder=1)
ax_0_1.plot(s01, G_01*torch.flip(G_01, [0]),
               label="$ \Gamma(s)\Gamma(1-s) =\\frac{\pi}{ \sin(\pi s)}$ $\Gamma$ mirror function", color='black', linestyle='--', alpha=0.5)



ax_0_1.scatter(1/2, np.sqrt(np.pi), label="$\Gamma(0.5) = \sqrt{\pi}$",color='darkgreen', s=50, zorder=2)
ax_0_1.scatter([1],[1],color='black', label="$\Gamma(1) = 1!$", zorder=2)
ax_0_1.scatter(0.5,np.pi,color='black',  zorder=2, alpha=0.5, s=15)

ax_0_1.set_ylabel('Γ(s)', labelpad=-15, rotation=0, fontsize=12)

ax_0_1.set_xlim(-0.05, 1.05)
ax_0_1.set_ylim(-0.05, 15)

ax_0_1.set_xticks([0, 0.5, 1.], [0, 0.5, 1])
ax_0_1.set_yticks([1,np.sqrt(np.pi), np.pi, 10], [1,"$\sqrt{\pi}$   ", "$\pi$", 10]) #"$\Gamma(0) = 1$"

ax_0_1.grid()

# ax_bottom.set_xlabel('s')
ax_0_1.legend()
# Adjust spacing
plt.tight_layout()

figformat = "png" # "pdf"
transparent = figformat=="pdf"

# plt.savefig(
#     f'Gamma_s.{figformat}',
#     format=figformat,
#     dpi=300,
#     bbox_inches='tight',
#     transparent=transparent
# )
plt.show()
``` 

</details>

<!-- outputs 6 -->
![004 gamma closeup](Gamma_/004_gamma_closeup.png)

<!-- /outputs -->

# Gamma in the Complex plane

The plots above only cover the $\mathbb{R}$. Typically extending to the complex plane is done with prebuilt functions, e.g. scipy. 
Also to check the values scipy gamma returns the same plot when run on the real range.



 if two holomorphic functions agree on any open set (or even just on a sequence converging to a point in their common domain), then they must be identical wherever they're both defined.

Holomorphic Functions are complex functions that are differentiable at every point in their domain.
* are infinitely differentiable,
* can be represented by convergent power series around any point in their domain
* satisfy the Cauchy-Riemann equation

Meromorphic Functions are functions that are holomorphic everywhere in their domain except at isolated points called poles



```python
from scipy.special import gamma
x = np.linspace(-5,6,11001)
g = gamma(x)
```

<details class="mathbook-drawing">
<summary>drawing code, 73 lines</summary>

```python
# figure: complex_glt
from matplotlib.colors import hsv_to_rgb
from matplotlib import colormaps


# Domain grid: s = sigma + i*y in [-4, 4] x [-3, 3]
re = np.linspace(-4.0, 4.0, 240)
im = np.linspace(-3.0, 3.0, 240)
X, Y = np.meshgrid(re, im)
Z = X + 1j * Y

# Evaluate meromorphic continuation; poles return NaN in SciPy >= 1.15
G = gamma(Z)
mag = np.clip(np.abs(G), 0.0, 6.0)
phase = (np.angle(G) + np.pi) / (2 * np.pi)  # Map (-pi, pi] to [0, 1)

# Domain color mapping: hue = phase, saturation = 0.85, value = 1.0
rgb = hsv_to_rgb(np.stack([phase, np.full_like(phase, 0.85), np.ones_like(phase)], axis=-1))
rgb[np.isnan(G)] = 1.0

fig = plt.figure(figsize=(16, 8))
ax2g = fig.add_subplot(2, 2, 1)
ax2g.plot(x,gamma(x), label="Γ(s).Re", color="black")
ax2g.plot(x,np.abs(gamma(x)), linestyle=":", label="|Γ(s)|", color="red", alpha=0.65, linewidth=3)
ax2g.set(yticks=[1,24,120], xticks=list(range(-5,7)), ylim=(-18.5, 125))
ax2g.legend()
ax2g.grid(True)

# 3D surface: height = capped |Gamma(s)|, color = arg(Gamma(s))
ax3d = fig.add_subplot(1, 2, 2, projection="3d")
ax3d.plot_surface(X, Y, mag, facecolors=rgb, rstride=2, cstride=2, linewidth=0, antialiased=True)
ax3d.set(xlabel="Re(s)", ylabel="Im(s)", zlabel="|Γ(s)| <= 6", zlim=(0, 6), title=f"|Γ(s)|, color =arg Γ(s)")
plt.tight_layout()
plt.show()



# 2D section along imaginary axis s = sigma + i*y (sigma = 0.0)
fig = plt.figure(figsize=(16, 5))
y_slice = np.linspace(-4.0, 4.0, 200)
ax2d = fig.add_subplot(1, 3, 1)
ax2dR = fig.add_subplot(1,3,2)
ax2dI = fig.add_subplot(1,3,3)
color=["black", "red", "green"]
sigmas = np.linspace(2, -1, 13)# [-.5, 0.0, 0.5]
stepper = lambda i, v=1, num=len(sigmas)-1, m=0.5: v - i*(v-m)/num
amin = 0.8
for i, sigma in enumerate(sigmas):
    g_slice = gamma(sigma + 1j * y_slice)
    # phase = (np.angle(g_slice) + np.pi) / (2 * np.pi)
    color =  colormaps['gray']((len(sigmas)-1 -i)/(len(sigmas)-1))
    ax2d.plot(y_slice, np.abs(g_slice), label=f"x={np.round(sigma,2)}", color = color, linewidth=stepper(i, v=4, m=0.5), alpha=stepper(i, v=1, m=amin), linestyle="-")
    ax2d.set(xlabel="y = Im(s)", ylabel="Γ(iy)", ylim=(-3.0, 3.0), title=f"|Γ(iy)|, s = {sigmas.min(), sigmas.max()}+i")
    ax2d.grid(True)
    ax2d.legend(loc=1)


for i, sigma in enumerate(sigmas):
    g_slice = gamma(sigma + 1j * y_slice)
    ax2dR.plot(y_slice, g_slice.real, label=f"x={np.round(sigma,2)}", color= colormaps['plasma'](i/(len(sigmas)-1)),  linewidth=stepper(i, v=4, m=0.5), alpha=stepper(i, v=1, m=amin), linestyle="-")
    ax2dR.set(xlabel="y = Im(s)", ylabel="Γ(iy)", ylim=(-3.0, 3.0), title=f"Γ(iy).Re s= {sigmas.min(), sigmas.max()}+i")
    ax2dR.grid(True)
    ax2dR.legend(loc=1)

sigmas = np.linspace(0, -1, 11)# [-.5, 0.0, 0.5]
for i, sigma in enumerate(sigmas):
    g_slice = gamma(sigma + 1j * y_slice)
    ax2dI.plot(y_slice, g_slice.imag, label=f"x={np.round(sigma,1)}", color= colormaps['viridis'](i/(len(sigmas)-1)),  linewidth=stepper(i, v=4, m=0.5), alpha=stepper(i, v=1, m=amin), linestyle="-")
    ax2dI.set(xlabel="y = Im(s)", ylabel="Γ(iy)", ylim=(-3.0, 3.0), title=f"Γ(iy).Im,  s = {sigmas.min(), sigmas.max()}+i")
    ax2dI.grid(True)
    ax2dI.legend(loc=1)
plt.tight_layout()
plt.show()
```

</details>

<!-- outputs 8 -->
![005 complex glt](Gamma_/005_complex_glt.png)

![006 complex glt](Gamma_/006_complex_glt.png)

<!-- /outputs -->

## Representing the complex rotations 
Some representations of rotations and argument boundaries of Gamma in the complex plane.
<details class="mathbook-drawing">
<summary>drawing code, 124 lines</summary>

```python
# figure: gamma_quiver
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.colors import Normalize, TwoSlopeNorm
from matplotlib.lines import Line2D
from scipy.special import gamma, digamma

# Fine grid for smooth contours and streamlines; avoid exact integers
xf = np.linspace(-3.8, 3.8, 320)
yf = np.linspace(-2.8, 2.8, 240)
Xf, Yf = np.meshgrid(xf, yf, indexing="xy")
Zf = Xf + 1j * Yf
Gf = gamma(Zf)      # SciPy >= 1.15 returns NaN at non-positive integer poles
Pf = digamma(Zf)    # psi(z) = Gamma'(z) / Gamma(z)

mag_f = np.abs(Gf)
fin_f = np.isfinite(Gf) & (mag_f > 0)
safe_mf = np.where(fin_f, mag_f, 1.0)
lm_f = np.where(fin_f, np.log(safe_mf), np.nan)
Uf_hat = np.where(fin_f, Gf.real / safe_mf, 0.0)
Vf_hat = np.where(fin_f, Gf.imag / safe_mf, 0.0)

# Coarse quiver grid (even counts skip x = 0 and y = 0 to avoid poles)
xq = np.linspace(-3.7, 3.7, 24)
yq = np.linspace(-2.7, 2.7, 18)
Xq, Yq = np.meshgrid(xq, yq, indexing="xy")
Zq = Xq + 1j * Yq
Gq = gamma(Zq)
Pq = digamma(Zq)

mag_q = np.abs(Gq)
fin_q = np.isfinite(Gq) & (mag_q > 0)
safe_mq = np.where(fin_q, mag_q, 1.0)
lm_q = np.where(fin_q, np.log(safe_mq), np.nan)
Uq = np.where(fin_q, Gq.real / safe_mq, 0.0)
Vq = np.where(fin_q, Gq.imag / safe_mq, 0.0)

# Because Gamma has no zeros, Re(Gamma) != 0 everywhere along Im(Gamma) = 0;
# masking splits the principal atan2 seam (arg = pi) cleanly from arg = 0.
im_arg_pi = np.where((Gf.real < 0) & (mag_f < 200), Gf.imag, np.nan)
im_arg_0  = np.where((Gf.real > 0) & (mag_f < 200), Gf.imag, np.nan)
re_zero   = np.where(mag_f < 200, Gf.real, np.nan)
psi_re_m  = np.where(np.isfinite(Pf) & (np.abs(Pf) < 30), Pf.real, np.nan)
psi_im_m  = np.where(np.isfinite(Pf) & (np.abs(Pf) < 30), Pf.imag, np.nan)

fig, axes = plt.subplots(2, 2, figsize=(18, 12.5), constrained_layout=True)

# 1. Top-down unit quiver colored by log|Gamma| + flip boundaries
ax = axes[0, 0]
ax.set_facecolor("#dfe4ea")
q1 = ax.quiver(
    Xq, Yq, Uq, Vq, np.clip(lm_q, -5.0, 5.0),
    cmap="viridis", angles="xy", scale_units="xy", scale=3.8,
    pivot="mid", width=0.0055, edgecolor="k", linewidth=0.18,
)
ax.contour(Xf, Yf, im_arg_pi, levels=[0], colors="black", linestyles="--", linewidths=1.3)
ax.contour(Xf, Yf, im_arg_0, levels=[0], colors="#0b7285", linestyles=":", linewidths=1.3)
ax.contour(Xf, Yf, psi_re_m, levels=[0], colors="#c92a2a", linewidths=1.5)
fig.colorbar(q1, ax=ax, label="ln|Γ(s)| (clipped [-5, 5])")
ax.set_title("1. Unit quiver colored by ln|Γ(s)| + flip curves")
ax.legend(
    handles=[
        Line2D([0], [0], color="black", ls="--", lw=1.3, label="arg=±π seam (Re<0, Im=0)"),
        Line2D([0], [0], color="#0b7285", ls=":", lw=1.3, label="arg=0 (Re>0, Im=0)"),
        Line2D([0], [0], color="#c92a2a", lw=1.5, label="Re ψ=0 (∂y arg flips)"),
    ],
    loc="upper left", fontsize=7.5, framealpha=0.88,
)

# 2. Log-length-scaled quiver colored by cyclic phase arg(Gamma)
ax = axes[0, 1]
ax.set_facecolor("#dfe4ea")
len_scale = 0.25 + 0.75 * (np.clip(lm_q, -5.0, 5.0) + 5.0) / 10.0
q2 = ax.quiver(
    Xq, Yq, Uq * len_scale, Vq * len_scale, np.angle(Gq),
    cmap="twilight", norm=Normalize(-np.pi, np.pi),
    angles="xy", scale_units="xy", scale=3.4,
    pivot="mid", width=0.0055, edgecolor="k", linewidth=0.18,
)
ax.contour(Xf, Yf, Gf.imag, levels=[0], colors="black", linewidths=1.0)
ax.contour(Xf, Yf, re_zero, levels=[0], colors="#495057", linestyles="--", linewidths=0.9)
cb2 = fig.colorbar(q2, ax=ax, ticks=[-np.pi, -np.pi/2, 0, np.pi/2, np.pi], label="arg Γ(s)")
cb2.ax.set_yticklabels(["−π", "−π/2", "0", "π/2", "π"])
ax.set_title("2. Log-scaled quiver colored by arg Γ(s)")

# 3. Polya vector field conj(Gamma): divergence- and curl-free streamlines
ax = axes[1, 0]
cf = ax.contourf(Xf, Yf, np.clip(lm_f, -5.0, 5.0), levels=36, cmap="viridis", alpha=0.92)
ax.streamplot(xf, yf, Uf_hat, -Vf_hat, color="white", density=1.3, linewidth=0.7, arrowsize=0.85)
for n in range(4):
    # Even n: Res = +1/n! (source, '+'); odd n: Res = -1/n! (sink, 'o')
    ax.scatter(-n, 0, s=55, c="#ffec99" if n % 2 == 0 else "#ff6b6b",
               edgecolor="k", marker="^" if n % 2 == 0 else "v", zorder=5)
ax.grid()
fig.colorbar(cf, ax=ax, label="ln|Γ(s)| (clipped [-5, 5])")
ax.set_title("3. Pólya streamlines conj(Γ): sources (▲) & sinks (▼)")

# 4. Phase-gradient quiver grad(theta) = (Im psi, Re psi)
ax = axes[1, 1]
ax.set_facecolor("#dfe4ea")
pm_q = np.abs(Pq)
fp_q = np.isfinite(Pq) & (pm_q > 0)
safe_pq = np.where(fp_q, pm_q, 1.0)
gx = np.where(fp_q, Pq.imag / safe_pq, 0.0)
gy = np.where(fp_q, Pq.real / safe_pq, 0.0)
q4 = ax.quiver(
    Xq, Yq, gx, gy, np.clip(Pq.real, -3.0, 3.0),
    cmap="coolwarm", norm=TwoSlopeNorm(vmin=-3.0, vcenter=0.0, vmax=3.0),
    angles="xy", scale_units="xy", scale=3.8,
    pivot="mid", width=0.0055, edgecolor="k", linewidth=0.18,
)
ax.contour(Xf, Yf, psi_re_m, levels=[0], colors="black", linewidths=1.7)
ax.contour(Xf, Yf, psi_im_m, levels=[0], colors="#495057", linestyles="--", linewidths=1.0)
fig.colorbar(q4, ax=ax, label="∂y arg Γ = Re ψ (blue CW, red CCW)")
ax.set_title("4. Phase-gradient ∇θ = (Im ψ, Re ψ) & CW/CCW flip")

for ax in axes.flat:
    ax.set_aspect("equal")
    ax.set_xlim(-3.8, 3.8)
    ax.set_ylim(-2.8, 2.8)
    ax.set_xlabel("Re(s)")
    ax.set_ylabel("Im(s)")

plt.show()
```

</details>

<!-- outputs 9 -->
![007 gamma quiver](Gamma_/007_gamma_quiver.png)

<!-- /outputs -->


# Zeta zeros
Jumping to first 5 nontrival zeros of Zeta. A bit of a nonsequitur since we havent developed the mapping of zeta to the complex plane thru gamma.

<details class="mathbook-drawing">
<summary>drawing code, 83 lines</summary>

```python
#figure: zetazeros
import mpmath as mp
import numpy as np
import matplotlib.pyplot as plt

mp.mp.dps = 20

# First 5 non-trivial zeros rho_n = 1/2 + i*gamma_n
zeros = [complex(mp.zetazero(k)) for k in range(1, 6)]
gammas = [z.imag for z in zeros]
gram_pts = [float(mp.grampoint(n)) for n in range(0, 4)]

# 1D critical line s = 1/2 + i*t
t_vals = np.linspace(0.0, 35.0, 650)
# Documented math: Z(t) = exp(i * theta(t)) * zeta(1/2 + i*t) is strictly real
z_hardy = np.array([float(mp.siegelz(t)) for t in t_vals])
zeta_line = np.array([complex(mp.zeta(0.5 + 1j * t)) for t in t_vals])

# 2D critical-strip patch containing rho_1, rho_2, rho_3
xs = np.linspace(-0.5, 1.5, 50)
ys = np.linspace(12.0, 35, 100)
X, Y = np.meshgrid(xs, ys, indexing="xy")
Z_grid = np.empty_like(X, dtype=np.complex128)
for j, y in enumerate(ys):
    for i, x in enumerate(xs):
        Z_grid[j, i] = complex(mp.zeta(mp.mpc(float(x), float(y))))

mag = np.abs(Z_grid)
safe_mag = np.where(mag > 1e-12, mag, 1.0)
# Normalized Polya vector field conj(zeta(s)) = (Re zeta, -Im zeta) / |zeta|
Ux = Z_grid.real / safe_mag
Vy = -Z_grid.imag / safe_mag

fig = plt.figure(figsize=(18, 12.5), constrained_layout=True)

# Panel 1: Hardy Z(t) sign changes and Gram points
ax1 = fig.add_subplot(2, 2, 1)
ax1.plot(t_vals, z_hardy, color="#1971c2", lw=1.6, label="Z(t)")
ax1.plot(t_vals, np.abs(z_hardy), color="#060504", lw=2, label="|Z(t)|", linestyle=":")
ax1.axhline(0.0, color="k", lw=0.8)
ax1.scatter(gammas, [0.0] * len(gammas), c="#e03131", zorder=5, label="Zeros γ₁..γ₅")
for g in gram_pts:
    ax1.axvline(g, color="#868e96", ls=":", lw=1.0)
ax1.set(xlabel="t = Im(s)", ylabel="Z(t)", title="1. Hardy Z(t) along Re(s) = 1/2 (Gram pts dotted)", xticks=[round(g, 2) for g in [0]+gammas])
ax1.legend(fontsize=8)
ax1.grid(alpha=0.3)

# Panel 2: Complex-plane trajectory zeta(1/2 + i*t)
ax2 = fig.add_subplot(2, 2, 2)
sc = ax2.scatter(zeta_line.real, zeta_line.imag, c=t_vals, cmap="plasma", s=6)
ax2.plot(zeta_line.real, zeta_line.imag, color="k", alpha=0.25, lw=0.7)
ax2.scatter([0.0], [0.0], c="#e03131", s=65, marker="x", lw=2.0, zorder=6, label="Origin (all zeros)")
fig.colorbar(sc, ax=ax2, label="t")
ax2.set(xlabel="Re ζ(1/2 + it)", ylabel="Im ζ(1/2 + it)", title="2. ζ(1/2 + it) loops threading (0, 0)")
ax2.set_aspect("equal")
ax2.legend(fontsize=8)
ax2.grid(alpha=0.3)

# Panel 3: Polya streamlines conj(zeta) over ln|zeta|
n = 5
ax3 = fig.add_subplot(2, 2, 3)
cf = ax3.contourf(X, Y, np.log(np.clip(mag, 1e-4, 20.0)), levels=30, cmap="viridis")
ax3.streamplot(xs, ys, Ux, Vy, color="white", density=1.35, linewidth=0.7, arrowsize=0.8)
ax3.axvline(0.5, color="#ffec99", ls="--", lw=1.0, alpha=0.8)
ax3.scatter([z.real for z in zeros[:n]], [z.imag for z in zeros[:n]],
            c="#ff6b6b", edgecolor="k", s=65, zorder=5, label="saddles")
fig.colorbar(cf, ax=ax3, label="ln|ζ(s)|")
ax3.set(xlabel="Re(s)", ylabel="Im(s)", title="3. Pólya field conj(ζ): saddles (index -1) at zeros",
        yticks=[round(z.imag,2) for z in zeros[:n]])
ax3.legend(fontsize=8, loc="upper left")

# Panel 4: 3D surface |zeta(s)| showing zero cones on Re(s) = 1/2
ax4 = fig.add_subplot(2, 2, 4, projection="3d")

ax4.plot_surface(X, Y, np.clip(mag, 0.0, 4.0), cmap="viridis", alpha=0.5, linewidth=0, antialiased=True)
ax4.plot((np.ones_like(t_vals)*.5)[190:], t_vals[190:], np.abs(z_hardy)[190:],  color="#060504", lw=2, label="|Z(t)|", linestyle=":")
ax4.scatter([z.real for z in zeros[:n]], [z.imag for z in zeros[:n]], n*[0.0], c="#ff6b6b", edgecolor="k", s=45, zorder=10)
ax4.set(xlabel="Re(s)", ylabel="Im(s)", zlabel="|ζ(s)|", zlim=(0.,4.5), yticks=[round(z.imag,2) for z in zeros[:n]],
        xticks=[-0.5, 0.0, 0.5, 1.0, 1.5], title="4. 3D |ζ(s)| dipping to 0 cones")
ax4.view_init(60, -20)
ax4.legend(fontsize=8, loc="upper right")

plt.show()
```

</details>

<!-- outputs 10 -->
![008 zetazeros](Gamma_/008_zetazeros.png)

<!-- /outputs -->

<details class="mathbook-drawing">
<summary>drawing code, 30 lines</summary>

```python
# figure: zetazeros2


zeros = np.array([complex(mp.zetazero(k)) for k in range(1, 8)])
zlast = zeros.imag[-1]
t_vals = np.linspace(0.0, zlast, int(zlast*1.1*20))
zeta_line = np.array([complex(mp.zeta(0.5 + 1j * t)) for t in t_vals])
zmask = zeta_line.imag >= 0
ni=np.where(zmask, zeta_line.imag, np.nan)
nr=np.where(zmask, zeta_line.real, np.nan)
_nr=np.where(zmask, np.nan, zeta_line.real)
_ni=np.where(zmask, np.nan, zeta_line.imag)
fig = plt.figure(figsize=(10,10), constrained_layout=True)
ax = fig.add_subplot(1, 1, 1, projection="3d")
ax.plot([t_vals[0], t_vals[-1]], [0,0],[0,0], color='black', linewidth=0.5)
ax.plot([0, 0], [-2,2], [0,0], color='black', linewidth=0.5)
ax.plot([0, 0], [0,0], [-2,2], color='black', linewidth=0.5)
for z in zeros.imag:
    ax.plot([z, z], [0.5,1], [0,0], color='black', linewidth=0.5)
ax.scatter(t_vals, -zeta_line.real, zeta_line.imag,  c=t_vals, cmap="viridis", s=2)
#ax.plot(t_vals, -nr, ni, color="red",)
ax.plot(t_vals, -_nr, _ni, color="red", linestyle=":")
ax.scatter(zeros.imag, np.zeros_like(zeros.real), np.zeros_like(zeros.real), color="black")
# ax.set(title="2. ζ(1/2 + it) loops threading (0, 0)")
ax.text(0, 0, 0, s=" ζ(1/2 + it)")
ax.view_init(15,160)
ax.set_axis_off()
plt.tight_layout()
plt.show()

```

</details>

<!-- outputs 11 -->
<details class="mathbook-output">
<summary>stderr: UserWarning: The figure layout has changed to tight</summary>

```text
<cell>:28: UserWarning: The figure layout has changed to tight
  plt.tight_layout()
```

</details>

![009 zetazeros2](Gamma_/009_zetazeros2.png)

<!-- /outputs -->
