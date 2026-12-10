# Domino tilings of an odd rectangle with one missing square

**Bowei Liu**  
Department of Physics, Princeton University, Princeton, New Jersey 08544, USA  
December 2026 · Byun–Goddard, Conjecture 3.7

Remove a corner square from a $5\times11$ checkerboard. The remaining board has **380,160** domino tilings. Move the hole to row 3, column 3, and it has **390,652**. Both holes have the same checkerboard color, and both counts are divisible by four. Only the first is divisible by eight. This report explains how to predict the remainder from the side lengths and the two coordinates of the hole.

## The answer

Let the board have $2m+1$ rows and $2n+1$ columns. Count from **one** in both directions, starting in a corner. Write $M=mn$, $g=\gcd(m+1,n+1)$, and $D(r,c)$ for the number of tilings after removing square $(r,c)$. Assume $m,n\geq1$ for now.

**An even–even hole.** Put $(r,c)=(2i,2j)$. The count is zero modulo eight unless $g=2$ and $i,j$ are both odd. In that exceptional case $m,n$ are odd and

$$
D(2i,2j)\equiv 2(-1)^{(M-1)/2}\pmod 8.
$$

Byun and Goddard asked whether four divides this count whenever at least one side of the board is 1 modulo 4. Such a side makes $m$ or $n$ even, ruling out the exception. The count is therefore divisible by **eight**. This is sharp: a $3\times5$ board with hole $(2,2)$ has eight tilings. [Original conjecture, preprint version](https://arxiv.org/abs/2502.05918)

**An odd–odd hole.** Write $(r,c)=(2a+1,2b+1)$. The full rule is

| Condition | Remainder of $D(r,c)$ modulo eight |
| --- | --- |
| $M$ even and $g=1$ | $(-1)^{M/2}$, read as 1 or 7 |
| $M$ even, $g=3$, and both $a,b$ are 1 modulo 3 | 4 |
| $M$ odd, $g=2$, and both $m,n$ are 1 modulo 4 | 4 |
| All other cases | 0 |

For the opening example, $m=2$, $n=5$, and $g=3$. At the corner, $a=b=0$. At $(3,3)$ both are 1, giving the change from zero to four. A separate row-by-row count that places dominoes directly reproduces both exact numbers.

**The other holes.** If $r,c$ have opposite parity, the remaining board has unequal numbers of black and white squares. Each domino uses one of each, so the count is zero. On a one-square-wide strip, a hole at an odd position leaves two even paths, each with a unique tiling. A hole at an even position leaves zero tilings.

On a square of side $2k+1$, Byun and Goddard proved divisibility by $2^k$ for every hole of the majority color. Thus all the square residues vanish modulo eight once $k\geq3$. Unequal sides allow the position dependence seen on the $5\times11$ board. [Byun and Goddard, square theorem](https://arxiv.org/abs/2502.05918)

## Why most tilings disappear modulo eight

Draw a smaller grid through the odd–odd squares of the original board. Its vertices are those squares, its faces are the even–even squares, and its edge midpoints are the mixed-parity squares. Also draw the dual graph joining adjacent faces, including the exterior face. Keep separate dual edges on the boundary even when they join the same two faces.

Every domino touches one midpoint. If it joins the midpoint to a grid vertex, direct the corresponding grid edge out of that vertex. If it joins the midpoint to a face, direct the crossing dual edge out of that face. Exactly one of each crossing pair of edges is used. Reading the arrows backwards reconstructs every domino.

For an even–even vacancy the dual graph has two roots, the exterior and the missing face. Both have outdegree zero. Every other dual vertex and every primal vertex has outdegree one. Fix the undirected set of chosen primal edges. Each of its connected components then contains exactly one cycle. If there are $k$ such components, Euler’s formula gives $k+1$ complementary dual components. The two roots belong to separate trees: a connected component with $v$ vertices and $t$ roots has $v-t$ edges, so $t\leq1$. The other $k-1$ dual components each contain a cycle. Branches point towards their root or cycle, and each cycle can be oriented in either direction. This gives $2^k2^{k-1}$ tilings for the fixed edge set.

Only $k=1$ survives modulo eight. The dual choice then consists of two trees spanning all dual vertices, one tree per root. Conversely the complementary primal graph of any such forest is connected by planar duality and has as many edges as vertices, hence just one cycle. Each forest gives two tilings. The rooted matrix-tree theorem counts these forests by deleting both roots from the dual Laplacian. The remaining matrix is $4I-A_h$, where $A_h$ is the adjacency matrix of the $m\times n$ face grid with the missing face removed. Consequently

$$
D(2i,2j)\equiv 2\det(4I-A_h)\pmod 8.
$$

This use of oriented cycles comes from the dimer–web correspondence. [Bouttier, Bowick, Guitter and Jeng](https://doi.org/10.1103/PhysRevE.76.041140) · [Poghosyan, Priezzhev and Ruelle](https://doi.org/10.1103/PhysRevE.77.041130) · [Chaiken’s all-minors matrix-tree theorem](https://doi.org/10.1137/0603033)

To evaluate the last determinant we only need it modulo four. Its diagonal entries, all four, can be set to zero. If the two color classes of the smaller punctured grid have different sizes, its bipartite adjacency matrix is singular. If they have equal size $p=(M-1)/2$, the determinant is $(-1)^p\det(B)^2$, with $B$ the matrix joining one color class to the other. An even square vanishes modulo four, and an odd square is one. The parity of $\det B$ is the parity of the smaller grid’s matching count, since the signs in the determinant expansion disappear modulo two. Byun and Goddard’s parity theorem applied on this smaller board gives odd precisely in the exception above. Equivalently this is the diagonal cofactor criterion in the grid calculation below.

## Why the position of an odd–odd hole matters

An odd–odd hole is a missing *vertex* of the smaller primal grid. Draw a cut from that vertex to the left edge. On the $m\times n$ face grid, flip the sign of each vertical edge crossed by the cut. In one-based face coordinates these join rows $a$ and $a+1$ at columns $1,\ldots,b$ if $1\leq a<m$. Write $A_\gamma$ for the resulting signed adjacency matrix. The vacancy determinant gives the exact identity

$$
D(2a+1,2b+1)=\det(4I-A_\gamma).
$$

The signs record which loops surround the hole. To see the counting behind the identity, ground the signed dual incidence matrix at the exterior face. Its product with its transpose is $4I-A_\gamma$. Cauchy–Binet expands the determinant as a sum of squared incidence minors. A nonzero minor consists of a tree at the exterior and disjoint unicyclic components. Removing leaves reduces each cycle’s contribution to $1$ minus the product of its edge signs, up to an overall sign. Its square is four precisely when the cycle encloses the hole. Such cycles are nested. Between them the complementary primal graph has one unicycle per annulus and a tree at the hole. Orienting the primal and dual cycles gives the same factor of four per enclosing loop. This is the signed determinant of the dimer literature. The step here is its evaluation modulo eight. [Poghosyan, Priezzhev and Ruelle, §II](https://doi.org/10.1103/PhysRevE.77.041130)

**The grid calculation.** Over the two-element field, the nullity of the ordinary $m\times n$ grid adjacency is $g-1$. Here is one derivation. For the path adjacency $P_j$, the characteristic polynomials satisfy $f_0=1$, $f_1=x$, $f_{j+1}=xf_j+f_{j-1}$. An endpoint is cyclic: its first $j$ successive images first reach each successive vertex with coefficient one. The grid-kernel equation is $P_m X=X P_n$, so its solutions are module maps between the cyclic modules with relations $f_m$ and $f_n$. Their dimension is $\deg\gcd(f_m,f_n)$. Putting $U_j=f_{j-1}$ and $U_0=0$, the recurrence gives $U_{a+b}=U_{a+1}U_b+U_aU_{b-1}$. Consecutive polynomials are coprime, and Euclid’s algorithm on the indices gives $\gcd(U_a,U_b)=U_{\gcd(a,b)}$. This yields the stated nullity.

**If $M$ is odd**, the constant term $\det(-A_\gamma)$ vanishes by color imbalance. Modulo eight the diagonal expansion therefore leaves four times the sum of its principal cofactors. Signs disappear modulo two. The grid has odd sides, so $g$ is even, and its cofactors all vanish unless $g=2$. In that case the kernel is spanned by the indicator $v$ of sites with two odd coordinates. Symmetry and rank imply that the adjugate is $vv^{\mathsf T}$ over the two-element field. The sum of its diagonal entries has parity $(m+1)(n+1)/4\bmod 2$. This gives the third row of the table.

**If $M$ is even**, all single diagonal cofactors vanish by color imbalance after deleting one vertex. We are left with $(-1)^{M/2}\det(B_\gamma)^2$ modulo eight, for the square signed biadjacency matrix $B_\gamma$. Its binary nullity is $(g-1)/2$: the full adjacency has two transpose blocks of the same rank. For $g=1$ its determinant is odd, whose square is one modulo eight. For $g\geq5$ at least two invariant factors are even, so its determinant is divisible by four.

The remaining case is $g=3$. The unsigned biadjacency $B$ is singular over the reals: both path lengths plus one are multiples of three, so the two paths have eigenvectors of eigenvalues $+1$ and $-1$ whose tensor product is a zero mode. Over the two-element field the vector $q_t=\mathbf1_{3\nmid t}$ is a path eigenvector of eigenvalue one on each side. The restrictions of $q_iq_j$ to the two colors span the one-dimensional left and right kernels of $B$. Its adjugate modulo two is their outer product. In particular an edge cofactor is odd exactly when neither endpoint has a coordinate divisible by three.

Flipping an edge changes its entry by $-2$. In the determinant modulo four, only single changes survive, and $\det B=0$. Thus $\det B_\gamma$ is two modulo four precisely when the cut crosses an odd number of edges with odd cofactor. The two rows $a,a+1$ avoid multiples of three exactly when $a\equiv1\pmod3$. On those rows $b-\lfloor b/3\rfloor$ columns qualify, an odd number exactly when $b\equiv1\pmod3$. Boundary cuts give zero qualifying edges, consistent with the rule. Squaring gives the position-dependent remainder four.

## AI use

OpenAI ChatGPT assisted with the derivations, numerical tests, and original research drafts. OpenAI Codex helped reproduce the two counts in the opening example by direct enumeration, check references, and edit this report.

## Note added during manuscript preparation

While preparing this manuscript for circulation, we learned that TrureTuring had proved the even–even residue formula in a December 8 submission, settling Byun and Goddard’s conjecture. We developed the counting arguments and residue formulas above independently, without knowledge of that proof. [TrureTuring’s submission](https://github.com/the-omega-institute/trureturing/pull/41776)
