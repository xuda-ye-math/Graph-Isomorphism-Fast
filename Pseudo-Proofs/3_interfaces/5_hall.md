---
namespace: 3_interfaces/5_hall
imports:
  - 1_model.md
  - 2_records.md
  - 4_products.md
---

# Coprime reduction on actual readings

The Hall passage of [HJ](../references.md#references::ref::HJ) replaces physical positions by orbits of a group $A$ of order prime to $p$. Two facts connect this smaller action with the original comparison. An $A$-invariant translation in a measured $p$-group image has an actual centralizing lift in the chosen Sylow $p$-subgroup. Within this centralizer, the image of an orbit determines the action on every point of the orbit. In using these facts we take the shared kernel on the original system, since $A$ may move shared observations. The existence of a suitable scalar lift is a separate issue.

---

<a id="3_interfaces/5_hall::def::data"></a>`def::data` << [3_interfaces/1_model::def::system](1_model.md#3_interfaces/1_model::def::system), [3_interfaces/4_products::def::prezero](4_products.md#3_interfaces/4_products::def::prezero)

**Definition (Hall data at one call).**
On one homogeneous side use the literal top kernel $T$, a Sylow $p$-subgroup $\Pi$ of $T$, and a subgroup $A\le N_T(\Pi)$ of order prime to $p$. The arguments here use just these properties of the chosen group $A$. Write

$$
     C=C_\Pi(A),\qquad K_0=C\cap B ,
$$

where $B$ is the kernel of the whole current shared action in the literal envelope. Here $C$ denotes the centralizer inside $\Pi$. We refer to the compact coordinate in words. A pre-zero auxiliary representation may be used in place of the entering one when its entire required joint image has been preserved. Take all these groups on that one representation.

At a current translation the displacement $d:B\to M$ is additive. Its target is the sum of the original slot groups, with the induced linear transport, including the permutation of slots. We allow finite abelian $p$-groups in the lemmas on averaging. For an older completed marked family write $K_i$ for its true private kernel over all its independent attachments, taking coupled attachments as one block. The marked selector $F$ is a word transported through the top, so its value is fixed by $T$ although its attachments can move.

---

<a id="3_interfaces/5_hall::lem::fixed"></a>`lem::fixed`

**Lemma (A coprime fixed preimage).**
Let a finite $p'$-group $A$ act by automorphisms on a finite $p$-group $P$. If $N\triangleleft P$ is invariant, every $A$-fixed coset in $P/N$ contains an $A$-fixed element of $P$.

**Proof.**

Induct on $|N|$. The trivial kernel is immediate. Otherwise the elements of order dividing $p$ in $Z(N)$ form a nontrivial characteristic elementary abelian group $Z$. It is normal in $P$ and $A$-invariant. By induction modulo $Z$ choose an $A$-invariant coset $xZ$ in the desired fiber. In additive coordinates on $Z$ the action on this coset has the form

$$
       v\longmapsto a(v)+x^{-1}a(x),\qquad a\in A,
$$

where $x^{-1}a(x)$ is interpreted in $Z$. The barycenter of the orbit of zero, counted once per element of $A$, is a fixed point since affine maps preserve this average and $|A|$ is invertible on $Z$. It gives the required lift. $\blacksquare$

---

<a id="3_interfaces/5_hall::lem::centralize"></a>`lem::centralize` << [def::data](#3_interfaces/5_hall::def::data), [3_interfaces/4_products::def::prezero](4_products.md#3_interfaces/4_products::def::prezero)

**Lemma (The full invariant image).**
Let $N$ be $B$ or a whole private kernel $K_i$ normal in $T$ and preserved by $A$. Let $d_N$ be its translation homomorphism into a finite abelian $p$-group, equivariant for conjugation by $A$. Then

$$
          d_N(C\cap N)=d_N(N)^A .
$$

For the current translation this gives $d(K_0)=d(B)^A$. If the $A$-action is trivial on the measured image, this equals $d(B)$.

**Proof.**

The homomorphism on the current kernel is equivariant because conjugating a translation by an affine transport takes its vector to the linear image. The same calculation uses the complete pre-zero comparison at a marked attachment, with the entire transported family of selected slots retained.

The subgroup $P=\Pi\cap N$ is Sylow in $N$. Indeed $[N:P]=[N\Pi:\Pi]$ is prime to $p$. Its image is all of $d_N(N)$ since the latter is a $p$-group and the index of the image divides $[N:P]$. Apply [fixed](#3_interfaces/5_hall::lem::fixed) to $P$ and the kernel of the restricted homomorphism. Every invariant vector therefore comes from $C_P(A)=C\cap N$. The other inclusion follows from equivariance.

For a direct product of independent attachments the Sylow group in $N$ is the product of its projections, since orders multiply and each projected group is a $p$-group. When the measured output is also the direct product of the independent images, evaluation of a fixed vector at one attachment $a$ of an $A$-orbit identifies its choices with the vectors fixed by $A_a$ in the actual image there. The other coordinates on this orbit are the transported values. Choose independently on distinct orbits. For a coupled collection carry out the same proof on the joint $N$, with no claim of a direct product inside that collection. $\blacksquare$

---

<a id="3_interfaces/5_hall::lem::average"></a>`lem::average`

**Lemma (An affine average from generators).**
Let a finite group $Y$ generated by $S$ act on a finite abelian group $M$ by affine maps $v\mapsto m(y)v+d(y)$, with $\gcd(|Y|,|M|)=1$. The average of the translates of zero is the unique affine fixed point in

$$
                   L=\sum_{s\in S}(m(s)-1)M.
$$

It can be found by linear equations for a vector space, or by linear congruences in cyclic coordinates.

**Proof.**
The average $u$ is fixed by permutation of its summands, with multiplication by $|Y|$ invertible. For all $y$ we have $(m(y)-1)M\le L$, since $m(yz)-1=(m(y)-1)m(z)+(m(z)-1)$ and inversion keeps the difference image. Thus $d(y)=(1-m(y))u\in L$ and averaging gives $u\in L$.

The linear average of the $m(y)$ is identity on the linear fixed subgroup and zero on each summand of $L$. The difference of two affine fixed points in $L$ therefore vanishes. Impose $m(s)u+d(s)=u$ on each generator and express $u$ as a sum of the indicated differences. No list of translates is needed. $\blacksquare$

---

<a id="3_interfaces/5_hall::lem::origins"></a>`lem::origins` << [def::data](#3_interfaces/5_hall::def::data), [3_interfaces/4_products::def::prezero](4_products.md#3_interfaces/4_products::def::prezero), [3_interfaces/4_products::def::child](4_products.md#3_interfaces/4_products::def::child)

**Lemma (Origins for completed marked tests).**
For a completed marked type use its whole transported collection before imposing that selector's zeros. Its exterior has already passed the projected test for each eligible $F$. Assume the private kernel $K_i$ on the collection is normal in $T$ and acts by translations on this output. Put $U_F=d_F(K_i)$ in the full selected space, including all its coupled slots. Suppose the sets of slots, their linear actions and the private collection are transported.

1. If the old characteristic is $p$, choose an $A$-fixed affine origin with projection in $U_F$ on every selected family. Every genuine parent transport $g$ conjugating the source $A$ to the target $A$ has displacement in $d_{gF}(C\cap K_i)$ at the destination in these coordinates. Left multiplication by a single element of $C\cap K_i$ clears the whole displacement for that selector.
2. If the old characteristic is different from $p$, choose a $\Pi$-fixed affine origin with projection in $U_F$ on every selected family. All $C$-maps pass the rebased zero tests. For an assignment already recognized on the pre-zero system, agreement on the actual operands of all those tests with genuine $C$-maps suffices to recover the original projected tests. No ratio over this old characteristic is required.

**Proof.**

1. **Same characteristic.**
   Use the full old affine output on the transported pre-zero family and average the orbit of zero under $A$ there. With $\cdot$ denoting the affine action, put

   $$
      o=|A|^{-1}\sum_{a\in A}a\cdot 0,\qquad
      o_F=\pi_{J_F}o .
   $$

   By [average](#3_interfaces/5_hall::lem::average) the origin is fixed by $A$ and determined by generator equations on the difference subgroup. Each $F$ is fixed as a selector. At $F$ the projection of each translate of zero lies in $U_F$ by [eliminate](4_products.md#3_interfaces/4_products::lem::eliminate). The projected average $o_F$ therefore lies there, even when different selected lists overlap. This does not require an element of $K_i$ producing all the corrections for different $F$ simultaneously.

   For a genuine transport $g$ to another attachment or label, write the new displacement as

   $$
       d_F^o(g)=m_F(g)o_F+d_F(g)-o_{gF}.
   $$

   It is in $U_{gF}$ by the projected condition and transport of the directions. Both endpoint origins are fixed by $A$. The displacements of $a$ and $g^{-1}ag$ vanish for $a\in A$, so

   $$
      m_{gF}(a)d_F^o(g)=d_F^o(ag)=d_F^o\big(g(g^{-1}ag)\big)=d_F^o(g).
   $$

   Hence [centralize](#3_interfaces/5_hall::lem::centralize) supplies one element of $C\cap K_i$ with translation $-d_F^o(g)$ there. Changing origin does not change the translation homomorphism on $K_i$. Multiply on the left by this genuine element, which fixes everything outside the collection.

2. **Opposite characteristic.**
   The current $\Pi\le T$ fixes each old selector as a top word. Average its affine translates of zero on the old output. The same projection argument gives a $\Pi$-fixed origin in the required direction at every $F$, since $|\Pi|$ is now invertible. Only $\Pi$ is used, even if a larger Sylow subgroup is available over a top $p$-core. Every genuine $C$-map fixes the resulting affine origin.

   For a recognized pre-zero map, its rebased equality at one actual slot follows when all operands for that equality agree jointly with one such map. Include the full destination and the real stationary or linear reading wherever needed. The equality holds for every slot, so the whole rebased vector is zero.

   In the old coordinates the displacement belongs to the whole target direction because the origin vectors belong to those directions and the recognized pre-zero map transports them. Now use [eliminate](4_products.md#3_interfaces/4_products::lem::eliminate). The probes concern genuine $C$-agreements. This does not assert that the chosen opposite-characteristic origin is invariant under other transports. $\blacksquare$

---

<a id="3_interfaces/5_hall::lem::pairs"></a>`lem::pairs`

**Lemma (The ordered-pair closure of a $p$-group).**
For a finite $p$-group $P$ acting on a finite set $\Omega$, the group of all permutations preserving every $P$-orbit in $\Omega^2$ individually is a $p$-group. If $P$ is Sylow in a permutation group $T$ on that set, its ordered-pair orbit preserver inside $T$ equals $P$.

**Proof.**

Pass to the faithful image. If that image is trivial, the diagonal pairs force the identity. Otherwise choose a central element $z$ of order $p$. Its graph is a union of ordered-pair orbits, so each preserver commutes with $z$. It induces a permutation on the orbits of $\langle z\rangle$ preserving all the induced ordered-pair orbits of $P$. Indeed one can lift a pair of orbit names to a pair of points and then project the witnessing $P$-move.

There are strictly fewer orbit names than points. By induction this image is a $p$-group. Its kernel embeds in the product of the centralizers of the individual $p$-cycles in their symmetric groups, hence in a product of cyclic groups of order $p$. The singleton orbits contribute no kernel factor. The final assertion follows by containment of $P$ and its Sylow property. $\blacksquare$

---

<a id="3_interfaces/5_hall::lem::decode"></a>`lem::decode` << [def::data](#3_interfaces/5_hall::def::data), [3_interfaces/2_records::def::packet](2_records.md#3_interfaces/2_records::def::packet), [3_interfaces/1_model::def::reading](1_model.md#3_interfaces/1_model::def::reading)

**Lemma (Simultaneous orbit readings).**
Use the actual diagonal $A$-orbits of the specified bare records. For a pair the record is $A(t,u)=\{(at,au):a\in A\}$. Keeping only $(At,Au)$ could forget an incidence. Include children tagged by their actual parents, and any reference needed to determine the indicated map at a fixed attachment.

1. A genuine $C$-move on an $A$-orbit is uniquely determined as a point map there by its destination orbit. For a whole alphabet over a parent $t$ the quotient alphabet consists of the $A_t$-orbits at that parent. The invariant coefficient over a slot orbit is its $A_t$-fixed part at a representative.
2. A bijection of the orbit names whose individual moves agree with genuine $C$-moves has a unique lift of that kind on each orbit. Simultaneous agreement on any prescribed packet gives this same lift on all its operands, including the required whole maps. Suppose that the lift has been recognized in $T$ on the original system. On one faithful $T$-domain require for every ordered pair that a single $C$-move realize both images compatibly with the pair record. This move may depend on the pair. Then the lift lies in $C$. Requiring shared identity then gives $K_0$.
3. Let $Y$ normalize $A$. At a fixed joint orbit $At$, the action of $Y_{At}$ on the corresponding quotient readings is a section of the action of $(AY)_t$ on the original readings. The number of possible destinations of $At$ under $Y$ is at most $|Yt|$.

**Proof.**

1. **Orbit lift.**
   If $cAt=c'At$ for $c,c'\in C$, the ratio $c^{-1}c'$ lies in the $p$-group $C$ and preserves $At$ setwise. Their ratio centralizes a transitive $A$-action there. A centralizing permutation fixing one point fixes all its translates. The resulting centralizer action is semiregular, and its $p$-subgroup has order dividing this orbit size, prime to $p$. Thus the ratio is identity on the entire orbit.

   An orbit of parent-child pairs above $At$ has a representative $(t,y)$. Two such representatives agree in the quotient exactly when their second entries differ by $A_t$. This proves the alphabet assertion. For the invariant summand transport a vector fixed by $A_t$ to every other member of the slot orbit. The stabilizer condition is exactly what makes it independent of the transport.

2. **Joint tests.**
   The unique point maps from part 1 combine to a bijection commuting with $A$. A genuine simultaneous representative on a packet restricts to this same map on all the individual orbits. For a whole alphabet, use each parent-tagged child as well. Its orbit determines its point transport at the specified parent. This reconstructs the entire actual alphabet map.

   A pair representative on an indicated pair therefore gives a genuine $\Pi$-move on its original ordered pair. Once original membership in $T$ is known, [pairs](#3_interfaces/5_hall::lem::pairs) gives membership in $\Pi$, hence in $C$ by centralization. This last inference requires the original recognition first, including all private conditions on the corresponding exterior. Shared identity is tested on the real lifted observations, before passing to a quotient of groups.

3. **Section at a representative.**
   The group $AY$ induces the same quotient action as $Y$. Work in $(AY)_{At}=A Y_{At}$. Correct any element by a single left factor in $A$ carrying its image of the joint representative back to that representative. This does not affect the quotient action, so the representative stabilizer still maps onto the orbit stabilizer modulo $A$.

   Its action on the quotient alphabet is induced from the original one. The same is true for its invariant coefficient. Thus the joint quotient action factors through the original joint action at $t$. Use full preimages of quotient stabilizers for further restrictions downstairs. Successive stabilizers of actual readings can be used to bound the original joint action. The destination count follows directly by projection of one orbit. $\blacksquare$
