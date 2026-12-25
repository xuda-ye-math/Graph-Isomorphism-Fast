---
namespace: 10_horizontal/2_letters
imports:
  - ../9_flags/10_type.md
  - ../9_flags/19_lifts.md
  - ../9_flags/1_interval.md
  - 1_obstruction.md
---

# Actual placements and a single simple quotient

The fixed-interval argument of [HJ](../references.md#references::ref::HJ) needs a free presentation of part of a coefficient system. A generator, called an actual letter, specifies both a value at a chosen rank and a coset which transports it to its place of evaluation. Applying the scalar of any representative to the two designated basis lists gives the same ordered endpoints.

On a simple quotient the endpoints alone suffice for the placement. We show how generators of the ordinary relations lift to the actual kernel, including the additional relations caused by different cosets with the same endpoints. The coefficient systems and all their ranks refer to one relative source.

---

<a id="10_horizontal/2_letters::def::pure_interval"></a>`def::pure_interval` << [9_flags/1_interval::def::chains](../9_flags/1_interval.md#9_flags/1_interval::def::chains), [9_flags/19_lifts::def::source](../9_flags/19_lifts.md#9_flags/19_lifts::def::source), [9_flags/10_type::def::field_type](../9_flags/10_type.md#9_flags/10_type::def::field_type)

**Definition (Stability inside a pure interval).**
Use a relative source $P=\mathcal Y(H,B_0)$ over $E=\mathbb F_q$ with scalar map $\pi$ on $H$, and write $k=\mathbb F_p$. A frame denoted by $X$ at $x$ is its variable part in the paired complement of $B_0$.

Thus ranks are relative and $S_X$ here means the complementary scalar off $B_0+X$. Write $\mathrm{SL}(X)$ for the scalar **on** $X$, acting trivially elsewhere. In restrictions such as $H[X]$ we include the fixed $B_0$ in the frame. Work through a finite upper cutoff with at least $n_*+4$ exterior axes.

1. A system $F$ consists of finite abelian $p$-groups with covariant incidences and an $H$-action by transport commuting with all incidences. At $x$ let $\Gamma_x=N_H(A_x)$, the stabilizer of the vertex by [retention](../9_flags/19_lifts.md#9_flags/19_lifts::thm::retention). Require $A_x$ to act trivially on $F(x)$. From a given rank $b_0$ on, require pure degree at most $d$ on the preimage of $\mathrm{SL}(X)$ inside $\Gamma_x$. This preimage covers $\mathrm{SL}(X)$.
2. For $z\le x$, an element $v\in F(x)$ is stable at $z$ if for every $y\ge x$ in the range, including $x$ itself, its image is fixed by $A_z\cap\Gamma_y$. A value transported from $F(z)$ has this property since $A_z$ acts trivially at $z$. Stability is useful also when $v$ has no specified preimage in $F(z)$.

---

<a id="10_horizontal/2_letters::def::letter"></a>`def::letter` << [def::pure_interval](#10_horizontal/2_letters::def::pure_interval)

**Definition (Letters from one anchor rank).**
Fix an anchor rank $B\ge b_0$. Use a finite index family $\alpha=(x,z,v)$ with $z\le x$, $\operatorname{rk}x=B$, $\operatorname{rk}z\le s_0\le B$, and $v\in F(x)$ stable at $z$. Treat the indices as fixed, including when two have identical values. For each index choose dual ordered bases of the paired frame $Z$ of $z$.

1. An actual letter at a vertex $y$ of rank at least $B$ is an index $\alpha$ and a left coset $hA_z$ with $h\in H$ and $hz\le y$. Its lower vertex is $hz$. The representative need not initially send $x$ below $y$. Its ordinary endpoints are the two ordered basis lists mapped by $\pi(h)$, equivalently a paired embedding of $Z$ into $Y$.
2. For a paired frame $U$, let $L_{\mathrm{free}}(U)$ be the free $k$-space on the indices and all their paired embeddings of the corresponding $Z$ into $U$. These are ordinary letters at $U$. Paired embeddings preserve all primal-dual pairings. In particular the images of the basis lists remain dual to one another.

---

<a id="10_horizontal/2_letters::lem::evaluation"></a>`lem::evaluation` << [def::letter](#10_horizontal/2_letters::def::letter)

**Lemma (Evaluation of an actual letter).**
For an actual letter at $y$ choose a representative $h$ with $hx\le y$. Its value in $F(y)$ is

$$
         \operatorname{ev}_y(\alpha,hA_z)=F(hx\le y)(hv).
$$

1. Such a representative exists and the value is independent of the choice. The values commute with all further incidences and with left transport of cosets by $H$.
2. Every ordinary letter at $Y$ has an actual letter at $y$ giving those ordered endpoints.
3. For any sum of actual letters at $x'$ of rank at least $B$, if all their lower vertices are below $z'\le x'$, the evaluated sum is stable at $z'$.

**Proof.**

1. **Choice and independence.** Put $u=hz$. Above $u$ and below $y$ take an intermediate vertex of rank $B$. The terminal $A_u=hA_z h^{-1}$ acts transitively on all vertices of rank $B$ above $u$ by [retention](../9_flags/19_lifts.md#9_flags/19_lifts::thm::retention). Left adjustment by $A_u$ keeps the coset and brings $hx$ below $y$.

   For two such representatives put $b=h_2h_1^{-1}\in A_u$. By intermediate-vertex transitivity in part 4 of [retention](../9_flags/19_lifts.md#9_flags/19_lifts::thm::retention), choose $c\in A_u\cap\Gamma_y$ matching $h_1x$ to $h_2x$. Then $c^{-1}b\in A_u\cap\Gamma_{h_1x}$ fixes $h_1v$ by stability, so $h_2v=ch_1v$. Apply stability once more at $y$ to get

   $$
    F(h_2x\le y)(h_2v)
       =c\,F(h_1x\le y)(h_1v)=F(h_1x\le y)(h_1v).
   $$

   Incidence uses the same representative at a larger vertex. Transport uses the left-translated representative, with the original index unchanged.

2. **Realizing prescribed lists.** Extend the paired embedding to a scalar in the complement of $B_0$ by extending paired bases and correcting the determinant on a spare axis. Lift it in $H$. At the resulting endpoint frame choose a lower vertex of $y$ by [retention](../9_flags/19_lifts.md#9_flags/19_lifts::thm::retention). The kernel of the host restricted at that frame conjugates the transported lower terminal to the chosen one. This does not change either ordered list.

3. **Stability of a sum.** At every $y\ge x'$, an element of $A_{z'}\cap\Gamma_y$ belongs to the terminal at each of the lower vertices. It therefore fixes each coset by left multiplication. The assertion follows by part 1. $\blacksquare$

---

<a id="10_horizontal/2_letters::def::simple_test"></a>`def::simple_test` << [def::letter](#10_horizontal/2_letters::def::letter)

**Definition (Test at a higher rank).**
Let $P_F(y)\le F(y)$ be generated by all actual letter values at $y$ of rank at least $B$, and set $P_F(y)=0$ at smaller ranks. It is a transported subsystem by [evaluation](#10_horizontal/2_letters::lem::evaluation). Choose a rank $r>B$ in range and a vertex $y_*$ of that rank where $P_F(y_*)\ne0$.

Take a simple nonzero $\Gamma_{y_*}$-quotient $q_*:P_F(y_*)\to Q_*$. At every vertex $y$ of rank $r$ use the transported kernel and write $q_y:P_F(y)\to Q_y$ for the quotient. For $w$ of rank between $B$ and $r$ choose a vertex $y\ge w$ of rank $r$. Its test is

$$
          P_F(w)\xrightarrow{\,P_F(w\le y)\,}P_F(y)
                          \xrightarrow{\,q_y\,}Q_y .
$$

We compare the kernels of these tests without choosing identifications between all their targets.

---

<a id="10_horizontal/2_letters::lem::tested"></a>`lem::tested` << [def::simple_test](#10_horizontal/2_letters::def::simple_test)

**Lemma (Testing only ordinary endpoints).**

1. The kernel $K(w)$ of the test at $w$ is independent of the upper choice. The kernels form a transported subsystem on $[B,r]$, and the quotient system $P_F(w)/K(w)$ has injective incidences there.
2. The simple $Q_y$ is elementary and the scalar kernel of $\Gamma_y$ acts trivially. On $\mathrm{SL}(Y)$ this quotient is semisimple of pure degree at most $d$. The test at $y$ on letter values descends to an $\mathrm{SL}(Y)$-equivariant map

   $$
   e_y:L_{\mathrm{free}}(Y)\longrightarrow Q_y .
   $$

3. Fix $a_0$ with $B\le a_0<r$. For any paired $U$ of rank at most $a_0$ put

   $$
   K_{\mathrm{free}}(U)=\ker\left(
     L_{\mathrm{free}}(U)\xrightarrow{\iota_*}L_{\mathrm{free}}(Y_*)
                           \xrightarrow{e_{y_*}}Q_*
   \right)
   $$

   using any paired embedding $\iota:U\to Y_*$. The kernel is independent of $\iota$. On $[B,a_0]$ the system $P_F/K$ is naturally the pullback, by forgetting the decoration, of $L_{\mathrm{free}}/K_{\mathrm{free}}$.

**Proof.**

1. **Genuine test kernels.** At a fixed rank the host is transitive by scalar motion of the ordinary frames followed by the kernel orbit on terminals at a fixed frame.<sup>[retention](../9_flags/19_lifts.md#9_flags/19_lifts::thm::retention)</sup> Thus transporting the invariant kernel of $q_*$ is well defined. Above $w$ the possible test vertices are transitive under $A_w$ by the same retention theorem, and this group fixes $P_F(w)$ pointwise. Hence all choices give the same kernel. For comparable $w\le w'$ choose one test vertex above $w'$ for both. Then $K(w)$ is exactly the inverse image of $K(w')$. Transport gives the same statement on the entire orbit.

2. **Forgetting the decorations in the test.** A simple nonzero quotient of a finite abelian $p$-group with operator action is killed by $p$, since its subgroup killed by $p$ is nonzero and invariant. The normal $p$-kernel acts trivially by [type_rules](../9_flags/10_type.md#9_flags/10_type::lem::type_rules). The supported scalar $\mathrm{SL}(Y)$ is normal in the scalar image, the setwise frame stabilizer. Translating any simple submodule for this normal subgroup gives a sum of simple submodules spanning $Q_y$ by simplicity for the whole group. The pure degree bound follows because $Q_y$ is a subquotient of $F(y)$.

   Take two actual letters of the same index at $y$ with cosets $h_1A_z,h_2A_z$ and the same ordered endpoints. Then $\pi(h_2^{-1}h_1)$ fixes both lists of $Z$ pointwise, so choose $a\in A_z$ with this scalar. Now

   $$
          g_0=h_2 a h_1^{-1}\in\ker\pi,\qquad
          g_0 h_1 A_z=h_2 A_z,\qquad g_0 h_1 z=h_2z=:u .
   $$

   The element $g_0$ need not fix the receiving vertex $y$.

   Both $g_0y$ and $y$ have frame $Y$ and lie above $u$. Correct $g_0y$ to $y$ by a kernel element of $A_u[Y]$ using [retention](../9_flags/19_lifts.md#9_flags/19_lifts::thm::retention) in the lower host. This correction fixes the second coset since $A_u=h_2A_zh_2^{-1}$. Thus an element of $\Gamma_y\cap\ker\pi$ takes the first letter to the second. It is invisible in $Q_y$. All ordinary letters occur by [evaluation](#10_horizontal/2_letters::lem::evaluation), so the descended linear map exists, and the full normalizer lifts of $\mathrm{SL}(Y)$ give its equivariance.

3. **The same diagram.** Any two embeddings of $U$ into $Y_*$ differ by an element of $\mathrm{SL}(Y_*)$, using the spare axis. Part 2 gives independence of the kernel. For $w$ of frame $W$ choose a test vertex $y\ge w$ then transport that vertex to $y_*$. This induces a paired embedding of $W$ into $Y_*$.

   A sum of actual letters at $w$ maps to zero precisely when its ordinary endpoint sum, with coefficients reduced modulo $p$, belongs to $K_{\mathrm{free}}(W)$. Thus the map sending an actual letter to its ordinary letter induces

   $$
      P_F(w)/K(w)\ \simeq\ L_{\mathrm{free}}(W)/K_{\mathrm{free}}(W).
   $$

   Well-definedness and injectivity both follow from the zero-test criterion for sums, and surjectivity follows by [evaluation](#10_horizontal/2_letters::lem::evaluation). The map commutes with incidences by unchanged ordinary endpoints and part 1. $\blacksquare$

---

<a id="10_horizontal/2_letters::lem::regeneration"></a>`lem::regeneration` << [def::simple_test](#10_horizontal/2_letters::def::simple_test), [def::pure_interval](#10_horizontal/2_letters::def::pure_interval)

**Lemma (Generating the actual kernel).**
Suppose $s_0\le T_0$, $T_0+1\le B\le a_0<r$. Assume $K_{\mathrm{free}}(U)$ for each rank through $a_0$ is generated by the images of these same ordinary kernels on subframes of $U$ of ranks at most $T_0$. Then on $[B,a_0]$ the actual $K$ of [tested](#10_horizontal/2_letters::lem::tested) is generated by incidence from actual elements $v\in K(x)$ at rank $B$ stable at some $z\le x$ of rank at most $T_0+1$. This stability holds in the entire original range of $F$.

**Proof.**

1. **Lifting the ordinary relations.** Fix $w$ in the working interval. Express an element of $K(w)$ as an integral sum of actual letters. Its ordinary sum reduced modulo $p$ lies in $K_{\mathrm{free}}(W)$ by [tested](#10_horizontal/2_letters::lem::tested). Split that relation over paired subframes $U\le W$ of rank at most $T_0$. Lift each ordinary letter in those relations to an actual letter at $w$ using [evaluation](#10_horizontal/2_letters::lem::evaluation), and lift the coefficients to integers.

   After subtracting the lifted sums in the free integral group on actual letters, the error is generated by $p$ multiples and by differences of letters having identical index and ordered endpoints. Indeed one can first gather all coefficients over each ordinary letter at a single chosen lift and then use its zero residue. Each error generator has zero test and is supported in the ordinary endpoint frame of rank at most $s_0$. We have thus reduced to evaluated sums of test zero whose ordinary lower frames all lie in a common $U$ of rank at most $T_0$.

2. **A common decorated support.** For each term extend its actual lower vertex to a vertex $u_i$ over $U$ below $w$. By [retention](../9_flags/19_lifts.md#9_flags/19_lifts::thm::retention) these $u_i$ belong to the relative source with host $H[U]$ over $U$, and $w$ is an upper vertex in it. Choose a common base vertex among the $u_i$. From each $u_i$ take a path to this base by [base_path](1_obstruction.md#10_horizontal/1_obstruction::lem::base_path), keeping the whole path below $w$. Consecutive base vertices have a common upper vertex below $w$ of rank at most $T_0+1$.

   For the $i$-th term and **each** base vertex of its path, choose a lower vertex in the original source at its exact old endpoint frame, below that base vertex. Reverse retention gives these vertices. Use the original lower vertex at the first step. Transport the original coset by a kernel element at the endpoint frame matching that lower vertex to the new one. This preserves the ordered endpoints, and we use the original coset itself at the start.

   For the resulting path of letters $\lambda_{i,0},\dots,\lambda_{i,l_i}$ use the identity

   $$
          \lambda_{i,0}
             =\sum_{j=0}^{l_i-1}(\lambda_{i,j}-\lambda_{i,j+1})
                +\lambda_{i,l_i} .
   $$

   Each consecutive difference has zero test by equality of endpoints. Its two lower vertices have a common decorated upper of rank at most $T_0+1$ below $w$. The final letters together with the original integer coefficients give one sum with zero test, and all their lower vertices lie below the chosen common base. Keeping the differences is essential since equal endpoints only identify the test values.

3. **Anchoring.** For each of these new sums take a common decorated upper $z$ of the lower vertices as just obtained and an intermediate $x$ of rank $B$ between $z$ and $w$. Evaluate the same actual letters at $x$. Their sum is stable at $z$ throughout the original range by [evaluation](#10_horizontal/2_letters::lem::evaluation). It belongs to $K(x)$ because its image at $w$ has zero test and the quotient incidences are injective. These incidences give the original kernel element on summing. The opposite inclusion follows from the subsystem property on the working interval. $\blacksquare$
