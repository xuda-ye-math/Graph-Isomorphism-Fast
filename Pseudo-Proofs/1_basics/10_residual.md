---
namespace: 1_basics/10_residual
imports:
  - 1_model.md
  - 2_groups.md
  - 4_classical.md
  - 5_cycles.md
  - 6_primitive.md
  - 9_triples.md
---

# The characteristic residual and the detection of large factors

The residual is the least normal subgroup whose removal leaves only permitted composition factors. This module proves the residual and transfer assertions used in [HJ](../references.md#references::ref::HJ). We separate the degree of a faithful action from the log order of its group. In particular a small conjugacy class is counted in the specified quotient before lifting through any other cover.

---

<a id="1_basics/10_residual::def::cut"></a>`def::cut` << [1_basics/1_model::def::compact](1_model.md#1_basics/1_model::def::compact), [1_basics/1_model::def::sections](1_model.md#1_basics/1_model::def::sections)

**Definition (High simple groups in a compact coordinate).**
Let $G\in\mathfrak C(k;A,C)$ and $0<\theta\le1$. Call a simple group high here if it is nonabelian, nonalternating and has log order $>\theta k^2$. All other simple groups are permitted. A group is permitted if all its composition factors are. Put $D=2+A+C+\theta^{-1}$. The parameter convention in this module is that $k\ge D^{c_0}$ for a sufficiently large absolute exponent $c_0$.
In a supplied cover of $G$ we use the specified faithful action of $G$ to measure its degree. In algorithmic statements require that the comparison with $\theta k^2$ be computable in polynomial time on the supplied orders. 
For a rational cutoff $\theta k^2=a/b$ with positive integers $a,b$ polynomially bounded in $k$, take $s$ to be the bit length of $|T|$. If $a\ge bs$ the log order is below the cutoff. Otherwise $k\le\theta k^2<s$ at the assumed floor. Comparing $|T|^b$ with $2^a$ then uses only polynomially many bits in $s$.

---

<a id="1_basics/10_residual::lem::least"></a>`lem::least` << [1_basics/1_model::def::cover](1_model.md#1_basics/1_model::def::cover), [1_basics/1_model::def::sections](1_model.md#1_basics/1_model::def::sections)

**Lemma (A residual for composition factors).**
Fix any isomorphism-invariant test for permitted simple groups, including all abelian simple groups. Each group $G$ has a least normal subgroup $R(G)$ with permitted quotient. It is characteristic, perfect, and has no nontrivial permitted quotient. Residuals map onto residuals of quotients. They are computable in polynomial time on permutation sections with a polynomial test on the simple factors.

**Proof.**

Permitted groups are closed under extensions, normal subgroups and quotients by concatenating composition series. They are closed also under subdirect products. For two factors, the kernel on one factor identifies with a normal subgroup of the other. Induct by adding factors. Thus the intersection of all the indicated normal subgroups has permitted quotient. It is characteristic. If the residual had a proper normal subgroup with permitted quotient, intersecting the conjugates of that subgroup under $G$ and using extensions would contradict minimality. Taking the abelianization proves perfection.

For a surjection $G\to H$, the preimage of $R(H)$ has permitted quotient, and $H$ modulo the image of $R(G)$ is a quotient of a permitted group. These two inclusions give equality.

Compute by descending a chief series, starting with the residual of the trivial quotient. In one step write $\bar G$ for the new quotient group, $M$ for the chief layer and $L$ for the preimage of the old residual in $\bar G$. By the projection assertion the new residual $R$ satisfies $RM=L$. If $M$ is not permitted it lies in $R$ by minimal normality, giving $R=L$.

If $M$ is permitted, test $[L,M]$. For a nonidentity commutator with $M$ there are two cases. If $M$ is abelian then $[L,M]=[R,M]\le R$ and hence $M\le R$. For nonabelian $M$ it is essential to test the **outer** action as well.
In this case $M$ is centerless and $C_L(M)\cap M=1$. If $C_L(M)M<L$, then $R$ cannot centralize $M$, so again $M\le R$. If $C_L(M)M=L$, then $C_L(M)$ is normal in $\bar G$ with permitted quotient, since the extra factor is $M$. Hence $R=C_L(M)$.

The remaining case has $[L,M]=1$, so $M$ is central in $L$. Then $L'=R'=R$ by perfection. This includes the case of a permitted abelian layer with trivial action. Each step uses only series, products, commutators and centralizers from [operations](2_groups.md#1_basics/2_groups::thm::operations) and [kernels](2_groups.md#1_basics/2_groups::lem::kernels). $\blacksquare$

---

<a id="1_basics/10_residual::lem::large"></a>`lem::large` << [def::cut](#1_basics/10_residual::def::cut), [1_basics/4_classical::def::models](4_classical.md#1_basics/4_classical::def::models), [1_basics/6_primitive::def::mixed](6_primitive.md#1_basics/6_primitive::def::mixed)

**Lemma (The simple factors and their sizes).**
Write $R=R(G)$ for the residual in the stated cutoff. Then $G/R$ has hereditary mixed width

$$
                 O(\sqrt\theta\, k+\log(2+Ck)).
$$

There are at most $C/\theta$ high composition factors. Each high simple section $T$ has a classical model of dimension $n$ over a matrix field of size $Q=p^f$, satisfying

$$
        n\log Q=O(Ak),\qquad
        n=\Omega(\theta k/A),\qquad
        \log Q=O(A^2/\theta),\qquad
        \log\mu(T)\ge \sqrt{\theta/128}\, k .
$$

All homomorphisms from $R$ to a symmetric group of degree at most $(2+Ck^2)^4$ are trivial. The defining prime of a high factor is intrinsic, including if several realizations are available.

**Proof.**

The test is effective by [operations](2_groups.md#1_basics/2_groups::thm::operations). Alternating composition factors have degree $O(1+Ck^2)$ by order, and nonalternating nonabelian permitted factors have order at most $2^{\theta k^2}$. Apply [heredity](6_primitive.md#1_basics/6_primitive::lem::heredity), using these bounds in the first two alternatives and taking the matrix parameter to be one. The number of high factors follows from log order additivity.

A high section has a faithful action of degree at most $2^{Ak}$ by [operations](2_groups.md#1_basics/2_groups::thm::operations). The order test in [replacement](4_classical.md#1_basics/4_classical::lem::replacement) cannot stop there, as $\theta k^2>128Ak$ at the indicated floor. We obtain $n\log Q\le2Ak$ and $n^2\log Q>\theta k^2$. These give the dimension and field bounds. The minimum-index estimate follows from [minimum](4_classical.md#1_basics/4_classical::lem::minimum). That estimate holds for every high simple group, including the composition factors of any quotient under consideration. No such group can occur as a section on $(2+Ck^2)^4$ letters by the degree bound. The assertion on homomorphisms follows by [least](#1_basics/10_residual::lem::least).

To see the intrinsic prime in these dimensions, a large classical group of characteristic $p$ has $p$-part of log order $\Omega(n^2\log Q)$ by upper triangular unipotents on the first axes, using the paired action on their partners when present. At any other prime $r$ its log $r$-part is at most $O(n\log Q)$ from $\operatorname{GL}_n(Q)$. For odd $r$ set $d=\operatorname{ord}_r(Q)$ and sum over multiples $di\le n$.
The contributions are $(v_r(Q^d-1)+v_r(i))\log r$ by the binomial expansion. Their sum is at most $n\log Q+(n/d)\log r/(r-1)$. At $r=2$ use $Q^2$ for the even exponents and bound each odd term by $\log Q$. Thus only the defining prime can account for a fixed positive fraction of $\log|T|$ in the stated range. $\blacksquare$

---

<a id="1_basics/10_residual::lem::radical"></a>`lem::radical` << [def::cut](#1_basics/10_residual::def::cut)

**Lemma (The action on the solvable radical).**
For $R=R(G)$ write $F$ for its solvable radical and $P$ for its Fitting subgroup. Then $R/F$ is a direct product of high simple groups and

$$
                              [R,F]\le P.
$$

**Proof.**

The socle of $R/F$ is a product of nonabelian simple groups, with at most $Ck^2$ simple factors. Its centralizer is trivial since otherwise it contains a minimal normal subgroup and the socle has trivial center. The factor permutation is trivial by [large](#1_basics/10_residual::lem::large). The conjugation actions on the factors are inner because $R$ is perfect and the outer groups are solvable by [outer](4_classical.md#1_basics/4_classical::lem::outer). Hence $R/F$ equals this socle. Each factor is a quotient of $R$ and must be high by [least](#1_basics/10_residual::lem::least).

Take a chief series of $R$ passing through $F$. Its layers inside $F$ are elementary abelian. Consider an absolutely simple constituent $V$ of one such layer, in characteristic $r$. The layer becomes semisimple over the closure by splitting its finite endomorphism field.
For this argument use $R,F$ also for their images on $V$, so $R$ acts faithfully. Suppose $R$ fails to centralize $F$. Let $D_1$ be the last derived term of $F$ not centralized by $R$. Then $M=[R,D_1]\ne1$ satisfies

$$
          M'\le D_1'\le Z(R),\qquad M=[R,M].
$$

For the second equality work modulo $[R,M]$. Each commutator with a fixed member of $D_1$ now gives a homomorphism from the perfect group to a central subgroup, hence vanishes.

In particular $M$ is nilpotent of class at most two. Its Sylow $r$-subgroup is normal in $R$ and must act trivially by the fixed-vector argument. On $\operatorname{End}(V)$ the conjugation image of $M$ is abelian of order prime to $r$, since central elements act by scalars. Its simultaneous weight spaces are permuted by $R$.
Their number is at most $(Ck^2)^2$, so each is invariant by [large](#1_basics/10_residual::lem::large). Thus every element of $R$ commutes with the action of $M$ on $\operatorname{End}(V)$. This forces $[R,M]=M$ to act by scalars on $V$, contradicting $M\ne1$ and the second equality.

Returning to the original groups, $[R,F]$ centralizes every chief layer in $F$ and also the layers above $F$ since it lies inside $F$. Intersecting the series with this normal subgroup gives a central series there. Hence the subgroup lies in $P$ by [kernels](2_groups.md#1_basics/2_groups::lem::kernels). $\blacksquare$

---

<a id="1_basics/10_residual::lem::primes"></a>`lem::primes` << [def::cut](#1_basics/10_residual::def::cut), [1_basics/5_cycles::def::lifts](5_cycles.md#1_basics/5_cycles::def::lifts)

**Lemma (Separating the defining characteristics).**
For each defining prime $p$, take the stable derived group $R_p$ in the preimage in $R$ of the product of the simple factors of $R/F$ in characteristic $p$. The $R_p$ are commuting perfect characteristic subgroups with product $R$. If $P_p=O_p(R_p)$, then $T_p=R_p/P_p$ is a perfect central cover of that defining-$p$ simple product, and $Z(T_p)$ has order prime to $p$.

**Proof.**

Each subgroup is characteristic by [large](#1_basics/10_residual::lem::large), and the product projects onto $R/F$. Its quotient in $R$ is solvable and perfect, hence trivial. By [radical](#1_basics/10_residual::lem::radical), $R/P$ is a perfect central cover of $R/F$.

For $r\ne p$ let $U=O_r(R)$ and $V=U/\Phi(U)$, with $\Phi(U)=U'U^r$ the Frattini subgroup. Indeed a maximal subgroup of a finite $r$-group is normal of index $r$ by the normalizer condition, which follows by induction through the center. The formula follows by intersecting the hyperplanes of the elementary quotient. Every lift of a basis of $V$ generates $U$, since otherwise it lies in a maximal subgroup. Thus the automorphisms trivial on $V$ form an $r$-group by their free action on the set of basis lifts of $r$-power cardinality.

The entire nilpotent group $P$ acts trivially on $V$. The image of $R_p$ modulo its intersection with $P$ is a perfect central cover in characteristic $p$. In each factor the large special linear group on the first axes lifts by [covers](5_cycles.md#1_basics/5_cycles::lem::covers). It cannot act nontrivially on $V$, since a nontrivial action in characteristic $r$ requires at least $Q^{c n}-1$ dimensions for an absolute $c>0$ by the translation character argument of [minimum](4_classical.md#1_basics/4_classical::lem::minimum). The row translations normally generate this special linear group, by elementary matrices. The required dimension exceeds $Ck^2$ by [large](#1_basics/10_residual::lem::large).

The lifted groups normally generate the perfect central cover since their images normally generate the simple product. Thus $R_p$ acts trivially on $V$ and by perfection also on $U$, by the automorphism kernel argument. This proves that $R_p$ centralizes every other Sylow subgroup of $P$.

Different $R_p$ commute modulo $P$ by centrality of $F/P$ and perfection. For each prime $r$ at least one of a given pair centralizes $O_r(R)$. Fix an element of the other group. Projection of the commutator with it to $O_r(R)$ gives a homomorphism or antihomomorphism from the first perfect group into that $r$-group, by the commutator identities. The image is trivial. This holds at every $r$, proving commutation in $R$.

Likewise, for $y\in R_p\cap F$ we have $[R_p,y]\le P$ and all its components away from $p$ are trivial. Thus $[R_p,y]\le R_p\cap O_p(R)\le P_p$. Conversely $P_p$ lies in $F$ by characteristic normality and solvability. This gives the central cover $T_p$. It is a quotient over the simple product of the universal product of [covers](5_cycles.md#1_basics/5_cycles::lem::covers), whose center has order prime to $p$. The preimage of $Z(T_p)$ there is precisely that center. $\blacksquare$

---

<a id="1_basics/10_residual::lem::natural"></a>`lem::natural` << [def::cut](#1_basics/10_residual::def::cut), [1_basics/5_cycles::def::cycles](5_cycles.md#1_basics/5_cycles::def::cycles)

**Lemma (Removing the spin kernel in a faithful permutation action).**
In the setting of [primes](#1_basics/10_residual::lem::primes), the product of the natural perfect groups in characteristic $p$ maps onto $T_p$ over its simple product.

**Proof.**

Pull back to the product of universal perfect central covers, with its surjection onto $T_p$ by [covers](5_cycles.md#1_basics/5_cycles::lem::covers). Each factor admits the cycles of [cycles](5_cycles.md#1_basics/5_cycles::def::cycles) with $a_i\ge k/D^{O(1)}$ by [large](#1_basics/10_residual::lem::large). The only kernel to check is a spin involution in odd characteristic. Write $z$ for its image in $T_p$, and suppose $z\ne1$.

The action of $R_p$ on $P_p/\Phi(P_p)$ factors through $T_p$ and this space has dimension at most $Ck^2$. The spin element acts trivially by [spin](5_cycles.md#1_basics/5_cycles::lem::spin), using a fixed polynomial in $D$ as the parameter there. Choose an involution $\hat z$ above $z$ in $R_p$ by Sylow lifting.
It centralizes $P_p$, since its action lies in the $p$-group kernel on the Frattini quotient used in [primes](#1_basics/10_residual::lem::primes). Thus it is the unique involution above $z$. Any other lift equals $\hat z u$ with $u\in P_p$, and $(\hat z u)^2=u^2$. The element $\hat z$ is central in $R_p$ by uniqueness.

Take any point stabilizer $H$ of $R_p$ in the given faithful action. Its projection to $T_p$ has index at most $2^{Ak}$. Pull this projection back to the universal product, intersect with the single universal factor in question, and project to its natural group $C_i$. Neither intersection nor projection increases the index. By [single_frame](4_classical.md#1_basics/4_classical::lem::single_frame) the resulting subgroup contains a full supported perfect orthogonal group on a nondegenerate space of dimension at least

$$
                 n_i-O\big(Ak/(n_i\log Q_i)\big)>10 .
$$

Here $n_i^2\log Q_i>\theta k^2$ and the large remaining rank excludes the full-basis alternative. The pulled-back intersection contains the derived preimage of this supported group. Indeed choose lifts inside that intersection, and all further choices differ by the central kernel over $C_i$. Its commutators thus contain the entire derived group of the preimage. By [covers](5_cycles.md#1_basics/5_cycles::lem::covers) this includes the spin involution. Consequently the image of $H$ in $T_p$ contains $z$.

Taking a suitable odd $p$-power of an element of $H$ over $z$ gives the unique involution $\hat z$ there. This holds for every point, contradicting faithfulness. Hence the extra kernels vanish as claimed. $\blacksquare$

---

<a id="1_basics/10_residual::thm::residual"></a>`thm::residual` << [def::cut](#1_basics/10_residual::def::cut), [1_basics/5_cycles::def::cycles](5_cycles.md#1_basics/5_cycles::def::cycles), [1_basics/6_primitive::def::mixed](6_primitive.md#1_basics/6_primitive::def::mixed)

**Theorem (Structure, probe classes and effective bounds).**
For a compact coordinate $G$, take the least normal $R$ with permitted quotient. The following assertions hold at the polynomial floor in $D$.

1. The quotient has hereditary mixed width $O(\sqrt\theta\, k+\log(2+Ck))$. Every nontrivial quotient of $R$ has a high composition factor. The high factors are the simple factors of $R$ modulo its solvable radical, with count at most $C/\theta$ and sizes as in [large](#1_basics/10_residual::lem::large).
2. We have $R=\prod_p R_p$ with commuting perfect characteristic subgroups, without requiring directness. With $P_p=O_p(R_p)$, the perfect central cover $T_p=R_p/P_p$ of the high simple product at $p$ has center of order prime to $p$ and is covered by the corresponding natural product.
3. The disjoint cycle families of that product lift simultaneously in $R_p$ as an elementary abelian group of the same exponent $\ell$, where $\ell=3$ for $p\ne3$ and $\ell=5$ for $p=3$. Each family has $a_i\ge k/D^{O(1)}$ cycles. On every elementary abelian section of $P_p$ invariant under the lifted cycles each simultaneous weight has support at most two in total. If the section is invariant also under the normalizer in $R_p$ of the group of lifted cycles, the codimension of the fixed space of any one cycle in family $i$ is at most $2/a_i$ times the dimension of the section.
4. Each order-$\ell$ lift in $R_p$ of an individual cycle in these families has at most $2^{D^{O(1)}k}$ conjugates in $G$. The union of the $G$-classes of one cycle lift from each high factor generates $R$. The groups, charts, epimorphisms, selected lifts, conjugacy lists and centralizers of bounded tuples of these lifts can be computed in $2^{D^{O(1)}k}$ times a polynomial in the input. The computation includes preimages and representatives on a supplied cover.

**Proof.**

1. **The quotient.**
   Apply [least](#1_basics/10_residual::lem::least), [large](#1_basics/10_residual::lem::large) and [radical](#1_basics/10_residual::lem::radical). The only other factors of $G$ are permitted, since the radical is solvable and $G/R$ is permitted.
2. **Prime subgroups.**
   Apply [primes](#1_basics/10_residual::lem::primes) and [natural](#1_basics/10_residual::lem::natural). The faithful small-degree action in the latter proof is the one on the original compact coordinate.
3. **The lifted probes.**
   Map the product of the cycle groups in characteristic $p$ into $T_p$. It is elementary abelian of prime exponent $\ell\ne p$ and injects into the simple product. A Sylow $\ell$-subgroup in its preimage in $R_p$ maps isomorphically onto it, since the kernel is a $p$-group. Use this subgroup for all the lifts.
   Every prescribed family permutation and inversion in [count](5_cycles.md#1_basics/5_cycles::lem::count) is induced by conjugation in $T_p$ and hence, after lifting, up to conjugacy of the Sylow subgroup in the preimage. The correcting conjugator can be chosen in $P_p$, since the preimage is the product of $P_p$ and the chosen Sylow subgroup. Thus these symmetries all occur in the actual normalizer.

   On each elementary abelian chief layer inside $P_p$ for the $R_p$-action use [count](5_cycles.md#1_basics/5_cycles::lem::count) with dimension at most $Ck^2$. Its parameter can be chosen polynomial in $D$. A general invariant elementary section has an induced filtration by intersecting its numerator with the chief series and projecting to the section. The graded pieces are subquotients of these layers. The coprime cycle group acts semisimply, so no further characters occur. The same count on a normalizer-invariant section gives the moved fraction by symmetry.
4. **Conjugacy and computation.**
   Take a selected lift $s$ and write $t$ for its image in $T_p$. Along the chief flag in $P_p$, every $s$-fixed coset has a fixed representative, since the set of representatives has $p$-power size and the acting group has prime order $\ell\ne p$. Thus the centralizer indices multiply and

   $$
           \log[P_p:C_{P_p}(s)]\le (2/a_i)\log|P_p|
                     \le 2Ck^2/a_i .
   $$

   The conjugates of $t$ within $T_p$ are images of conjugates in the natural product. Only one component is used. There the difference of the cycle from the identity has rank at most $2(\ell-1)$ also after conjugation. Factoring a rank-$r$ difference as a product of an $n_i$-by-$r$ matrix and an $r$-by-$n_i$ matrix bounds the count by $Q_i^{O(n_i)}$.

   Automorphisms of $T_p$ inject into those of its central simple product. An automorphism trivial on that product differs from identity by a central-valued homomorphism from a perfect group. Hence the number of these inner classes in the full $G$-orbit is at most the product of the simple outer orders times the factorial of the number of factors. Its logarithm is $D^{O(1)}\log(k+2)$ by [outer](4_classical.md#1_basics/4_classical::lem::outer).

   Above a fixed conjugate of $t$ all order-$\ell$ lifts are $P_p$-conjugate, by Sylow conjugacy in the preimage of the cyclic group, with a unique element above the given generator in each Sylow subgroup. The projection count multiplied by the preceding centralizer index bounds the actual $G$-orbit. This count is made in $G$. It gives no assertion about the number of conjugates of an arbitrary further lift through a separate denominator.

   The group generated by the specified classes is normal in $R$ and surjective modulo $F$ because the images hit every pure factor nontrivially. Its quotient in $R$ is solvable and perfect, so trivial. Use [operations](2_groups.md#1_basics/2_groups::thm::operations) for all series and group computations and [replacement](4_classical.md#1_basics/4_classical::lem::replacement) for the charts. For each map from a natural product compute the derived graph over the simple product as in [spin](5_cycles.md#1_basics/5_cycles::lem::spin), using the existence just proved. The required vector actions have degree at most $2^{O(Ak)}$ per factor.

   Construct simultaneous lifts by Sylow operations and traverse the actual conjugacy orbits with generator words. The orbit of a bounded tuple is bounded by the product of the corresponding orbit bounds. Use the stabilizer of the tuple for its centralizer. For quotient input evaluate on the faithful domain and return full preimages by the given homomorphism. This proves the stated bit bound. $\blacksquare$

---

<a id="1_basics/10_residual::lem::transfer"></a>`lem::transfer` << [1_basics/1_model::def::sections](1_model.md#1_basics/1_model::def::sections), [1_basics/9_triples::def::factor](9_triples.md#1_basics/9_triples::def::factor)

**Lemma (Large simple sections from eighteen entries).**
Suppose two permutation groups on a finite set $Z$ have the same orbits on $Z^{18}$, allowing repetitions. Then they have the same nonabelian simple section types $T$ with $\mu(T)>\mu_*$. In particular for $|Z|\le2^{Ak}$ this holds for all simple section types of log order greater than $\theta k^2$ whenever $\theta k^2>\max\{Ak,\log(\mu_*!)\}$.

**Proof.**

The argument of [HJ](../references.md#references::ref::HJ) uses two triples per name to specify a factor and a subgroup in it. Instead choose six triples together and read the factor from the variation among them.

First suppose $P\le H$ have the same ordered $18$-orbits. For a nonabelian chief factor $A/B=\prod_j T_j$ of $H$ let $B_j$ be the kernel of $A\to T_j$. The group $H$ permutes the indices, with $hB_j h^{-1}=B_{hj}$. The subgroup $A$ fixes all indices. Fix $i$ with $\mu(T_i)>\mu_*$.

By [single](9_triples.md#1_basics/9_triples::cor::single) the group $T_i=A/B_i$ has a nontrivial orbit $\Omega$ on the $B_i$-orbits of triples from $Z$. It acts faithfully there by simplicity. The stabilizer $P_i$ of $i$ normalizes the action of $T_i$ on all $B_i$-orbits. Let $J$ be the group induced on $\Omega$ by the set stabilizer of $\Omega$ in $P_i$. It normalizes $T_i$ on $\Omega$.

Consider a nonconstant tuple $(\omega_1,\ldots,\omega_6)\in\Omega^6$. Choose a triple $v_1\in\omega_1$. For each $\omega_a$ lift an element of $T_i$ sending $\omega_1$ to $\omega_a$ to an element of $A$ with identity on all other factors. Apply these lifts to $v_1$, using the identity for $a=1$. The triples $v_a$ satisfy

$$
       B_i v_a=\omega_a,\qquad
       B_j v_a=B_j v_1\quad(j\ne i,\ 1\le a\le6).
$$

Thus $i$ is the unique index at which the six orbit labels are not all equal.

Lift any desired element of $T_i$ to $g\in A$. Match this move on all eighteen entries by one $h\in P$. For the triples $gv_a$ the unique index is still $i$ since $g$ normalizes every $B_j$. For $hv_a$ it is $hi$.
Hence $hi=i$. Also $h$ sends $\Omega$ to a $T_i$-orbit meeting $\Omega$, so it preserves $\Omega$. Its induced element of $J$ realizes the desired move.

For a constant tuple replace the last entry by another point of $\Omega$. Matching the new tuple matches the original point and hence the constant tuple. Thus $J$ and $JT_i$ have the same six-orbits.

Take a maximal proper invariant partition for $JT_i$ on $\Omega$, allowing singletons. On the parts the larger group is primitive and $T_i$ has faithful image by simplicity and transitivity. The induced groups have the same six-orbits by choosing representatives. The smaller is transitive and primitive by equality of pair orbits, since every invariant equivalence is a union of such orbits. By [closure](6_primitive.md#1_basics/6_primitive::lem::closure) their socles agree. The image of $T_i$ is simple and normal in the larger induced group, so belongs to that socle and hence to the smaller group. This exhibits $T_i$ as a section of $P$.

For arbitrary groups with equal $18$-orbits take their generated group as $H$. It preserves every common orbit and has the same orbits. A nonabelian simple section $T$ of the first group is a section of a simple constituent $T_i$ of a chief factor of $H$. Indeed intersect a chief series with the numerator of the section and take images in $T$. At the step from $T$ to $1$ we get a section of the corresponding chief factor. Project to its coordinates successively by [projection](9_triples.md#1_basics/9_triples::lem::projection).

A faithful permutation representation of $T_i$ of degree $\mu(T_i)$ witnesses the section $T$. Thus $\mu(T_i)\ge\mu(T)$ by that same lemma. For $\mu(T)>\mu_*$ apply the first part with $P$ the second group and take the section $T$ again. Interchange the groups for equality.

Finally $\mu(T)\le\mu_*$ implies $|T|\le\mu_*!$ for nonabelian simple $T$, by a least-index action. An abelian simple section has prime order at most $|Z|$. Thus the two inequalities on the cutoff imply the last assertion. $\blacksquare$
