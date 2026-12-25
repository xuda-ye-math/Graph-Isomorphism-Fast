---
namespace: 2_alternating/10_decoding
imports:
  - 1_ports.md
  - 2_encodings.md
  - 4_palette.md
  - 9_scalar.md
---

# Recovering a permutation in the sparse case

The sparse argument of [HJ](../references.md#references::ref::HJ) reconstructs an alphabet bijection from the images of a short list of columns<sup>[columns](9_scalar.md#2_alternating/9_scalar::def::columns)</sup>. The sampled columns need not distinguish the rows directly. They first give profiles whose classes consist of mutually close columns. The majority bits in these classes then identify almost all rows. These named rows in turn determine enough actual column images to distinguish every row.

The source list can be chosen by deterministic search without requiring the target to choose the same list. We try every possible ordered image of the chosen source list, including all its operand coincidences.

---

<a id="2_alternating/10_decoding::def::profile"></a>`def::profile` << [2_alternating/9_scalar::def::thresholds](9_scalar.md#2_alternating/9_scalar::def::thresholds)

**Definition (Column profiles).**
An initial ordered list of columns partitions the rows by their bit vectors, which serve as cell names. For an ordered block $R$ of $\ell$ further columns, with repetitions allowed, define

$$
       w_R(i)=\prod_{a=1}^\ell Z_i(R_a),\qquad
       P_R(T,c)=\sum_{i\in T} A_i(c) w_R(i)
$$

for each row cell $T$ and column $c$. A column's profile is the vector of these rational numbers indexed by block number and cell name, using all chosen blocks. Thus the profile of a single column uses sums over whole cells, which can be read before knowing the individual row images. Columns $c,d$ are far if their Hamming distance across rows is at least $v n_0^{-r_0/16}$.

---

<a id="2_alternating/10_decoding::lem::sample"></a>`lem::sample` << [def::profile](#2_alternating/10_decoding::def::profile), [2_alternating/9_scalar::def::thresholds](9_scalar.md#2_alternating/9_scalar::def::thresholds)

**Lemma (Choosing the source columns).**
In the sparse case one can choose an initial list of $\lceil h_0/x\rceil$ columns and $\lceil8/r_0\rceil$ further blocks such that no two far columns have the same profile. Given the column and quartet tables, deterministic choice on the source takes polynomial time in $q$. The total list length is $O(k_q/x)$ and there are at most $2^{O(k_q^2/x)}$ target image trials.

**Proof.**

1. **Initial refinement.**
   Start with all heavy quartets. Keep a quartet $(i,j,k,l)$ if $i,j$ still share a cell and $k,l$ still share a cell. A uniform new column separates $i,j$ with probability at least $\beta$ by [quartets](9_scalar.md#2_alternating/9_scalar::lem::quartets). Inspect all actual columns and choose one minimizing the number still kept. This number decreases by a factor at most $1-\beta$.
   Starting with at most $v^2 n_0^{a_0}$ quartets, after $\lceil h_0/x\rceil$ steps we have at most

   $$
           v^2 n_0^{a_0}(1-\beta)^{\lceil h_0/x\rceil}
                  \le v^2 n_0^{-7r_0/8}
   $$

   since $1-\beta\le2^{-\beta}$. Freeze the resulting cells.

2. **Testing two far columns.**
   For the estimate choose the $\ell$ entries of a block $R$ independently and uniformly. Fix far columns $c,d$ and set $f_i=A_i(c)-A_i(d)$. Equality of their profiles on this block would imply

   $$
     \begin{aligned}
         0&=\sum_T\Big(\sum_{i\in T}f_iw_R(i)\Big)^2=D_R+V_R,\\
       D_R&=\sum_i f_i^2 w_R(i)^2,\\
       V_R&=\sum_T\sum_{\substack{i,j\in T\\ i\ne j}}
                      f_i f_j w_R(i)w_R(j).
     \end{aligned}
   $$

   The deterministic entry bound of [moments](9_scalar.md#2_alternating/9_scalar::lem::moments) gives

   $$
         D_R\ge v n_0^{-r_0/16} b^{-2\ell}\ge v n_0^{-3r_0/32}.
   $$

   Indeed $2\ell\log b\le r_0 h_0/(64x)+2\log b\le r_0 h_0/32$ by the formula for $\zeta$ and [sizes](1_ports.md#2_alternating/1_ports::lem::sizes).

   In $\mathbb E V_R^2$ the two ordered pairs may share an index, but the positions within each ordered pair differ. For the resulting quartet the column choices are independent over the block, so

   $$
      \mathbb E\,[w_R(i)w_R(j)w_R(k)w_R(l)]
          =\left(\mathbb E_{\omega\in\mathcal C}
                   [Z_i(\omega)Z_j(\omega)Z_k(\omega)Z_l(\omega)]\right)^\ell .
   $$

   This term is multiplied by $f_i f_j f_k f_l$, of absolute value at most one. Heavy quartets that occur in this sum were kept by the first step. All other terms have absolute expectation at most $\tau^\ell\le n_0^{-4}$. Consequently

   $$
       \mathbb E V_R^2\le v^2 n_0^{-7r_0/8}+v^4 n_0^{-4}.
   $$

   Equality of profiles forces $V_R=-D_R$. Thus the indicator of equality is bounded pointwise by $V_R^2/(v^2 n_0^{-3r_0/16})$. The expectation of this bound satisfies

   $$
       \frac{\mathbb E V_R^2}{v^2 n_0^{-3r_0/16}}
            \le n_0^{-11r_0/16}+v^2 n_0^{-4+3r_0/16}
            \le n_0^{-r_0/2}.
   $$

   The final inequality uses $v^2\le n_0$ and $r_0 h_0$ tending to infinity.

3. **Deterministic blocks.**
   Let $F$ consist of the far pairs whose profiles still agree. Choose the next block by minimizing successively the conditional expectations of

   $$
             U(R)=\sum_{(c,d)\in F} V_R(c,d)^2.
   $$

   With the first $s$ columns of $R$ fixed, a quartet in the expansion of each squared term contributes its known coefficient $f_i f_j f_k f_l$ times

   $$
       \prod_{a=1}^s[Z_i(R_a)Z_j(R_a)Z_k(R_a)Z_l(R_a)]
                   \cdot(\mathbb E Z_i Z_j Z_k Z_l)^{\ell-s}.
   $$

   Use one for the last factor when $s=\ell$. For the next column scan $\mathcal C$ and take a minimum of this conditional mean of $U$. By averaging the value never increases. Thus $U(R)\le\mathbb E U(R)$ for the chosen block. The indicator bounds have a common denominator, so at most $|F|n_0^{-r_0/2}$ pairs remain. Recompute $F$ from the actual profiles. Initially $|F|\le n_0^2$ and after $\lceil8/r_0\rceil$ blocks fewer than one pair remains.

4. **Length and search.**
   The total number of columns used is at most

   $$
      h_0/x+1+(8/r_0+1)(\zeta h_0+1)=O(h_0/x).
   $$

   Here $1/r_0=2^{O(x^4)}=o(h_0/x)$ and $\zeta/r_0\le1/x$. For the conditional expectations there are at most $v^4$ pairs of columns and $v^4$ quartets per pair. A common denominator after $s$ choices is $v^{4\ell}|\mathcal C|^{\ell-s}$. This, all intermediate numerators and the profile entries use $O((\ell+1)\log v)$ bits.
   The test for being far uses the integer denominator of $r_0/16$, of size $2^{O(x^4)}$, and integer powers of the Hamming distance and $v$. The scans and exact arithmetic therefore take polynomial time in $q$. Each column has at most two genuine operands. Trying their ordered images costs at most $|\mathcal C|^{O(h_0/x)}=2^{O(k_q^2/x)}$ trials. $\blacksquare$

---

<a id="2_alternating/10_decoding::prop::decode"></a>`prop::decode` << [def::profile](#2_alternating/10_decoding::def::profile), [2_alternating/4_palette::def::local](4_palette.md#2_alternating/4_palette::def::local)

**Proposition (Deterministic recovery of sparse tables).**
In the sparse case the full comparison of the selected table with its current pins can be completed in

$$
                    2^{O(k_q^2/x)} q^{O(t+1)}
$$

bit operations. Each trial for the images of the chosen column list leaves at most one possible map.

**Proof.**

1. **Rows of small error.**
   Use [sample](#2_alternating/10_decoding::lem::sample). Partition the actual column domain by profiles, keeping multiplicities of columns as indexed. For each row use as its name the vector of more frequent bits on these classes, with ties resolved to zero. Define its error as the fraction of columns where its bit differs from this modal prediction.

   Within any profile class the distance from a fixed member to every member is less than $v n_0^{-r_0/16}$. Using the fixed member as the prediction for that whole class gives this bound on the mean number of wrong rows. The modal choice can only improve it. Thus the sum of row errors is less than $v n_0^{-r_0/16}$. Let $S$ be the rows of error strictly below $\beta/2$. Then

   $$
                  |V\setminus S| < 2v n_0^{-r_0/16}/\beta < \beta v/4
   $$

   by [sizes](1_ports.md#2_alternating/1_ports::lem::sizes). Two distinct rows of $S$ cannot have the same name. Otherwise the fraction of disagreements is bounded by the sum of their errors, strictly less than $\beta$, contrary to [quartets](9_scalar.md#2_alternating/9_scalar::lem::quartets).

2. **Reading all rows.**
   In a trial use the ordered images of the genuine column operands. Check all coincidences and earlier prescriptions. Compute target cells using the tried initial columns and the profiles using the tried blocks. These data have common names from bit strings and exact rational values, so a true map must transport them and the modal names with their multiplicities. The error of a row is also transported since a bijection of the columns preserves their uniform distribution. Reject any mismatch.
   Compute the target rows of error below $\beta/2$ and match them to $S$ by their names. Reject unless this gives a bijection between the two sets. We now know the images of $S$.

   A uniform column has probability less than $\beta/2$ of having any operand outside $S$, by [moments](9_scalar.md#2_alternating/9_scalar::lem::moments) and a union bound on at most two operands. Therefore the columns using only $S$ still distinguish every two rows by [quartets](9_scalar.md#2_alternating/9_scalar::lem::quartets). Those columns have known images, and can be read directly on the target.
   On the source, list the columns supported on $S$ in any order. On the target use their prescribed images in that order. Now match rows with identical bit strings. The source strings are distinct, so a target mismatch rejects the trial and a match gives exactly one candidate bijection.

3. **Exact return.**
   Check the entire original table, pins and column prescriptions on that bijection. All its ingredients were invariant under true maps carrying the prescribed source observations. Conversely a successful bijection has passed the original comparison. Every solution supplies one of the target lists, regardless of its order in a target search. The cost per trial is $q^{O(t+1)}$.
   Merge the singleton successes by [union](2_encodings.md#2_alternating/2_encodings::lem::union), doing separate self-comparisons as needed. This proves the bound and recovers all the groups. $\blacksquare$
