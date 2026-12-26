# Persistence above a Brownian wall at large amplitude

**Zhouding Liu** · Research preprint · 6 pages

[Read the paper](Brownian_Wall.pdf) · [LaTeX source](Brownian_Wall.tex) · [Original conjecture in Remark 1.2](https://www.math.univ-toulouse.fr/~bmallein/publications/bmoverbm.pdf#page=2)

## The question

Fix a Brownian path $W$. What is the chance that an independent Brownian motion $B$, given a head start of one, stays above $\beta W$ up to time $t$? [Mallein and Miłoś](https://doi.org/10.1214/17-AIHP859) proved that the conditional probability is $t^{-\gamma(\beta)+o(1)}$ for almost every wall. They conjectured that the exponent is strictly convex and grows quadratically.

## Results

Theorem 1.1 proves strong convexity on every bounded interval and gives the large-amplitude expansion

$$
\gamma(\beta)=\frac{\beta^2}{4}+\frac12\log\beta+\frac{\log\pi-\gamma_{\rm E}-2}{4}+R(\beta).
$$

Here $\gamma_{\rm E}$ is Euler's constant. The remainder is positive for every $\beta>0$ and has order $(\log\beta)/\beta$ as $\beta$ tends to infinity.

- Theorem 2.1 extends the convexity argument to Ornstein–Uhlenbeck motion above an independent, continuous stationary wall with a finite second moment of its unit-interval maximum in absolute value, provided the wall is nontrivial.
- Sections 4 and 5 integrate the heights at the vertices of the Brownian majorant using [Groeneboom's decomposition](https://doi.org/10.1214/22-EJP769). The bounds on the remainder match in order.
- Proposition 6.1 gives harmonic and arithmetic mean bounds for the exponent obtained by averaging over the wall first. This also answers the unequal-rate comparison in Remark 1.7 of the authors' manuscript when the wall coefficient is nonzero.

This is an AI-assisted, unrefereed proof. Independent checks of the conditional bridge estimates and the passage from random vertex times to the persistence exponent are welcome.

Build with `latexmk -pdf Brownian_Wall.tex` using TeX Live.

**Keywords** — quenched persistence, random wall, Brownian motion, strict convexity, Ornstein–Uhlenbeck processes, concave majorant, Brownian excursion.
