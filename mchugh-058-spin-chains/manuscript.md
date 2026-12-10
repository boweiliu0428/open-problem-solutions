# Recovering the gap of a long spin ring from short intervals

**Bowei Liu**  
Department of Physics, Princeton University, Princeton, New Jersey 08544, USA  
December 2026 · McHugh problem 058

Consider a ring of spins in which every neighboring pair can simultaneously attain its lowest energy. How much energy does the cheapest excitation cost? On a long ring, computing the entire spectrum quickly becomes impractical. Rai and collaborators instead solve a sequence of optimization problems on short intervals. Each answer is a lower bound on the energy gap. McHugh’s question asks whether making the interval longer eventually recovers the whole gap.

For a chain with a unique infinite-volume frustration-free state described by an injective matrix product state, we give an affirmative answer under a positive periodic gap assumption. The main difficulty is at the two ends. A state with very low energy on a finite interval can carry extra information at its free ends, and simply tying the ends together can create an expensive bond. We replace short buffers at both ends before closing the ring. [McHugh, problem 058](https://jgmcm.github.io/problems/#problem-058) · [Rai et al., original hierarchy](https://doi.org/10.22331/q-2026-04-13-2065)

## Statements

Fix a finite on-site dimension $d\geq2$ and a translation-invariant nearest-neighbor interaction $0\leq h\leq I$, with $h\ne0$. Write $h_i$ for its translate. Frustration-free means that every bond can have energy zero in the same state. On an $L$-site ring, let $H_L=\sum_i h_i$ and let $\Delta_L$ be its **least strictly positive eigenvalue**, above the whole zero-energy space. Define $\Delta=\liminf_{L\to\infty}\Delta_L$. Let $\gamma_n$ be the optimum of the unrestricted $n$-site locally translation-invariant hierarchy, using the two-site-interaction convention of Eq. (17) in Rai et al.

* **General convergence.** If $\Delta>0$ and there is exactly one infinite-volume frustration-free state, represented by an injective matrix product state (MPS), then $\gamma_n\to\Delta$. Uniqueness ranges over **all** infinite-volume frustration-free states. The open intervals may have additional zero-energy states.
* **A rate for the parent-state case.** For the same MPS, suppose the zero-energy space of every sufficiently long open interval equals its canonical MPS boundary space, defined below. Then $0\leq\Delta-\gamma_n\leq C(\log n)/n$ for sufficiently large $n$.
* **A product-vacuum rate.** If some fixed open block has just the product vacuum $|0\rangle^{\otimes k}$ in its kernel, up to scalar multiples, then $0\leq\Delta-\gamma_n\leq C/n$. The constants may depend on the interaction and, here, the fixed block length.

The last two estimates make stronger assumptions than the first one. They bound the number of sites needed for a specified accuracy in this mathematical optimization problem.

## What an interval can tell us

An interval witness is a positive matrix $\rho$ on $n$ sites. Discarding its leftmost site or its rightmost site gives the same reduced matrix after relabeling. Thus every observable that fits inside the interval has the same expectation at every translated position. Normalize by $\omega(h_1)=1$, writing $\omega(X)=\operatorname{tr}(\rho X)$. This fixes a bond energy. The trace of $\rho$ itself can be arbitrarily large.

With $\{X,Y\}=XY+YX$, set $a=\omega(h_1^2)$ and $f_s=\omega(\{h_1,h_{1+s}\})$. The objective in Eq. (17) is $e=a+\sum_{s=1}^{n-2}f_s$. Choose a witness with $e\leq\gamma_n+1/n$. We use the hierarchy’s soundness $\gamma_n\leq\Delta$. At separations $s\geq2$ the bonds are disjoint and their product is positive. Also $0\leq a\leq1$ and $|f_1|\leq2$ by Cauchy–Schwarz. Therefore $\sum_{s\geq2}f_s$ over the retained separations is bounded independently of $n$.

Let $C$ be the sum of $m$ consecutive bonds in the untouched middle. Counting pairs by their separation gives

$$
\omega(C)=m,\qquad
\omega(C^2)=ma+\sum_{s=1}^{m-1}(m-s)f_s\leq me+2.
$$

Only the neighboring-pair correction can have an unfavorable sign, and its magnitude is at most two. This estimate controls almost all of a long ring using only local data, with an error independent of the trace.

## A bridge that reproduces the ground state at the join

An MPS assigns a $D\times D$ matrix $A^s$ to each possible spin value $s$. On a block of $t$ sites, keep its two end indices $a,b$ open and form the physical vector with coefficient $(A^{s_1}\cdots A^{s_t})_{ab}$ on the spin word $s_1\ldots s_t$. Call it $|a,b;t\rangle$ and call the span of these vectors $G_t$. The end indices describe the information a block can exchange with its surroundings. Injectivity says that, for a sufficiently long block, these $D^2$ vectors are linearly independent. The reduced state of the infinite MPS then has support $G_t$.

Reserve $\ell$ sites at each end of the interval, leaving $m=n-2\ell-1$ interior bonds. Insert $p$ extra sites between the right and left buffers to close the ring. On a pair of canonical buffer vectors with labels $(a,b)$ on the left and $(c,d)$ on the right, prepare $|c,b;2\ell+p\rangle$ along the joined segment, in ring order. Store the two former outer indices in an auxiliary system as $|a\rangle\otimes\sqrt{\lambda}|d\rangle$, where $\lambda$ is the faithful stationary boundary density in the right-unital MPS gauge. On the orthogonal complement, store the entire input in a separate auxiliary subspace and prepare a fixed normalized vector in $G_{2\ell+p}$. Extend this map $V$ by the identity on the middle.

Two properties explain this choice.

1. **The map changes norms very little.** The Gram matrix of the block vectors tends exponentially to the positive matrix with entries $\delta_{ac}\lambda_{bd}$ for the pair of columns $(a,b),(c,d)$. Hence the input and output Gram matrices on the canonical buffers have the same positive limit, uniformly for $p\geq0$. The complement is mapped isometrically into an orthogonal flag. Thus $(1-\eta_\ell)I\leq V^*V\leq(1+\eta_\ell)I$ on the entire input, with $\eta_\ell$ exponentially small in $\ell$. This uses the standard transfer-map convergence of injective MPS. [Fannes, Nachtergaele and Werner](https://doi.org/10.1007/BF02099178) · [Pérez-García et al., MPS representations](https://arxiv.org/abs/quant-ph/0608197)
2. **Only two new interface bonds can cost energy.** Every bond internal to the prepared segment annihilates the output on every branch. If both input buffers *and their adjacent interior sites* are canonical, ordinary multiplication of the two adjacent $A$ matrices with the prepared word gives one canonical word across the entire join. Both interface bonds then annihilate the output as well.

Write $B$ for the sum of the two interface bonds and $P_L,P_R$ for the projections outside $G_{\ell+1}$ on the two input end windows. The second property gives

$$
0\leq V^*BV\leq2(1+\eta_\ell)(P_L+P_R).
$$

Indeed $B\leq2I$, and the pullback vanishes on the common good space. For the first and second moments of the sewn witness $Y=V\rho V^*$ we can use $C+B$: all other bonds annihilate the image of $V$. There is no commutation assumption between $C$ and $B$.

## Why extra open-boundary states do not spoil convergence

Fix a large $\ell$ and set $k=\ell+1$. Let $\mu_n$ be the expectation in the input witness of the projector outside $G_k$ in any $k$-site window. Translation of windows leaves this number unchanged. We claim $\mu_n=o(n)$. Here is why the trace of the witness, however large, does not invalidate the argument.

Let $Q_L$ project onto the full periodic ground space, and let $P$ project outside $G_k$ in a fixed window. Then $\|P Q_L\|\to0$, uniformly in the window position. Otherwise one could center that window and take periodic ground vectors with a fixed positive probability in $P$. Compactness of density matrices on each fixed interval and a diagonal subsequence give a consistent infinite state. Every bond has zero energy in that state, yet its $P$ expectation is positive. This contradicts uniqueness, since the specified MPS has zero probability in $P$. This also bounds $\Delta_L$ above uniformly for large $L$: choose $k$ with $d^k>D^2$, replace one ground-state window by a vector outside $G_k$ tensored with the old exterior marginal, and observe that only $k+1$ bonds can cost energy. Its ground-space weight tends to zero by the same norm estimate.

Suppose instead $\mu_n\geq b n$ on a subsequence for some $b>0$. Sew each witness into a ring of length $L=n+p$ and project off the entire ring ground space, putting $X=(I-Q_L)Y(I-Q_L)$ and leaving the auxiliary system untouched. Since $H_L\geq\Delta_L(I-Q_L)$, the first-moment bounds above give

$$
\Delta_L\operatorname{tr}X\leq (1+\eta_\ell)(m+4\mu_n).
$$

Choose a $k$-site window in the untouched center. Its defect expectation in $Y$ is at least $(1-\eta_\ell)\mu_n$. Projection to $X$ changes it by at most $(2\|P Q_L\|+\|P Q_L\|^2)\operatorname{tr}Y$. **Choose the padding separately for each witness.** At fixed $n$ its trace is finite and $\operatorname{tr}Y\leq(1+\eta_\ell)\operatorname{tr}\rho$ independently of $p$. We can therefore choose $p$ large enough to make this error at most $1/n$ and ensure $\Delta_L\geq\Delta/2$.

Together these bounds put $\operatorname{tr}X$ between fixed positive multiples of $\mu_n$. The normalized states $X/\operatorname{tr}X$ retain a positive defect probability in their center. Every fixed interior bond, however, has energy tending to zero: projecting off $Q_L$ preserves its unnormalized expectation, which was at most $1+\eta_\ell$, and $\operatorname{tr}X\to\infty$. Taking a local limit yields the same contradiction with uniqueness. This proves $\mu_n=o(n)$.

Finally the seam has second moment at most $2\operatorname{tr}(YB)=o(n)$, while the middle has second moment at most $(1+\eta_\ell)(me+2)=O(n)$. By Cauchy–Schwarz their cross term is $o(n)$. The first moment is at least $(1-\eta_\ell)m$. Applying $H_L^2\geq\Delta_L H_L$, taking the lower limit in $p$, then letting $n\to\infty$ at fixed $\ell$, gives

$$
\liminf_{n\to\infty}\gamma_n\ \geq\
\frac{1-\eta_\ell}{1+\eta_\ell}\,\Delta .
$$

Sending $\ell\to\infty$ and using $\gamma_n\leq\Delta$ proves convergence.

## Where the two rates come from

Suppose first that every sufficiently long open chain has exactly $G_t$ as its kernel. Write $F$ for the sum of the original bonds on the two disjoint input windows of length $\ell+1$. In this case $F$ has a gap bounded below uniformly in $\ell$. To see this, choose a fixed long window on which the open Hamiltonian dominates a positive constant times the projection off $G_k$. Sum this inequality over its translates. Each original bond occurs at most $k-1$ times, and the sum of the projections is the canonical injective parent Hamiltonian, with its uniform open-chain gap and the same kernel. [Cirac et al., parent Hamiltonians and gaps](https://doi.org/10.1103/RevModPhys.93.045003)

It follows that $K=V^*BV\leq cF$ with $c$ independent of $\ell,n,p$. There are $2\ell$ bonds in $F$ and each has expectation one, so the seam-square cost is $O(\ell)$. For the cross term, at most two bonds of $C$ touch the support of $F$; each costs $O(\sqrt{\ell})$ by Cauchy–Schwarz, using $K^2\leq\|K\|K$. The other bonds $h_i$ commute with $K$ and $F$, hence $2h_iK\leq2c h_iF$. For each bond of $F$, summing these disjoint products costs $O(1)$ by the bounded sum of separated correlations from the interval estimate. In total the cross term also costs $O(\ell)$. The ring inequality now reads

$$
\Delta_{n+p}(1-\eta_\ell)m
\leq (1+\eta_\ell)m(\gamma_n+1/n)+O(\ell).
$$

The constants are uniform in the padding. Take the lower limit in $p$ and choose $\ell$ to be a sufficiently large constant times $\log n$. Exponential convergence of the Gram matrices makes $\eta_\ell=O(1/n)$, while $m$ is of order $n$. This proves the logarithmic-over-linear rate.

For the product vacuum, take $\ell=k-1$ fixed. Leave both input windows untouched and insert as many vacuum sites as desired at the seam. The map is an isometry, so $\eta_\ell=0$. The two interface bonds vanish on the kernel of the fixed $F$ and their pullback is bounded by a constant times $F$ by finite dimensionality. The same calculation now costs $O(1)$, giving the $1/n$ rate.

## AI use

OpenAI ChatGPT assisted with the proof strategy, estimates, and original research draft. OpenAI Codex assisted with reference checks and manuscript preparation.

## Note added during manuscript preparation

While preparing this manuscript for circulation, we learned of Quantum4242’s December 9 submission proving convergence of the local gap hierarchy under injective-MPS and uniqueness hypotheses. We developed the padding argument and quantitative bounds above independently, without knowledge of that proof. [Quantum4242’s manuscript](https://github.com/Quantum4242/lti-spectral-gap-convergence/blob/v0.2/MANUSCRIPT.md) · [Notice on McHugh’s tracker](https://github.com/jgmcm/problems/issues/1)
