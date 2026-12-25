---
namespace: 6_literal/2_affine
imports:
  - ../1_basics/1_model.md
  - ../1_basics/2_groups.md
  - ../3_interfaces/1_model.md
  - ../3_interfaces/4_products.md
  - ../3_interfaces/6_contracts.md
  - 1_prefix.md
---

# Returning an affine answer through the shared action

An affine test requires one displacement vector to vanish. Even when its class is determined by the shared action, that action may be too large for a coefficient comparison. The fixed-evaluation reduction of [HJ](../references.md#references::ref::HJ) tests this class on dual spaces visible at individual roles. Two issues are essential. Evaluations must be independent of the hidden part of the lift, including its offset. The tested functionals must span the required dual, even if the raw module is not semisimple.

Throughout, a *rational type* is an isomorphism class of simple modules over the actual prime field $\mathbb F_p$. In a semisimple module we group all copies of one rational type into its isotypic summand. This field matters because an additive image of a translation subgroup is automatically an $\mathbb F_p$-space. Taking its span over a larger field could introduce vectors with no translating lift.

---

<a id="6_literal/2_affine::lem::independent"></a>`lem::independent` << [3_interfaces/1_model::def::task](../3_interfaces/1_model.md#3_interfaces/1_model::def::task)

**Lemma (Independent rational translations).**
Let $U$ act affinely on a finite $\mathbb F_p$-space $M$, with offset $d$ and semisimple linear action $m$. Write $M=\bigoplus_\lambda M_\lambda$ for its isotypic decomposition over $\mathbb F_p$, with $m_\lambda:U\to\operatorname{GL}(M_\lambda)$ the restricted linear action. Put

$$
    L_\lambda=\ker m_\lambda,\qquad
    L_0=\bigcap_\lambda L_\lambda,\qquad
    W_\lambda=\operatorname{pr}_\lambda d(L_\lambda).
$$

If all the $L_\lambda$ have equal index in $U$, then

$$
                       d(L_0)=\bigoplus_\lambda W_\lambda.
$$

**Proof.**

Write $d_\lambda=\operatorname{pr}_\lambda d$. On $L_\lambda$ the projected offset is additive. For $u\in U$ and $b\in L_\lambda$,

$$
 \begin{aligned}
 d_\lambda(ubu^{-1})
     &=d_\lambda(u)+m_\lambda(u)d_\lambda(b)
         +m_\lambda(u)m_\lambda(b)d_\lambda(u^{-1})\\
     &=m_\lambda(u)d_\lambda(b).
 \end{aligned}
$$

In particular $d(L_0)$ is a submodule, so it is the sum of its isotype projections. Denote the $\lambda$-projection by $W_0\le W_\lambda$ for this proof.

If $W_0\ne W_\lambda$, take a simple nonzero quotient $X$ of $W_\lambda/W_0$. The resulting homomorphism $f:L_\lambda\to X$ is onto, equivariant for conjugation, and zero on $L_0$. Intersect $L_\lambda$ successively with all the other $L_\mu$.
The images under $f$ are invariant. At the first drop we have a normal intersection $J$ with $f(J)=X$ and $f(J\cap L_\mu)=0$. Because $[J,L_\mu]\le J\cap L_\mu$, equivariance shows $L_\mu$ acts trivially on $X$.

The simple quotient $X$ has type $\lambda$, hence linear kernel $L_\lambda$. We have $L_\mu\le L_\lambda$, and equality of indices forces equality of kernels. Then $J\le L_\mu$, contradicting the drop. This gives $W_0=W_\lambda$ for each $\lambda$. $\blacksquare$

---

<a id="6_literal/2_affine::lem::evaluate"></a>`lem::evaluate` << [3_interfaces/1_model::def::task](../3_interfaces/1_model.md#3_interfaces/1_model::def::task)

**Lemma (Offsets on fixed dual spaces).**
Let $M$ be a semisimple isotypic module over $\mathbb F_p$ for an affine action of $U$. Suppose the offset vanishes on the linear kernel. For each subnormal $N\le U$ it vanishes on $N$ after evaluation at any element of $(M^*)^N$. The same conclusion holds for several isotypes if the corresponding projected offset vanishes on each of their linear kernels.

**Proof.**

Treat one isotype at a time. At one normal restriction the module is semisimple with conjugate types by [clifford](1_prefix.md#6_literal/1_prefix::lem::clifford). The new kernels consequently have equal index, and their intersection is the old linear kernel inside the new group. There is zero offset on the intersection. Apply [independent](#6_literal/2_affine::lem::independent) to the new group.

It gives zero projected offset on each new isotype kernel. Repeat on the individual types down the subnormal chain. At the end the offset projection on the trivial isotype of $N$ is zero on $N$. A fixed functional kills every nontrivial simple submodule, giving the assertion. $\blacksquare$

---

<a id="6_literal/2_affine::lem::span"></a>`lem::span` << [3_interfaces/1_model::def::roles](../3_interfaces/1_model.md#3_interfaces/1_model::def::roles), [3_interfaces/1_model::def::task](../3_interfaces/1_model.md#3_interfaces/1_model::def::task), [3_interfaces/1_model::def::reading](../3_interfaces/1_model.md#3_interfaces/1_model::def::reading)

**Lemma (Detection by genuine roles).**
Let $U$ act on a raw linear module with summands on a transported list of occurrences $i$. In the stabilizer of $i$ take a subgroup $N_i$ trivial on its summand. Suppose the subgroups are transported by $U$ and are subnormal in $U$. On any semisimple subquotient $Z$ of the raw dual,

$$
                          Z=\sum_i Z^{N_i}.
$$

The assertion holds also for a restricted group and its displayed sublist whenever the same properties hold. In particular one can use the kernels of decorated paths followed by the indicated local linear map at top identity.

**Proof.**

At $i$, the local dual is a quotient of a sum of copies of the permutation module on the cosets of $N_i$ in the position stabilizer. Send the coset of identity to each of a spanning list of vectors fixed by $N_i$. Inducing to $U$ gives the whole dual on that orbit, as a quotient of a sum of $\operatorname{Ind}_{N_i}^U 1$. The orbit calculation uses actual transports of the summands. Hence every simple constituent has a nonzero $N_i$-fixed vector for some $i$ by [clifford](1_prefix.md#6_literal/1_prefix::lem::clifford).

Each simple summand of $Z$ contains such a vector. The indicated sum of fixed spaces is $U$-invariant because the $N_i$ are transported, so it contains that entire summand. This proves the formula. Restriction preserves the argument under the given hypotheses. For decorated kernels use [kernel_order](../3_interfaces/1_model.md#3_interfaces/1_model::lem::kernel_order), intersecting the relevant chains on a tuple. $\blacksquare$

---

<a id="6_literal/2_affine::lem::correct"></a>`lem::correct` << [3_interfaces/1_model::def::task](../3_interfaces/1_model.md#3_interfaces/1_model::def::task), [1_basics/1_model::def::transport](../1_basics/1_model.md#1_basics/1_model::def::transport)

**Lemma (Correction by a joint translating subgroup).**
Let a group of actual maps act affinely on a transported family of vector spaces with a chosen origin in each. Let $P$ be transported normal subgroups acting by translations. Suppose one has the complete answer for sending zero into the target translation image $d(P)$ on each object. The exact zero answer can be recovered on the original maps by polynomially many group and linear operations.

**Proof.**

The additive maps $d|_P$ have elementary abelian images. Compute their kernels and lifts of vector bases on the actual permutation groups using [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations), for example with the map into unipotent affine matrices. To correct a representative $a$ multiply on the left by a destination element $u\in P$ with $d(u)=-d(a)$. Then $d(ua)=0$. Do this also for each homogeneous generator on its own side.

The corrections cover the entire image modulo $P$ because the comparison before correction is saturated by $P$. Add the full kernel of $d|_P$. Dividing a zero solution by a lift of its image modulo $P$ proves that the generated answer is full. Corrections on projected summands separately would require a proof of the corresponding joint image equality. $\blacksquare$

---

<a id="6_literal/2_affine::def::return"></a>`def::return` << [3_interfaces/1_model::def::system](../3_interfaces/1_model.md#3_interfaces/1_model::def::system), [3_interfaces/1_model::def::task](../3_interfaces/1_model.md#3_interfaces/1_model::def::task), [3_interfaces/1_model::def::joint](../3_interfaces/1_model.md#3_interfaces/1_model::def::joint), [6_literal/1_prefix::def::translation](1_prefix.md#6_literal/1_prefix::def::translation), [3_interfaces/6_contracts::def::witness](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::witness), [3_interfaces/6_contracts::def::support](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::support), [3_interfaces/6_contracts::def::comparison](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::comparison)

**Definition (Data for a shared affine comparison).**
Let the true raw affine test have $m(A_0)=1$ and use the following data **at its entrance**.

$$
    M=\bigoplus_i M_i,\qquad
    D=d(A_0)^\perp\le M^*,\qquad Z=D/E
$$

for a transported subspace $E\le D$. A preceding comparison has returned exactly the maps satisfying $d\in E^\perp$ and has left the entire true $A_0$ available. Work on that group with its true reference, keeping the requirements already in force. The new affine action on $Z^*=E^\perp/d(A_0)$ is induced by the whole $h$. Its displacement at $h(a)$ is $d(a)+d(A_0)$. In the selector construction of [eliminate](../3_interfaces/4_products.md#3_interfaces/4_products::lem::eliminate), $E$ is the span of the tested supported functionals $D_+$. A direction or a quotient at a later step is always an actual subquotient for the group acting at that step. In generated mode take $E=0$.

At a fixed occurrence alignment we have the whole projected group on the top, decorated path and the actual local tuple from which its linear map is read. For common linear readings the tuple is the same for all the indicated siblings, and the sibling designation at a prescribed role is carried by the higher data. The use of a stationary whole permutation to read a quotient matrix is allowed.

At a scalar covector the coefficient has trivial linear part and its index carries the prescribed covector transport. The decorated kernels on the shared image are subnormal at top identity. The hypotheses also apply after actual restrictions. The higher and fixed-role groups have the retained presentations of [fixed](1_prefix.md#6_literal/1_prefix::def::fixed), with fine kernel over the compact coordinate, and with the true single and paired narrowings whenever needed.

For the affine operation use the appropriate case of [comparison](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::comparison) with [witness](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::witness). In the general compact case require [support](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::support) on the actual tested restrictions of $Z$ and their indicated subquotients. In generated mode only the first affine operation, with medium compact and fine second coordinate, is used. The affine operations here are on one fixed-role projection or the true top, never on the full shared group.

In **both** forms the whole $h$ used to define $A_0,B$ is determined on the envelope by the actual higher movement and the designated paths, as in [prefix](1_prefix.md#6_literal/1_prefix::def::prefix). A fixed extra anchor is taken higher throughout. Pending marks are outside this $h$. In a pure translation $m(B)=1$ on the raw family. In the second form we allow $m(B)\ne 1$ while $m(A_0)=1$, and the reduction can call [translation](1_prefix.md#6_literal/1_prefix::def::translation) in addition for the central discrepancy grades of [blind](1_prefix.md#6_literal/1_prefix::lem::blind). These latter calls are pure translations.

---

<a id="6_literal/2_affine::lem::fiber"></a>`lem::fiber` << [def::return](#6_literal/2_affine::def::return), [3_interfaces/1_model::def::reading](../3_interfaces/1_model.md#3_interfaces/1_model::def::reading)

**Lemma (Linear and affine evaluations on a fixed occurrence).**
On the currently attained affine fiber in [return](#6_literal/2_affine::def::return), write $\Lambda$ for the attained shared image, $G$ for its top and $U=\ker(\Lambda\to G)$. Thus $U$ is the image of the current true top kernel in $\Lambda$. Let $Y$ be a transported subspace of the current dual which is semisimple for $U$, with one orbit of rational types. Write $d_Y$ for the offset projected to $Y^*$ and $L_0$ for the common linear kernel in $U$ on that space as in [independent](#6_literal/2_affine::lem::independent). Put

$$
       Z_1=\big(d_Y(L_0)\big)^\perp\le Y,\qquad
       Z_1^*=Y^*/d_Y(L_0).
$$

The fixed evaluations on $Z_1^{N_i}$ are well defined through the actual occurrence alignment, the top, its decorated path and its local linear reading. Here $N_i$ consists of all elements of $U$ fixing the occurrence and its decorated path and acting trivially on the indicated local linear space. These data descend to the shared image since $m(A_0)=1$. The larger whole tuple used to read them can still depend on the lift. These evaluations are affine, their linear action is a subquotient of the supplied raw action on the relevant subgroup, and their simultaneous zero tests are equivalent to zero on $Z_1$.

**Proof.**

The isotypes of $Y^*$ have conjugate kernels because the entering homogeneous group permutes them transitively. Apply [independent](#6_literal/2_affine::lem::independent) to $U$ on $Y^*$. Removing $d_Y(L_0)$ amounts to removing the separate $W_\lambda$ using one joint subgroup. Each remaining nonzero isotype still has the same linear kernel. Its offset now vanishes on that kernel. Hence [evaluate](#6_literal/2_affine::lem::evaluate) applies on every $N_i$. Subnormality follows from the stated data, using images and intersections when passing to the current shared group.

For clarity put $Q_i=Z_1^{N_i}$ and let $\mathrm{ev}_i:Z_1^*\to Q_i^*$ be restriction. A lift $a$ carrying $i$ to $i'$ transports $Q_i$ to $Q_{i'}$ in the dual action, since it transports the corresponding kernels. Hence there is an induced affine map $\psi_a$ given by

$$
  \psi_a\big(\mathrm{ev}_i(v)\big)
     =\mathrm{ev}_{i'}\big(m_1(a)v+d_1(a)\big),
$$

where $m_1,d_1$ are the action and displacement on $Z_1^*$. Indeed $m_1(a)$ carries the annihilator of $Q_i$ to that of $Q_{i'}$.

If two lifts $a,b$ have the same required occurrence reading, the shared image of $ba^{-1}$ lies in $N_{i'}$. Its linear action is identity after this evaluation, and its evaluated offset is zero by [evaluate](#6_literal/2_affine::lem::evaluate). Thus $\psi_b=\psi_a$. These maps compose by the affine law on the lifts. Compute a generator map by any actual lift and subsequent evaluation, keeping the original projection in order to return all maps.

The $Q_i$ are subspaces of $Z_1$ invariant under the indicated position stabilizers. The quotient evaluations inherit the flags and subquotient maps by intersections and images. No exactness of modular fixed spaces is used. Since the fixed spaces span $Z_1$ by [span](#6_literal/2_affine::lem::span), a vector vanishes on $Z_1$ exactly when every one of these restrictions vanishes. $\blacksquare$

---

<a id="6_literal/2_affine::prop::affine_return"></a>`prop::affine_return` << [def::return](#6_literal/2_affine::def::return), [6_literal/1_prefix::def::prefix](1_prefix.md#6_literal/1_prefix::def::prefix), [6_literal/1_prefix::def::translation](1_prefix.md#6_literal/1_prefix::def::translation)

**Proposition (Full affine comparison after a projected test).**
Under [return](#6_literal/2_affine::def::return) there is a reduction of exact zero on the original test to the stipulated affine operations, fixed-address operations and strictly shorter comparisons. In the second form it also uses pure translations on central discrepancies at the same height. On each run at most $\dim Z$ successive grades are needed for the entering affine fiber. This bound counts the grades of that fiber alone. All returns are on the actual groups with their complete preimages.

**Proof.**

First verify the action on $Z^*$. The true shared kernel translates by $d(A_0)$. Conjugation by a true map transports this entire subspace. In the attained group $d$ takes values in $E^\perp$. Two lifts of the same $h$ have offsets differing by a vector of $d(A_0)$ and identical linear parts. This gives the claimed action on the true shared image. We use no action of the larger envelope on this quotient. Even in the pure selector case, where $d(B)\le E^\perp$, some elements of $B$ can have nonzero displacement modulo $d(A_0)$.

On a nonzero remaining fiber take one simple submodule of the dual for $U$, the kernel on the actual top in the current shared group. Take the span $Y$ of all its translates under the homogeneous group. The sum is semisimple for $U$ since each translate is simple, and its types form one orbit. Transfer it to the other side by one allowed cross-map when present. With no cross make the two choices independently. Compute the span by closure under generators. Composition series, isotypes and kernels are provided by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations).

Compare first on $Y^*$. For the trivial $U$-type remove $d(U)$ there. The induced action is through the true top, so one affine operation there suffices. For nontrivial types use [fiber](#6_literal/2_affine::lem::fiber). At each role alignment take its whole projection on the retained tuple. The evaluated affine maps descend to this projection, even though a particular tuple might contain more information than the linear part.

Compute the complete maps by the stipulated affine operation, using the actual witness cover. The successful maps form a legal table, since the evaluated maps transport, compose and invert. If several sibling requirements concern one common tuple, impose their maps together by [fixed](1_prefix.md#6_literal/1_prefix::def::fixed) on that tuple. Their positions move through the prescribed higher data at this role.

In the pure case the resulting tables are unchanged by $B$ at shared identity. To check this, multiply a tuple by a local element of the destination $B$-image. Both the old and new tuple are attained by true maps, by the single narrowing at this alignment. They agree on the top, on every decorated shared path being read and on the **raw linear** reading, since $m(B)=1$. Their true lifts can differ on other shared paths. Nevertheless [fiber](#6_literal/2_affine::lem::fiber) shows that their evaluated affine actions agree. The argument requires no vanishing statement for the offsets of $B$.

Thus in the pure case the invisible-table corollary [blind](1_prefix.md#6_literal/1_prefix::cor::blind) applies. In the second form the identical argument gives invisibility to $A_0$. Freeze the narrowed $A_i,B_i$ at this join. Use the central descent lemma [blind](1_prefix.md#6_literal/1_prefix::lem::blind) with $C_i=A_i$ and the genuine central translations. A restricted shared-identity group is still inside the one frozen for its current join. Both operations impose the evaluations at one common $h$ since sharing the higher data and paths gives that entire map even for envelope witnesses, so by [fiber](#6_literal/2_affine::lem::fiber) they suffice.

Apply [correct](#6_literal/2_affine::lem::correct) with the full preimage of $L_0$ on the current group, or with the preimage of $U$ on the trivial type. This finishes the entire affine grade, including its kernel. The completed point condition can be kept on the true reference with its own predecessor domain and the original raw observations.

Temporary tables used in solving that condition can be discarded. If $\mathcal W_{\rm old}$ denotes the direction before this grade, the new direction is

$$
  \mathcal W_{\rm new}=\ker(\mathcal W_{\rm old}\longrightarrow Y^*).
$$

After the attained point condition, the offset belongs to $\mathcal W_{\rm new}$ and the linear maps preserve it. This fiber has the same origin. Its dimension has dropped by $\dim Y>0$. Recompute the groups, submodule and surviving types for its next grade.

When the remaining fiber is zero we have exactly the maps preserving zero modulo $d(A_0)$. Use [correct](#6_literal/2_affine::lem::correct) once more with $r^{-1}(A_0)$ for the projection $r$ to the original reference in the attained group. This maps onto $A_0$ because the preceding test on $E$ kept all of $A_0$ and every subsequent grade factors through $h$. The translation image is precisely $d(A_0)$ since the raw action is read on the reference.

This last correction belongs to the whole original shared fiber and is separate from the isotype correction. The ultimate answer is the literal zero of the raw test. Return that condition and the actual lifted generators on the entering domains. Its intermediate affine point conditions are no longer needed. $\blacksquare$

---

<a id="6_literal/2_affine::rem::order"></a>`rem::order` << [def::return](#6_literal/2_affine::def::return), [3_interfaces/4_products::def::exterior](../3_interfaces/4_products.md#3_interfaces/4_products::def::exterior)

**Remark (Ordered conditions and projected witnesses).**
During [affine_return](#6_literal/2_affine::prop::affine_return) the only new ordered conditions needed on the true reference are the completed affine grades of its remaining fiber. Their directions are subquotients of $Z^*$ on their predecessor groups, by construction. Given the predecessor, each displacement and linear part is read from the raw slot actions and the specified shared movement. A test of an intermediate grade of a fiber can be complete while the remaining fiber is still open. It contributes its ordered condition and does not supply a completed private comparison for that fiber.

A product witnessing the earlier test on $E$ is still kept with all its original conditions and its exterior. These conditions remain when omitting an ordered grade on the designated reference. A real correction in the current group is carried out before projecting its private witnesses. The final literal equations replace all temporary structures of this call only upon return to its own entering domain.
