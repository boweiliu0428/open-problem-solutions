# A reversible entangling gate and a spectator that cannot interact

**Bowei Liu**  
Department of Physics, Princeton University, Princeton, New Jersey 08544, USA  
December 2026 · Vienna problem 42 / F12

Imagine that Alice holds a qubit and a second device, while Bob holds one qubit. An ordinary quantum gate can entangle Alice’s qubit with Bob’s. Could the second device have measurement statistics that no quantum system can reproduce? In the model below it can. What makes the example interesting is a second question. Could *some other* reversible gate couple that device to the qubits? We show that every reversible map in this model leaves the two kinds of system separate.

## What the question requires

F12 asks about a probability-preserving embedding. Every state would be represented by a density matrix, every allowed yes/no test by a quantum effect, and the model would give the same probabilities after that translation. Random mixtures must keep their meaning. The version of November 30, 2026 also requires each local state cone to be irreducible: the system cannot be a classical choice between two disjoint sectors. The following construction addresses this precise formulation. [F12 and its revision history](https://openquantumproblems.com/p/F12) · [Original Vienna question](https://oqp.iqoqi.oeaw.ac.at/reversible-dynamics-on-composite-systems)

## The two disks and the gate

A state of the extra device is a pair of points in the closed unit disk, written $s=(v,w)$. Each allowed test is an affine function with values in $[0,1]$. For example, if $e$ is a fixed unit vector, a test can return “yes” with probability $(1+v\cdot e)/2$. A second test can use $w$ in the same way. The pure states are pairs of boundary points. Independent rotations of the two disks take any pure state to any other along a continuous path.

Write $S$ for this state space and $\mathcal D_d$ for the complex $d$-level quantum states. Here $\otimes_{\min}$ means the convex hull of product states, using a normalization coordinate for each affine state space. Choose

$$
A=S\otimes_{\min}\mathcal D_2,\qquad B=\mathcal D_2,\qquad AB=S\otimes_{\min}\mathcal D_4.
$$

Every product preparation across Alice and Bob is present. For an effect on Alice and fixed $s$, its action on her qubit is an ordinary quantum effect $E_s$. Pairing it with Bob’s effect $F$ gives the probability $\operatorname{tr}[(E_s\otimes F)\rho]$ on $s\otimes\rho$. This is in $[0,1]$ for every two-qubit state $\rho$, hence also for every mixture of the generators. Local effects span the local dual spaces: on a compact base any affine functional can be shifted and rescaled into the unit interval. Their products therefore determine the joint state. This is the local tomography required in the question.

The pure states of a minimal product are exactly products of pure states. To see this, decompose a state into pure products. If its two marginals are pure, every term must have those same two marginals. Conversely a mixed factor gives a nontrivial mixture. Alice’s pure-state space is consequently a product of two circles and the qubit Bloch sphere. Bob’s is the sphere. Both are connected. In a nontrivial direct sum, the pure states would fall into two disjoint nonempty closed faces. This proves irreducibility. Disk rotations and qubit unitaries act transitively on the local pure states and extend to reversible transformations of the composite.

Now apply $U(t)=\exp(-itX\otimes X)$ to the two qubits, with $X$ the Pauli bit flip. At $t=\pi/4$ it takes $|00\rangle$ to $(|00\rangle-i|11\rangle)/\sqrt 2$. Discarding Alice’s disk device then leaves a Bell pair. Local discarding takes every separable preparation to a separable one, so the gate really has created entanglement across the laboratories.

## Four preparations rule out a quantum representation

Fix Alice’s qubit and prepare the disk coordinates at $(ie,je)$ for signs $i,j\in\{-1,+1\}$. One test reads the first sign perfectly and another reads the second. The two opposite-corner mixtures are the same state: averaging either diagonal gives $(0,0)$.

Suppose the four preparations had quantum representatives. A state that gives probability zero for a positive effect $E$ is supported in $\ker E$. A state that gives probability one is supported in $\ker(I-E)$. These two spaces are orthogonal. Every pair of distinct sign labels differs in at least one perfectly readable sign, so the four representatives have pairwise orthogonal supports. The two diagonal mixtures would then be trace-one matrices on orthogonal subspaces. They cannot be equal. This already rules out the required representation on Alice’s side. The use of all effects matters here: the contradiction uses both sign tests. [Wang’s earlier square obstruction](https://github.com/jpbruneton/open_quantum_problems/issues/37)

## Why every reversible map preserves the spectator

Consider any finite composite $S^{\otimes_{\min}m}\otimes_{\min}\mathcal D_d$, with $m\geq1$ and $d\geq2$. **Every affine automorphism permutes the identical copies of $S$, applies a separate affine automorphism to each, and applies a single affine automorphism to the quantum state space.** In particular the quantum transformation cannot depend on the disk input. This is a statement about the full set of affine symmetries, so it covers any physical reversible group contained in it.

The proof reads the factors off the convex geometry. A *face* is a set of states such that whenever a mixture lies in it, every preparation receiving positive weight in the mixture also lies in it. Take two distinct pure tuples and consider the smallest face containing both.

| What differs between the two tuples? | Smallest common face |
| --- | --- |
| Only the quantum ray | A three-dimensional Bloch ball on the span of the two rays |
| Only one spectator, with one or both of its disk coordinates changed | A disk of dimension two, or a product of disks of dimension four |
| At least two elementary factors | The line segment joining the two tuples |

For the first two rows, fixing each common pure marginal gives a face. Within a disk the midpoint of distinct boundary points is interior, and within a two-dimensional complex subspace the mixture of the two rays has full support. This gives the dimensions in the table.

For the last row, every pure factor value $z$ has a nonnegative test functional $f_z$ vanishing only there. Use $I-z$ for a rank-one quantum projector and $2-v\cdot v'-w\cdot w'$ for the disk pair $z=(v,w)$ evaluated at $(v',w')$. For endpoints $x,y$, use $f_{x_i}$ at each fixed coordinate. On the differing coordinates add all product functionals $f_{x_i}\otimes f_{y_j}$ with $i\ne j$, inserting the unit functional elsewhere. A pure tuple where this sum vanishes is forced to be $x$ or $y$: as soon as coordinate $i$ differs from $x_i$, each other differing coordinate must take its $y$ value, and one such coordinate forces $i$ to take its $y$ value too. The zero face is exactly the segment.

Join pure tuples by an edge when their common face has dimension greater than one. Edges now mean “one factor changed.” A maximal clique is obtained by varying a single coordinate. Opposite edges of a chordless four-cycle vary the same coordinate, and such cycles let us move a coordinate line to any parallel line by changing the other coordinates one at a time. An affine automorphism must therefore permute the coordinate directions. The three-dimensional faces identify the quantum direction uniquely. Once the spectator permutation is undone, changing any one input changes only its own output. The resulting maps on individual factors are affine because each factor is the convex hull of a pure-coordinate line. Their action on pure products determines their action everywhere. Conversely all the listed maps preserve the convex hull of products. For related uses of faces to classify symmetries, see [Alfsen and Shultz](https://doi.org/10.1063/1.3399808).

The distinction between a laboratory and its elementary factors also arises in partial-swap models, where a reversible transformation can exchange whole subsystems between laboratories. In our example, observing a Bell pair certifies entanglement across the laboratories. The symmetry theorem explains why that observation alone says nothing about reversible coupling to the two disks. Whether a postquantum degree of freedom can itself participate in a reversible interaction in a different model remains open here. [Richens, Selby and Al-Safi, partial swaps](https://arxiv.org/abs/1610.00682)

## AI use

OpenAI ChatGPT assisted in developing the construction, the proof about faces, and the original research draft. OpenAI Codex assisted with reference checks and manuscript preparation.

## Note added during manuscript preparation

While preparing this manuscript for circulation, we learned of Jaime Nistal’s December 9 proof of a counterexample to F12, which also describes the connected two-disk construction. We developed the construction and symmetry argument above independently, without knowledge of his proof. [Nistal’s submission](https://github.com/n1stal/conjecture-lab/blob/ead404a6ad5fbc211b0ed70cd5887d9e342fbc14/research/2026-12-09-quantum/irreducible-hybrid-interaction/PROOF.md)
