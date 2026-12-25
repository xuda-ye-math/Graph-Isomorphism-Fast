# A candidate improvement for deterministic graph isomorphism

**Research draft under mathematical review.** The [proposed theorem](13_assembly/3_theorem.md#13_assembly/3_theorem::thm::isomorphism) concerns two simple undirected graphs, with $n$ the larger order. Its output consists of the decision, one isomorphism on success and generators of both full automorphism groups on either outcome. The proposed deterministic bit bound is

$$
              n^{O\left(\log n/(\log\log n)^{1/4}\right)} .
$$

This changes the power of $\log\log n$ from $1/6$ to $1/4$, a difference of $1/12$. The increase over the intermediate power $2/9$ is $1/36$. The outline uses the companion results and classical inputs specified below. It has not received independent peer review.

[Main statement](13_assembly/3_theorem.md) · [Numerical estimate](12_paths/8_rates.md) · [Physical verification](12_paths/12_entry.md) · [Reading order](#reading-order) · [File overview](#file-overview) · [Dependencies](#dependencies) · [Sources](references.md)

## What changes the exponent

In the field comparison, a linear equation on a large family of coordinates must follow from equations seen on subspaces of bounded rank. Every increase of the required rank has a cost when choosing the lengths of earlier tests. The proof keeps the original joint comparison while exposing its maps one quotient at a time.

The [rank increment](12_paths/1_model.md#12_paths/1_model::lem::increment) concerns one fresh reading conditional on its bare address. The scalar mark of the reading can have unpaired vectors and covectors. We count its additional signed dimensions using the orbit of the high kernel. This keeps the additional rank at $O(w)$, where $w=1+k/(h\log q)$, even after projecting from the measured space of rank comparable to $h$ to a much smaller support.

The [schedule](12_paths/2_schedule.md#12_paths/2_schedule::def::birth) uses the rank difference from the address terminal in that component. A repeated map has a separate occurrence in each block. Comparisons include the required earlier maps and use [orbits of genuine passing tuples](12_paths/2_schedule.md#12_paths/2_schedule::lem::orbits) fixing those maps. The [protection argument](12_paths/4_differences.md#12_paths/4_differences::lem::protected) identifies which values must stay fixed during a correction.

To reduce the number of map quotients we use the following additional facts.

* [Rank on an interval](8_chart/19_intervals.md#8_chart/19_intervals::lem::balance) counts a moving factor once. The part realized by pure translations is already charged to the kernel. Only the remaining part can force additional signed dimensions. This gives a [common descendant](8_chart/19_intervals.md#8_chart/19_intervals::lem::meet) with a bound on the rank **difference** from an upper node.
* [Two chains](12_paths/4_differences.md#12_paths/4_differences::lem::chains) suffice for all the upper nodes used on the path up to a correction. One follows the addresses and one follows the pointers in the component tree. A [smaller family of edges](8_chart/20_correction.md#8_chart/20_correction::lem::centers) reaches every required earlier node. The parents used at any one node belong to a single interval of short rank difference.
* [Extending the tables](8_chart/20_correction.md#8_chart/20_correction::lem::inheritance) down each branch preserves the actual maps previously read. Every [test](12_paths/2_schedule.md#12_paths/2_schedule::lem::cost) still has one tuple on its entire list of operands. Thus the [correction](8_chart/20_correction.md#8_chart/20_correction::thm::correction) requires fewer stages in the map comparison even though the full chart rank is unchanged.

The [locality argument](12_paths/7_locality.md#12_paths/7_locality::lem::step) has two kinds of recursive requirements within a sequence. Let $t$ be the number of layers left and $u$ an upper bound on the moving count on that same sequence. A complete prescription advances one layer without increasing $u$. A smaller-count call keeps the layer and reduces $u$. The [common action](12_paths/6_visibility.md#12_paths/6_visibility::lem::count) and the [one-step inequality](10_horizontal/10_exposure.md#10_horizontal/10_exposure::cor::update) are the two facts one needs to check for this reasoning to be valid. The proposed radius with end value $b$ is $F^{t+u}b$.

| Step | Estimate at speed $x$ | Main proof |
| --- | --- | --- |
| Grades in one block | $O(\sqrt x)$ grades | [Rank change](12_paths/1_model.md#12_paths/1_model::lem::increment) and [grade order](12_paths/2_schedule.md#12_paths/2_schedule::lem::separation) |
| Map comparisons per grade | $O(x^{3/2})$ abelian quotients | [Lifting](8_chart/13_tuples.md#8_chart/13_tuples::lem::root_lift) and [one correction](12_paths/4_differences.md#12_paths/4_differences::lem::correction) |
| One factor $F$ | $\log F=O(x^{3/2})$ | [One exposure](10_horizontal/10_exposure.md) |
| All stages of one block | $O(x^{7/2})$ in the logarithm | [A single block](12_paths/8_rates.md#12_paths/8_rates::lem::block) |
| A previous word first prescribed at depth $d$ | $O(d x^{7/2})$ added to that word's log length | [Child](12_paths/6_visibility.md#12_paths/6_visibility::lem::child), [branch split](12_paths/7_locality.md#12_paths/7_locality::lem::end) and [expansion](12_paths/8_rates.md#12_paths/8_rates::lem::depth) |
| A chain of previous words | $O(x^4)$ in total | [Order of products](6_literal/9_physical.md#6_literal/9_physical::lem::layers), [height differences](6_literal/9_physical.md#6_literal/9_physical::lem::depth) and [installation](11_return/10_dispatch.md#11_return/10_dispatch::lem::install) |
| One global scale $K=\lceil\log(2n+2)\rceil$ | $x=\Theta((\log K)^{1/4})$ | [Scale](13_assembly/1_scale.md) and [calls](13_assembly/2_calls.md) |

There are two depths to account for. A physical path can have $O(\sqrt x)$ blocks. A chain of successive dependencies on earlier words can also have $O(\sqrt x)$ steps. Charging the whole physical path for each such step would give log length $O(x^{9/2})$, sufficient for power $2/9$. To get $1/4$ we need to know **where** a word first enters.

For a comparison $v$ let $s(v)$ denote its original shared height. A variable selector from an earlier comparison $c$ is charged on the edge entering its chosen copy, where its complete move is prescribed. The [placement](6_literal/9_physical.md#6_literal/9_physical::lem::depth) gives

$$
      d\le C(1+\Delta),\qquad \Delta=s(c)-s(v)\ge1 .
$$

In the radius recurrence the selector cost is added to the radius **after** working out the subtree below that edge. Subsequent subgroups on that branch still fix its label. Thus only the first $d$ multipliers affect this contribution. The other costs can run the full depth in a separate term of the [maximum](12_paths/12_entry.md#12_paths/12_entry::thm::rows). Summing the height increases along a chain gives at most the original height cap. The affine directions require a different argument, since they can occur at the same height. They enter by a maximum in [earlier equations](11_return/9_ordered.md) and [the field operation](11_return/10_dispatch.md).

The [initial radius](12_paths/12_entry.md#12_paths/12_entry::lem::reserve) uses the positions of each measurement over its field. The [prime subblock](12_paths/12_entry.md#12_paths/12_entry::rem::prime) is used to compare existing actions. Enumerating a fresh family of prime matrices there could exceed the claimed bound. At the graph end the [outer constants](2_alternating/1_ports.md#2_alternating/1_ports::def::scale) are fixed before the common floor on $\log K$.

## Which inputs are used

The algorithm is based on [Hajiaghayi and JafariRaviz](references.md#references::ref::HJ). This outline gives local arguments for the steps taken from that work. Its intended inputs include the listed statements and constructions of [Ye, Chu and Lin](references.md#references::ref::GI) at their stated hypotheses, in particular binary string transport and the algebra and coefficient algorithms. The proofs of these companion results are outside the scope of this draft. The [companion on excluded topological minors](references.md#references::ref::GIE) is included for comparison. Its main theorem is not required here. The bibliography distinguishes these uses from related work and gives the external group and representation theory inputs. The [matrix chapter](4_matrix/20_matrix.md) gives a varying-characteristic argument using ideas of [Chen and Li](references.md#references::ref::CL).

For a check from the graph end, start with [the graph reduction](2_alternating/25_graph.md), its [one remaining request](2_alternating/1_ports.md#2_alternating/1_ports::def::exits) and [the discharge](13_assembly/2_calls.md). The [nonalternating reduction](5_core/13_stars.md) has two modes. The generated mode is solved inside the [coefficient calculations](7_coefficients/14_generated.md). The literal mode requires [the kernel algorithm](6_literal/10_kernel.md). Its [field requirements](6_literal/8_field.md#6_literal/8_field::def::field_output) are discharged at [the return from the row problem](12_paths/12_entry.md#12_paths/12_entry::cor::operation). A conditional reduction appearing earlier in the reading order is used only with the specified operations supplied.

All logarithms are binary. Group maps act on the left. A projected answer uses the whole preimage in the permitted group on its actual domain. In particular a prescribed image on each of several coordinates must be attained by a single permitted map whenever they refer to the same comparison.

## Reading order

The file numbers below give a topological ordering of the proof. Begin with [R](references.md) for notation on the sources. In each chapter read the files in the order shown.

1. **Basics.** Specify comparisons and group operations. Derive the estimates for classical factors and the basic permutation and linear routines. [1·1](1_basics/1_model.md) · [1·2](1_basics/2_groups.md) · [1·3](1_basics/3_kernel.md) · [1·4](1_basics/4_classical.md) · [1·5](1_basics/5_cycles.md) · [1·6](1_basics/6_primitive.md) · [1·7](1_basics/7_mixed.md) · [1·8](1_basics/8_linear.md) · [1·9](1_basics/9_triples.md) · [1·10](1_basics/10_residual.md) · [1·11](1_basics/11_implicit.md)
2. **Alternating.** Reduce the graph question to a single small-cap comparison, including the weighted-site and dense cases. [2·1](2_alternating/1_ports.md) · [2·2](2_alternating/2_encodings.md) · [2·3](2_alternating/3_axes.md) · [2·4](2_alternating/4_palette.md) · [2·5](2_alternating/5_tests.md) · [2·6](2_alternating/6_packing.md) · [2·7](2_alternating/7_rounds.md) · [2·8](2_alternating/8_neighborhoods.md) · [2·9](2_alternating/9_scalar.md) · [2·10](2_alternating/10_decoding.md) · [2·11](2_alternating/11_anchor.md) · [2·12](2_alternating/12_smoothing.md) · [2·13](2_alternating/13_partitions.md) · [2·14](2_alternating/14_exchange.md) · [2·15](2_alternating/15_patterns.md) · [2·16](2_alternating/16_decoration.md) · [2·17](2_alternating/17_completion.md) · [2·18](2_alternating/18_sites.md) · [2·19](2_alternating/19_growth.md) · [2·20](2_alternating/20_closure.md) · [2·21](2_alternating/21_host.md) · [2·22](2_alternating/22_dense.md) · [2·23](2_alternating/23_local.md) · [2·24](2_alternating/24_recursion.md) · [2·25](2_alternating/25_graph.md)
3. **Interfaces.** Specify literal inputs, retained addresses, private witnesses, and the operations on coefficients. [3·1](3_interfaces/1_model.md) · [3·2](3_interfaces/2_records.md) · [3·3](3_interfaces/3_paths.md) · [3·4](3_interfaces/4_products.md) · [3·5](3_interfaces/5_hall.md) · [3·6](3_interfaces/6_contracts.md) · [3·7](3_interfaces/7_cover.md)
4. **Matrix.** Compare compact matrix actions, with the characteristics allowed to vary. [4·1](4_matrix/1_parameters.md) · [4·2](4_matrix/2_geometry.md) · [4·3](4_matrix/3_windows.md) · [4·4](4_matrix/4_cosets.md) · [4·5](4_matrix/5_dimension.md) · [4·6](4_matrix/6_adjoint.md) · [4·7](4_matrix/7_objects.md) · [4·8](4_matrix/8_spans.md) · [4·9](4_matrix/9_graphs.md) · [4·10](4_matrix/10_growth.md) · [4·11](4_matrix/11_entropy.md) · [4·12](4_matrix/12_periods.md) · [4·13](4_matrix/13_density.md) · [4·14](4_matrix/14_cells.md) · [4·15](4_matrix/15_detection.md) · [4·16](4_matrix/16_corrections.md) · [4·17](4_matrix/17_phases.md) · [4·18](4_matrix/18_readings.md) · [4·19](4_matrix/19_reductions.md) · [4·20](4_matrix/20_matrix.md)
5. **Core.** Solve compact and occupied comparisons and reduce large nonalternating factors to low kernels. [5·1](5_core/1_residual.md) · [5·2](5_core/2_retained.md) · [5·3](5_core/3_auxiliary.md) · [5·4](5_core/4_mixed.md) · [5·5](5_core/5_charts.md) · [5·6](5_core/6_series.md) · [5·7](5_core/7_progress.md) · [5·8](5_core/8_above.md) · [5·9](5_core/9_links.md) · [5·10](5_core/10_exhaustion.md) · [5·11](5_core/11_second.md) · [5·12](5_core/12_controllers.md) · [5·13](5_core/13_stars.md)
6. **Literal.** Reduce the literal problem to field and coefficient operations. Record the actual histories for later use. [6·1](6_literal/1_prefix.md) · [6·2](6_literal/2_affine.md) · [6·3](6_literal/3_packets.md) · [6·4](6_literal/4_frames.md) · [6·5](6_literal/5_proper.md) · [6·6](6_literal/6_links.md) · [6·7](6_literal/7_state.md) · [6·8](6_literal/8_field.md) · [6·9](6_literal/9_physical.md) · [6·10](6_literal/10_kernel.md)
7. **Coefficients.** Solve the coefficient operations, including the generated string comparisons and the affine returns. [7·1](7_coefficients/1_products.md) · [7·2](7_coefficients/2_unipotents.md) · [7·3](7_coefficients/3_frames.md) · [7·4](7_coefficients/4_symbols.md) · [7·5](7_coefficients/5_slots.md) · [7·6](7_coefficients/6_residual.md) · [7·7](7_coefficients/7_heavy.md) · [7·8](7_coefficients/8_opposite.md) · [7·9](7_coefficients/9_sweeps.md) · [7·10](7_coefficients/10_centralizer.md) · [7·11](7_coefficients/11_tensors.md) · [7·12](7_coefficients/12_ascent.md) · [7·13](7_coefficients/13_fine.md) · [7·14](7_coefficients/14_generated.md) · [7·15](7_coefficients/15_marginal.md) · [7·16](7_coefficients/16_medium.md) · [7·17](7_coefficients/17_rows.md) · [7·18](7_coefficients/18_positions.md) · [7·19](7_coefficients/19_singleton.md) · [7·20](7_coefficients/20_cost.md)
8. **Chart.** Construct the common scalar charts, prove the correction lemmas, and identify the actual tuples of maps. [8·1](8_chart/1_frames.md) · [8·2](8_chart/2_literature.md) · [8·3](8_chart/3_thin.md) · [8·4](8_chart/4_extensions.md) · [8·5](8_chart/5_orbits.md) · [8·6](8_chart/6_radical.md) · [8·7](8_chart/7_sections.md) · [8·8](8_chart/8_lie.md) · [8·9](8_chart/9_nodes.md) · [8·10](8_chart/10_parents.md) · [8·11](8_chart/11_boundaries.md) · [8·12](8_chart/12_maps.md) · [8·13](8_chart/13_tuples.md) · [8·14](8_chart/14_brackets.md) · [8·15](8_chart/15_simplicial.md) · [8·16](8_chart/16_finite.md) · [8·17](8_chart/17_gauge.md) · [8·18](8_chart/18_free.md) · [8·19](8_chart/19_intervals.md) · [8·20](8_chart/20_correction.md)
9. **Flags.** Construct the flag and array tests, the private width bound, and joint lifts. [9·1](9_flags/1_interval.md) · [9·2](9_flags/2_matching.md) · [9·3](9_flags/3_gram.md) · [9·4](9_flags/4_injections.md) · [9·5](9_flags/5_cycles.md) · [9·6](9_flags/6_names.md) · [9·7](9_flags/7_witness.md) · [9·8](9_flags/8_multiview.md) · [9·9](9_flags/9_covering.md) · [9·10](9_flags/10_type.md) · [9·11](9_flags/11_promotion.md) · [9·12](9_flags/12_chains.md) · [9·13](9_flags/13_arrays.md) · [9·14](9_flags/14_rows.md) · [9·15](9_flags/15_shifts.md) · [9·16](9_flags/16_avoidance.md) · [9·17](9_flags/17_private.md) · [9·18](9_flags/18_pairs.md) · [9·19](9_flags/19_lifts.md) · [9·20](9_flags/20_moments.md) · [9·21](9_flags/21_normalizer.md)
10. **Horizontal.** Prove the obstruction and activation arguments for one exposure and its quantitative form. [10·1](10_horizontal/1_obstruction.md) · [10·2](10_horizontal/2_letters.md) · [10·3](10_horizontal/3_pure.md) · [10·4](10_horizontal/4_ordinary.md) · [10·5](10_horizontal/5_germs.md) · [10·6](10_horizontal/6_zero.md) · [10·7](10_horizontal/7_activation.md) · [10·8](10_horizontal/8_systems.md) · [10·9](10_horizontal/9_affine.md) · [10·10](10_horizontal/10_exposure.md)
11. **Return.** Pass from one measured row bound to marked and stationary comparisons, ordered widths, and installed lengths. [11·1](11_return/1_sizes.md) · [11·2](11_return/2_labels.md) · [11·3](11_return/3_lift.md) · [11·4](11_return/4_system.md) · [11·5](11_return/5_measured.md) · [11·6](11_return/6_marked.md) · [11·7](11_return/7_decorated.md) · [11·8](11_return/8_stars.md) · [11·9](11_return/9_ordered.md) · [11·10](11_return/10_dispatch.md)
12. **Paths.** Establish the row bound on the same sequence of restrictions. Verify it on all physical comparisons. [12·1](12_paths/1_model.md) · [12·2](12_paths/2_schedule.md) · [12·3](12_paths/3_scope.md) · [12·4](12_paths/4_differences.md) · [12·5](12_paths/5_conditional.md) · [12·6](12_paths/6_visibility.md) · [12·7](12_paths/7_locality.md) · [12·8](12_paths/8_rates.md) · [12·9](12_paths/9_components.md) · [12·10](12_paths/10_addresses.md) · [12·11](12_paths/11_recovery.md) · [12·12](12_paths/12_entry.md)
13. **Assembly.** Choose one global scale, discharge the comparison hypotheses, and finish the graph bound. [13·1](13_assembly/1_scale.md) · [13·2](13_assembly/2_calls.md) · [13·3](13_assembly/3_theorem.md)

## File overview

Each row links to one module. The tags pick out statements or definitions used in later arguments and the main conclusion of the file.

| Order | Module | Role | Key tags |
| --- | --- | --- | --- |
| R | [references.md](references.md) | References and conventions on sources | [`ref::HJ`](references.md#references::ref::HJ), [`ref::GI`](references.md#references::ref::GI), [`ref::CL`](references.md#references::ref::CL) |
| 1·1 | [1_basics/1_model.md](1_basics/1_model.md) | Actions, exact answers and the input scale | [`def::transport`](1_basics/1_model.md#1_basics/1_model::def::transport), [`def::cuts`](1_basics/1_model.md#1_basics/1_model::def::cuts) |
| 1·2 | [1_basics/2_groups.md](1_basics/2_groups.md) | Permutation quotients, lifts and implicit orbits | [`thm::operations`](1_basics/2_groups.md#1_basics/2_groups::thm::operations), [`lem::kernels`](1_basics/2_groups.md#1_basics/2_groups::lem::kernels), [`lem::occupied`](1_basics/2_groups.md#1_basics/2_groups::lem::occupied) |
| 1·3 | [1_basics/3_kernel.md](1_basics/3_kernel.md) | Recognition of the normal subgroup on actual operands | [`def::scope`](1_basics/3_kernel.md#1_basics/3_kernel::def::scope), [`lem::recognition`](1_basics/3_kernel.md#1_basics/3_kernel::lem::recognition) |
| 1·4 | [1_basics/4_classical.md](1_basics/4_classical.md) | Classical groups on a specified subspace | [`def::models`](1_basics/4_classical.md#1_basics/4_classical::def::models), [`lem::outer`](1_basics/4_classical.md#1_basics/4_classical::lem::outer), [`lem::projections`](1_basics/4_classical.md#1_basics/4_classical::lem::projections), [`lem::frames`](1_basics/4_classical.md#1_basics/4_classical::lem::frames) |
| 1·5 | [1_basics/5_cycles.md](1_basics/5_cycles.md) | Disjoint cycles on the natural groups | [`lem::covers`](1_basics/5_cycles.md#1_basics/5_cycles::lem::covers), [`def::cycles`](1_basics/5_cycles.md#1_basics/5_cycles::def::cycles), [`lem::spin`](1_basics/5_cycles.md#1_basics/5_cycles::lem::spin) |
| 1·6 | [1_basics/6_primitive.md](1_basics/6_primitive.md) | Primitive groups of mixed width | [`def::mixed`](1_basics/6_primitive.md#1_basics/6_primitive::def::mixed), [`lem::heredity`](1_basics/6_primitive.md#1_basics/6_primitive::lem::heredity), [`lem::index`](1_basics/6_primitive.md#1_basics/6_primitive::lem::index) |
| 1·7 | [1_basics/7_mixed.md](1_basics/7_mixed.md) | One comparison algorithm at mixed width | [`def::rectangle`](1_basics/7_mixed.md#1_basics/7_mixed::def::rectangle), [`thm::strings`](1_basics/7_mixed.md#1_basics/7_mixed::thm::strings), [`cor::boundary`](1_basics/7_mixed.md#1_basics/7_mixed::cor::boundary) |
| 1·8 | [1_basics/8_linear.md](1_basics/8_linear.md) | Permutation witnesses, small linear images and affine tables | [`lem::witness`](1_basics/8_linear.md#1_basics/8_linear::lem::witness), [`lem::span`](1_basics/8_linear.md#1_basics/8_linear::lem::span), [`lem::sparse`](1_basics/8_linear.md#1_basics/8_linear::lem::sparse) |
| 1·9 | [1_basics/9_triples.md](1_basics/9_triples.md) | Detecting a product of simple quotients on triples | [`def::factor`](1_basics/9_triples.md#1_basics/9_triples::def::factor), [`lem::projection`](1_basics/9_triples.md#1_basics/9_triples::lem::projection), [`cor::centered`](1_basics/9_triples.md#1_basics/9_triples::cor::centered) |
| 1·10 | [1_basics/10_residual.md](1_basics/10_residual.md) | The characteristic residual and the detection of large factors | [`lem::large`](1_basics/10_residual.md#1_basics/10_residual::lem::large), [`thm::residual`](1_basics/10_residual.md#1_basics/10_residual::thm::residual), [`lem::transfer`](1_basics/10_residual.md#1_basics/10_residual::lem::transfer) |
| 1·11 | [1_basics/11_implicit.md](1_basics/11_implicit.md) | Transporting lists of cosets without expanding their orbits | [`def::refinement`](1_basics/11_implicit.md#1_basics/11_implicit::def::refinement), [`lem::nonabelian`](1_basics/11_implicit.md#1_basics/11_implicit::lem::nonabelian), [`thm::implicit`](1_basics/11_implicit.md#1_basics/11_implicit::thm::implicit) |
| 2·1 | [2_alternating/1_ports.md](2_alternating/1_ports.md) | Inputs, scales and the remaining comparison | [`lem::sizes`](2_alternating/1_ports.md#2_alternating/1_ports::lem::sizes), [`def::exits`](2_alternating/1_ports.md#2_alternating/1_ports::def::exits) |
| 2·2 | [2_alternating/2_encodings.md](2_alternating/2_encodings.md) | Tuple records and small extensions | [`lem::cap`](2_alternating/2_encodings.md#2_alternating/2_encodings::lem::cap), [`lem::address`](2_alternating/2_encodings.md#2_alternating/2_encodings::lem::address), [`lem::union`](2_alternating/2_encodings.md#2_alternating/2_encodings::lem::union) |
| 2·3 | [2_alternating/3_axes.md](2_alternating/3_axes.md) | Large alternating factors and their orientations | [`def::axes`](2_alternating/3_axes.md#2_alternating/3_axes::def::axes), [`lem::chart`](2_alternating/3_axes.md#2_alternating/3_axes::lem::chart), [`lem::join`](2_alternating/3_axes.md#2_alternating/3_axes::lem::join) |
| 2·4 | [2_alternating/4_palette.md](2_alternating/4_palette.md) | One palette for all choices of pointed letters | [`def::local`](2_alternating/4_palette.md#2_alternating/4_palette::def::local), [`lem::pointed`](2_alternating/4_palette.md#2_alternating/4_palette::lem::pointed), [`prop::stable`](2_alternating/4_palette.md#2_alternating/4_palette::prop::stable) |
| 2·5 | [2_alternating/5_tests.md](2_alternating/5_tests.md) | Histories on disjoint tests | [`def::pack`](2_alternating/5_tests.md#2_alternating/5_tests::def::pack), [`def::visible`](2_alternating/5_tests.md#2_alternating/5_tests::def::visible), [`lem::positions`](2_alternating/5_tests.md#2_alternating/5_tests::lem::positions) |
| 2·6 | [2_alternating/6_packing.md](2_alternating/6_packing.md) | Why a simultaneous round reads few positions | [`def::joint`](2_alternating/6_packing.md#2_alternating/6_packing::def::joint), [`lem::affected`](2_alternating/6_packing.md#2_alternating/6_packing::lem::affected), [`cor::slices`](2_alternating/6_packing.md#2_alternating/6_packing::cor::slices) |
| 2·7 | [2_alternating/7_rounds.md](2_alternating/7_rounds.md) | Executing the rounds and restoring the full action | [`def::prefix`](2_alternating/7_rounds.md#2_alternating/7_rounds::def::prefix), [`lem::round`](2_alternating/7_rounds.md#2_alternating/7_rounds::lem::round), [`lem::normalize`](2_alternating/7_rounds.md#2_alternating/7_rounds::lem::normalize) |
| 2·8 | [2_alternating/8_neighborhoods.md](2_alternating/8_neighborhoods.md) | Propagating through small neighbor actions | [`lem::propagation`](2_alternating/8_neighborhoods.md#2_alternating/8_neighborhoods::lem::propagation), [`prop::anchor`](2_alternating/8_neighborhoods.md#2_alternating/8_neighborhoods::prop::anchor) |
| 2·9 | [2_alternating/9_scalar.md](2_alternating/9_scalar.md) | Scalar rows with entries bounded away from zero | [`def::thresholds`](2_alternating/9_scalar.md#2_alternating/9_scalar::def::thresholds), [`lem::quartets`](2_alternating/9_scalar.md#2_alternating/9_scalar::lem::quartets) |
| 2·10 | [2_alternating/10_decoding.md](2_alternating/10_decoding.md) | Recovering a permutation in the sparse case | [`def::profile`](2_alternating/10_decoding.md#2_alternating/10_decoding::def::profile), [`prop::decode`](2_alternating/10_decoding.md#2_alternating/10_decoding::prop::decode) |
| 2·11 | [2_alternating/11_anchor.md](2_alternating/11_anchor.md) | The relation at a marked vertex | [`def::raw`](2_alternating/11_anchor.md#2_alternating/11_anchor::def::raw), [`lem::prune`](2_alternating/11_anchor.md#2_alternating/11_anchor::lem::prune), [`lem::cover`](2_alternating/11_anchor.md#2_alternating/11_anchor::lem::cover) |
| 2·12 | [2_alternating/12_smoothing.md](2_alternating/12_smoothing.md) | A nearly full law on triples | [`def::law`](2_alternating/12_smoothing.md#2_alternating/12_smoothing::def::law), [`def::move`](2_alternating/12_smoothing.md#2_alternating/12_smoothing::def::move), [`lem::smooth`](2_alternating/12_smoothing.md#2_alternating/12_smoothing::lem::smooth) |
| 2·13 | [2_alternating/13_partitions.md](2_alternating/13_partitions.md) | A hierarchy of small parts for a weighted law | [`def::weights`](2_alternating/13_partitions.md#2_alternating/13_partitions::def::weights), [`lem::transition`](2_alternating/13_partitions.md#2_alternating/13_partitions::lem::transition) |
| 2·14 | [2_alternating/14_exchange.md](2_alternating/14_exchange.md) | Recovering a projected site and exchanging two inputs | [`lem::calculus`](2_alternating/14_exchange.md#2_alternating/14_exchange::lem::calculus), [`lem::recover`](2_alternating/14_exchange.md#2_alternating/14_exchange::lem::recover), [`lem::chain`](2_alternating/14_exchange.md#2_alternating/14_exchange::lem::chain), [`lem::exchange`](2_alternating/14_exchange.md#2_alternating/14_exchange::lem::exchange) |
| 2·15 | [2_alternating/15_patterns.md](2_alternating/15_patterns.md) | Compatible labels on small trees | [`lem::trees`](2_alternating/15_patterns.md#2_alternating/15_patterns::lem::trees), [`lem::predict`](2_alternating/15_patterns.md#2_alternating/15_patterns::lem::predict), [`lem::graft`](2_alternating/15_patterns.md#2_alternating/15_patterns::lem::graft) |
| 2·16 | [2_alternating/16_decoration.md](2_alternating/16_decoration.md) | A partial abelian operation on pairs of sites | [`def::labels`](2_alternating/16_decoration.md#2_alternating/16_decoration::def::labels), [`lem::independent`](2_alternating/16_decoration.md#2_alternating/16_decoration::lem::independent), [`prop::orient`](2_alternating/16_decoration.md#2_alternating/16_decoration::prop::orient) |
| 2·17 | [2_alternating/17_completion.md](2_alternating/17_completion.md) | Completing a partial operation to an abelian table | [`def::near`](2_alternating/17_completion.md#2_alternating/17_completion::def::near), [`lem::keep`](2_alternating/17_completion.md#2_alternating/17_completion::lem::keep), [`thm::table`](2_alternating/17_completion.md#2_alternating/17_completion::thm::table) |
| 2·18 | [2_alternating/18_sites.md](2_alternating/18_sites.md) | The weighted site reduction and its table group | [`def::output`](2_alternating/18_sites.md#2_alternating/18_sites::def::output), [`thm::sites`](2_alternating/18_sites.md#2_alternating/18_sites::thm::sites), [`lem::abelian`](2_alternating/18_sites.md#2_alternating/18_sites::lem::abelian) |
| 2·19 | [2_alternating/19_growth.md](2_alternating/19_growth.md) | Closed vertex sets and growth by marked units | [`def::input`](2_alternating/19_growth.md#2_alternating/19_growth::def::input), [`prop::growth`](2_alternating/19_growth.md#2_alternating/19_growth::prop::growth) |
| 2·20 | [2_alternating/20_closure.md](2_alternating/20_closure.md) | Executing closure on actual vertices | [`def::expansion`](2_alternating/20_closure.md#2_alternating/20_closure::def::expansion), [`prop::stages`](2_alternating/20_closure.md#2_alternating/20_closure::prop::stages) |
| 2·21 | [2_alternating/21_host.md](2_alternating/21_host.md) | One common action on the visible vertices | [`def::copies`](2_alternating/21_host.md#2_alternating/21_host::def::copies), [`prop::host`](2_alternating/21_host.md#2_alternating/21_host::prop::host) |
| 2·22 | [2_alternating/22_dense.md](2_alternating/22_dense.md) | Completing the dense comparison | [`def::state`](2_alternating/22_dense.md#2_alternating/22_dense::def::state), [`prop::dense`](2_alternating/22_dense.md#2_alternating/22_dense::prop::dense) |
| 2·23 | [2_alternating/23_local.md](2_alternating/23_local.md) | The selected-axis comparison | [`thm::local`](2_alternating/23_local.md#2_alternating/23_local::thm::local) |
| 2·24 | [2_alternating/24_recursion.md](2_alternating/24_recursion.md) | The alternating recursion and its size bound | [`def::start`](2_alternating/24_recursion.md#2_alternating/24_recursion::def::start), [`lem::step`](2_alternating/24_recursion.md#2_alternating/24_recursion::lem::step), [`thm::outer`](2_alternating/24_recursion.md#2_alternating/24_recursion::thm::outer) |
| 2·25 | [2_alternating/25_graph.md](2_alternating/25_graph.md) | The original graph comparison | [`thm::graph`](2_alternating/25_graph.md#2_alternating/25_graph::thm::graph) |
| 3·1 | [3_interfaces/1_model.md](3_interfaces/1_model.md) | Literal kernels, readings and the comparison state | [`def::entry`](3_interfaces/1_model.md#3_interfaces/1_model::def::entry), [`lem::low_cover`](3_interfaces/1_model.md#3_interfaces/1_model::lem::low_cover), [`def::system`](3_interfaces/1_model.md#3_interfaces/1_model::def::system), [`lem::kernel_order`](3_interfaces/1_model.md#3_interfaces/1_model::lem::kernel_order) |
| 3·2 | [3_interfaces/2_records.md](3_interfaces/2_records.md) | Literal tests on retained operands | [`lem::bases`](3_interfaces/2_records.md#3_interfaces/2_records::lem::bases), [`lem::recognition`](3_interfaces/2_records.md#3_interfaces/2_records::lem::recognition), [`lem::input_addresses`](3_interfaces/2_records.md#3_interfaces/2_records::lem::input_addresses) |
| 3·3 | [3_interfaces/3_paths.md](3_interfaces/3_paths.md) | Frozen paths and changes of chart | [`lem::commutant`](3_interfaces/3_paths.md#3_interfaces/3_paths::lem::commutant), [`lem::paths`](3_interfaces/3_paths.md#3_interfaces/3_paths::lem::paths), [`lem::transport`](3_interfaces/3_paths.md#3_interfaces/3_paths::lem::transport) |
| 3·4 | [3_interfaces/4_products.md](3_interfaces/4_products.md) | Complete exteriors and private witnesses | [`lem::independence`](3_interfaces/4_products.md#3_interfaces/4_products::lem::independence), [`def::prezero`](3_interfaces/4_products.md#3_interfaces/4_products::def::prezero), [`lem::low`](3_interfaces/4_products.md#3_interfaces/4_products::lem::low) |
| 3·5 | [3_interfaces/5_hall.md](3_interfaces/5_hall.md) | Coprime reduction on actual readings | [`def::data`](3_interfaces/5_hall.md#3_interfaces/5_hall::def::data), [`lem::average`](3_interfaces/5_hall.md#3_interfaces/5_hall::lem::average), [`lem::origins`](3_interfaces/5_hall.md#3_interfaces/5_hall::lem::origins), [`lem::decode`](3_interfaces/5_hall.md#3_interfaces/5_hall::lem::decode) |
| 3·6 | [3_interfaces/6_contracts.md](3_interfaces/6_contracts.md) | Coefficient comparison interfaces | [`def::sizes`](3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes), [`def::comparison`](3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::comparison) |
| 3·7 | [3_interfaces/7_cover.md](3_interfaces/7_cover.md) | Actual witnesses and affine restrictions | [`lem::inherit`](3_interfaces/7_cover.md#3_interfaces/7_cover::lem::inherit), [`lem::translations`](3_interfaces/7_cover.md#3_interfaces/7_cover::lem::translations), [`lem::successive`](3_interfaces/7_cover.md#3_interfaces/7_cover::lem::successive) |
| 4·1 | [4_matrix/1_parameters.md](4_matrix/1_parameters.md) | Scale for the matrix comparison | [`lem::slack`](4_matrix/1_parameters.md#4_matrix/1_parameters::lem::slack), [`def::inputs`](4_matrix/1_parameters.md#4_matrix/1_parameters::def::inputs), [`lem::kernels`](4_matrix/1_parameters.md#4_matrix/1_parameters::lem::kernels) |
| 4·2 | [4_matrix/2_geometry.md](4_matrix/2_geometry.md) | Elementary groups and short frames | [`def::factors`](4_matrix/2_geometry.md#4_matrix/2_geometry::def::factors), [`lem::natural`](4_matrix/2_geometry.md#4_matrix/2_geometry::lem::natural), [`lem::partners`](4_matrix/2_geometry.md#4_matrix/2_geometry::lem::partners), [`lem::elementary`](4_matrix/2_geometry.md#4_matrix/2_geometry::lem::elementary), [`lem::coordinate_roots`](4_matrix/2_geometry.md#4_matrix/2_geometry::lem::coordinate_roots) |
| 4·3 | [4_matrix/3_windows.md](4_matrix/3_windows.md) | Small-index subgroups and short actions | [`def::supports`](4_matrix/3_windows.md#4_matrix/3_windows::def::supports), [`thm::support`](4_matrix/3_windows.md#4_matrix/3_windows::thm::support), [`lem::frame`](4_matrix/3_windows.md#4_matrix/3_windows::lem::frame) |
| 4·4 | [4_matrix/4_cosets.md](4_matrix/4_cosets.md) | From a short orbit to vector arguments | [`def::tuples`](4_matrix/4_cosets.md#4_matrix/4_cosets::def::tuples), [`lem::vector_reading`](4_matrix/4_cosets.md#4_matrix/4_cosets::lem::vector_reading) |
| 4·5 | [4_matrix/5_dimension.md](4_matrix/5_dimension.md) | Two decreasing quantities in a fixed representation | [`lem::algebra`](4_matrix/5_dimension.md#4_matrix/5_dimension::lem::algebra), [`def::charges`](4_matrix/5_dimension.md#4_matrix/5_dimension::def::charges), [`cor::decreasing`](4_matrix/5_dimension.md#4_matrix/5_dimension::cor::decreasing) |
| 4·6 | [4_matrix/6_adjoint.md](4_matrix/6_adjoint.md) | Exact lifting for algebras with an involution | [`def::adjoint`](4_matrix/6_adjoint.md#4_matrix/6_adjoint::def::adjoint), [`lem::quotient`](4_matrix/6_adjoint.md#4_matrix/6_adjoint::lem::quotient), [`thm::lift`](4_matrix/6_adjoint.md#4_matrix/6_adjoint::thm::lift) |
| 4·7 | [4_matrix/7_objects.md](4_matrix/7_objects.md) | Transport and cost of a single object | [`def::setup`](4_matrix/7_objects.md#4_matrix/7_objects::def::setup), [`def::paid`](4_matrix/7_objects.md#4_matrix/7_objects::def::paid), [`lem::drop`](4_matrix/7_objects.md#4_matrix/7_objects::lem::drop) |
| 4·8 | [4_matrix/8_spans.md](4_matrix/8_spans.md) | Short tuples and their small extension classes | [`def::target`](4_matrix/8_spans.md#4_matrix/8_spans::def::target), [`lem::probability`](4_matrix/8_spans.md#4_matrix/8_spans::lem::probability), [`lem::increment`](4_matrix/8_spans.md#4_matrix/8_spans::lem::increment) |
| 4·9 | [4_matrix/9_graphs.md](4_matrix/9_graphs.md) | Recovering global maps from local constraints | [`lem::gap`](4_matrix/9_graphs.md#4_matrix/9_graphs::lem::gap), [`def::medians`](4_matrix/9_graphs.md#4_matrix/9_graphs::def::medians), [`lem::fields`](4_matrix/9_graphs.md#4_matrix/9_graphs::lem::fields) |
| 4·10 | [4_matrix/10_growth.md](4_matrix/10_growth.md) | From maximum increments to all short tuples | [`def::plateau`](4_matrix/10_growth.md#4_matrix/10_growth::def::plateau), [`lem::overlap`](4_matrix/10_growth.md#4_matrix/10_growth::lem::overlap), [`thm::ordinary`](4_matrix/10_growth.md#4_matrix/10_growth::thm::ordinary) |
| 4·11 | [4_matrix/11_entropy.md](4_matrix/11_entropy.md) | Entropy over a prime field of variable order | [`def::entropy`](4_matrix/11_entropy.md#4_matrix/11_entropy::def::entropy), [`def::spectrum`](4_matrix/11_entropy.md#4_matrix/11_entropy::def::spectrum), [`prop::spectrum_size`](4_matrix/11_entropy.md#4_matrix/11_entropy::prop::spectrum_size) |
| 4·12 | [4_matrix/12_periods.md](4_matrix/12_periods.md) | A subspace from one color class | [`lem::periods`](4_matrix/12_periods.md#4_matrix/12_periods::lem::periods) |
| 4·13 | [4_matrix/13_density.md](4_matrix/13_density.md) | Intermediate cells and quadratic refinements | [`def::spectra`](4_matrix/13_density.md#4_matrix/13_density::def::spectra), [`lem::spectra`](4_matrix/13_density.md#4_matrix/13_density::lem::spectra), [`lem::refinement`](4_matrix/13_density.md#4_matrix/13_density::lem::refinement) |
| 4·14 | [4_matrix/14_cells.md](4_matrix/14_cells.md) | Forcing a geometric target | [`def::slice`](4_matrix/14_cells.md#4_matrix/14_cells::def::slice), [`thm::target`](4_matrix/14_cells.md#4_matrix/14_cells::thm::target) |
| 4·15 | [4_matrix/15_detection.md](4_matrix/15_detection.md) | Detecting a product by short tuple orbits | [`def::cycle`](4_matrix/15_detection.md#4_matrix/15_detection::def::cycle), [`thm::detect`](4_matrix/15_detection.md#4_matrix/15_detection::thm::detect) |
| 4·16 | [4_matrix/16_corrections.md](4_matrix/16_corrections.md) | Corrections on an elementary abelian fiber | [`def::table`](4_matrix/16_corrections.md#4_matrix/16_corrections::def::table), [`lem::compression`](4_matrix/16_corrections.md#4_matrix/16_corrections::lem::compression), [`lem::normalize`](4_matrix/16_corrections.md#4_matrix/16_corrections::lem::normalize) |
| 4·17 | [4_matrix/17_phases.md](4_matrix/17_phases.md) | Phase equations in the actual group | [`def::sequencing`](4_matrix/17_phases.md#4_matrix/17_phases::def::sequencing), [`lem::phase`](4_matrix/17_phases.md#4_matrix/17_phases::lem::phase), [`lem::count`](4_matrix/17_phases.md#4_matrix/17_phases::lem::count) |
| 4·18 | [4_matrix/18_readings.md](4_matrix/18_readings.md) | Reading a quotient cocycle on one short orbit | [`def::quotient`](4_matrix/18_readings.md#4_matrix/18_readings::def::quotient), [`lem::reading`](4_matrix/18_readings.md#4_matrix/18_readings::lem::reading) |
| 4·19 | [4_matrix/19_reductions.md](4_matrix/19_reductions.md) | Recursion through a nilpotent kernel | [`def::recursive`](4_matrix/19_reductions.md#4_matrix/19_reductions::def::recursive), [`lem::weight`](4_matrix/19_reductions.md#4_matrix/19_reductions::lem::weight), [`thm::kernel`](4_matrix/19_reductions.md#4_matrix/19_reductions::thm::kernel) |
| 4·20 | [4_matrix/20_matrix.md](4_matrix/20_matrix.md) | Matrix comparison with variable characteristics | [`thm::strings`](4_matrix/20_matrix.md#4_matrix/20_matrix::thm::strings) |
| 5·1 | [5_core/1_residual.md](5_core/1_residual.md) | The anchored prime actions of a compact group | [`def::residual`](5_core/1_residual.md#5_core/1_residual::def::residual), [`lem::inherited`](5_core/1_residual.md#5_core/1_residual::lem::inherited), [`thm::anchor`](5_core/1_residual.md#5_core/1_residual::thm::anchor) |
| 5·2 | [5_core/2_retained.md](5_core/2_retained.md) | Ordinary comparison in a compact group | [`thm::ordinary`](5_core/2_retained.md#5_core/2_retained::thm::ordinary), [`cor::diagonal`](5_core/2_retained.md#5_core/2_retained::cor::diagonal) |
| 5·3 | [5_core/3_auxiliary.md](5_core/3_auxiliary.md) | Auxiliary alphabets and occupied compact labels | [`def::marks`](5_core/3_auxiliary.md#5_core/3_auxiliary::def::marks), [`lem::occupied`](5_core/3_auxiliary.md#5_core/3_auxiliary::lem::occupied) |
| 5·4 | [5_core/4_mixed.md](5_core/4_mixed.md) | Occupied labels with a compact and a second coordinate | [`def::data`](5_core/4_mixed.md#5_core/4_mixed::def::data), [`def::operations`](5_core/4_mixed.md#5_core/4_mixed::def::operations), [`thm::occupied`](5_core/4_mixed.md#5_core/4_mixed::thm::occupied) |
| 5·5 | [5_core/5_charts.md](5_core/5_charts.md) | Classical charts and small outer supplements | [`lem::sizes`](5_core/5_charts.md#5_core/5_charts::lem::sizes), [`lem::supplement`](5_core/5_charts.md#5_core/5_charts::lem::supplement) |
| 5·6 | [5_core/6_series.md](5_core/6_series.md) | A fixed series for the nonalternating recursion | [`def::state`](5_core/6_series.md#5_core/6_series::def::state), [`lem::cut`](5_core/6_series.md#5_core/6_series::lem::cut), [`lem::invisible`](5_core/6_series.md#5_core/6_series::lem::invisible) |
| 5·7 | [5_core/7_progress.md](5_core/7_progress.md) | Progress on the current permutation action | [`def::weight`](5_core/7_progress.md#5_core/7_progress::def::weight), [`lem::restart`](5_core/7_progress.md#5_core/7_progress::lem::restart) |
| 5·8 | [5_core/8_above.md](5_core/8_above.md) | Comparisons blind to an inner product | [`lem::above`](5_core/8_above.md#5_core/8_above::lem::above), [`lem::outer`](5_core/8_above.md#5_core/8_above::lem::outer) |
| 5·9 | [5_core/9_links.md](5_core/9_links.md) | Deficient projections and linked coordinates | [`lem::deficient`](5_core/9_links.md#5_core/9_links::lem::deficient), [`def::diagonal`](5_core/9_links.md#5_core/9_links::def::diagonal), [`lem::linked`](5_core/9_links.md#5_core/9_links::lem::linked) |
| 5·10 | [5_core/10_exhaustion.md](5_core/10_exhaustion.md) | Exhausting the chart possibilities at one layer | [`def::task`](5_core/10_exhaustion.md#5_core/10_exhaustion::def::task), [`def::second`](5_core/10_exhaustion.md#5_core/10_exhaustion::def::second), [`thm::alternatives`](5_core/10_exhaustion.md#5_core/10_exhaustion::thm::alternatives) |
| 5·11 | [5_core/11_second.md](5_core/11_second.md) | Comparing two faithful simple actions | [`lem::intrinsic`](5_core/11_second.md#5_core/11_second::lem::intrinsic), [`def::tags`](5_core/11_second.md#5_core/11_second::def::tags), [`lem::lift`](5_core/11_second.md#5_core/11_second::lem::lift) |
| 5·12 | [5_core/12_controllers.md](5_core/12_controllers.md) | Assigning a higher simple factor to an outer equation | [`def::controller`](5_core/12_controllers.md#5_core/12_controllers::def::controller), [`lem::moves`](5_core/12_controllers.md#5_core/12_controllers::lem::moves), [`lem::normalize`](5_core/12_controllers.md#5_core/12_controllers::lem::normalize) |
| 5·13 | [5_core/13_stars.md](5_core/13_stars.md) | The nonalternating comparison reduction | [`def::terminals`](5_core/13_stars.md#5_core/13_stars::def::terminals), [`thm::driver`](5_core/13_stars.md#5_core/13_stars::thm::driver) |
| 6·1 | [6_literal/1_prefix.md](6_literal/1_prefix.md) | Prefix products and central discrepancies | [`def::fixed`](6_literal/1_prefix.md#6_literal/1_prefix::def::fixed), [`def::prefix`](6_literal/1_prefix.md#6_literal/1_prefix::def::prefix), [`lem::marks`](6_literal/1_prefix.md#6_literal/1_prefix::lem::marks) |
| 6·2 | [6_literal/2_affine.md](6_literal/2_affine.md) | Returning an affine answer through the shared action | [`def::return`](6_literal/2_affine.md#6_literal/2_affine::def::return), [`prop::affine_return`](6_literal/2_affine.md#6_literal/2_affine::prop::affine_return) |
| 6·3 | [6_literal/3_packets.md](6_literal/3_packets.md) | Affine packets with an active kernel | [`def::packet`](6_literal/3_packets.md#6_literal/3_packets::def::packet), [`prop::coprime`](6_literal/3_packets.md#6_literal/3_packets::prop::coprime), [`prop::active`](6_literal/3_packets.md#6_literal/3_packets::prop::active) |
| 6·4 | [6_literal/4_frames.md](6_literal/4_frames.md) | Simple factors on common frames | [`def::incidence`](6_literal/4_frames.md#6_literal/4_frames::def::incidence), [`lem::inner`](6_literal/4_frames.md#6_literal/4_frames::lem::inner), [`lem::correction`](6_literal/4_frames.md#6_literal/4_frames::lem::correction) |
| 6·5 | [6_literal/5_proper.md](6_literal/5_proper.md) | Proper images at a nonabelian chief section | [`def::proper`](6_literal/5_proper.md#6_literal/5_proper::def::proper), [`lem::anchor`](6_literal/5_proper.md#6_literal/5_proper::lem::anchor), [`prop::proper`](6_literal/5_proper.md#6_literal/5_proper::prop::proper) |
| 6·6 | [6_literal/6_links.md](6_literal/6_links.md) | Full projections and equations between simple factors | [`def::weak`](6_literal/6_links.md#6_literal/6_links::def::weak), [`cor::progress`](6_literal/6_links.md#6_literal/6_links::cor::progress) |
| 6·7 | [6_literal/7_state.md](6_literal/7_state.md) | Preservation of the actual comparison state | [`def::history`](6_literal/7_state.md#6_literal/7_state::def::history), [`lem::coefficients`](6_literal/7_state.md#6_literal/7_state::lem::coefficients), [`cor::medium`](6_literal/7_state.md#6_literal/7_state::cor::medium) |
| 6·8 | [6_literal/8_field.md](6_literal/8_field.md) | The pre-merge field entrance | [`def::entrance`](6_literal/8_field.md#6_literal/8_field::def::entrance), [`lem::rank`](6_literal/8_field.md#6_literal/8_field::lem::rank), [`def::field_output`](6_literal/8_field.md#6_literal/8_field::def::field_output) |
| 6·9 | [6_literal/9_physical.md](6_literal/9_physical.md) | Placing the physical comparisons on a tree | [`def::placement`](6_literal/9_physical.md#6_literal/9_physical::def::placement), [`lem::words`](6_literal/9_physical.md#6_literal/9_physical::lem::words), [`thm::placement`](6_literal/9_physical.md#6_literal/9_physical::thm::placement) |
| 6·10 | [6_literal/10_kernel.md](6_literal/10_kernel.md) | Solving the literal extension problem | [`def::extension_oracles`](6_literal/10_kernel.md#6_literal/10_kernel::def::extension_oracles), [`lem::admission`](6_literal/10_kernel.md#6_literal/10_kernel::lem::admission), [`thm::kernel`](6_literal/10_kernel.md#6_literal/10_kernel::thm::kernel) |
| 7·1 | [7_coefficients/1_products.md](7_coefficients/1_products.md) | Comparing a short list of classical factors | [`def::coordinates`](7_coefficients/1_products.md#7_coefficients/1_products::def::coordinates), [`thm::product`](7_coefficients/1_products.md#7_coefficients/1_products::thm::product) |
| 7·2 | [7_coefficients/2_unipotents.md](7_coefficients/2_unipotents.md) | Characters on small classical subgroups | [`def::weight`](7_coefficients/2_unipotents.md#7_coefficients/2_unipotents::def::weight), [`lem::linear`](7_coefficients/2_unipotents.md#7_coefficients/2_unipotents::lem::linear), [`lem::rank`](7_coefficients/2_unipotents.md#7_coefficients/2_unipotents::lem::rank) |
| 7·3 | [7_coefficients/3_frames.md](7_coefficients/3_frames.md) | Normalizers of supported groups | [`def::support`](7_coefficients/3_frames.md#7_coefficients/3_frames::def::support), [`lem::product`](7_coefficients/3_frames.md#7_coefficients/3_frames::lem::product), [`lem::intersection`](7_coefficients/3_frames.md#7_coefficients/3_frames::lem::intersection) |
| 7·4 | [7_coefficients/4_symbols.md](7_coefficients/4_symbols.md) | Fourth powers of opposite-characteristic weights | [`lem::algebra`](7_coefficients/4_symbols.md#7_coefficients/4_symbols::lem::algebra), [`thm::symbol`](7_coefficients/4_symbols.md#7_coefficients/4_symbols::thm::symbol) |
| 7·5 | [7_coefficients/5_slots.md](7_coefficients/5_slots.md) | Spanning tests on a simple type | [`def::slot`](7_coefficients/5_slots.md#7_coefficients/5_slots::def::slot), [`lem::prepare`](7_coefficients/5_slots.md#7_coefficients/5_slots::lem::prepare), [`lem::whole_fine`](7_coefficients/5_slots.md#7_coefficients/5_slots::lem::whole_fine) |
| 7·6 | [7_coefficients/6_residual.md](7_coefficients/6_residual.md) | Residual groups on one aligned slot | [`def::parts`](7_coefficients/6_residual.md#7_coefficients/6_residual::def::parts), [`def::aligned`](7_coefficients/6_residual.md#7_coefficients/6_residual::def::aligned), [`lem::weights`](7_coefficients/6_residual.md#7_coefficients/6_residual::lem::weights) |
| 7·7 | [7_coefficients/7_heavy.md](7_coefficients/7_heavy.md) | Fixed vectors for defining factors | [`lem::profile`](7_coefficients/7_heavy.md#7_coefficients/7_heavy::lem::profile), [`lem::generation`](7_coefficients/7_heavy.md#7_coefficients/7_heavy::lem::generation), [`cor::coefficients`](7_coefficients/7_heavy.md#7_coefficients/7_heavy::cor::coefficients) |
| 7·8 | [7_coefficients/8_opposite.md](7_coefficients/8_opposite.md) | A full weight from a letter of the witness | [`def::tag`](7_coefficients/8_opposite.md#7_coefficients/8_opposite::def::tag), [`lem::span`](7_coefficients/8_opposite.md#7_coefficients/8_opposite::lem::span) |
| 7·9 | [7_coefficients/9_sweeps.md](7_coefficients/9_sweeps.md) | Comparing auxiliary lists on their actual orbits | [`lem::lists`](7_coefficients/9_sweeps.md#7_coefficients/9_sweeps::lem::lists), [`cor::tagged`](7_coefficients/9_sweeps.md#7_coefficients/9_sweeps::cor::tagged) |
| 7·10 | [7_coefficients/10_centralizer.md](7_coefficients/10_centralizer.md) | A central product and its centralizer | [`def::section`](7_coefficients/10_centralizer.md#7_coefficients/10_centralizer::def::section), [`lem::inner`](7_coefficients/10_centralizer.md#7_coefficients/10_centralizer::lem::inner), [`thm::terminal`](7_coefficients/10_centralizer.md#7_coefficients/10_centralizer::thm::terminal) |
| 7·11 | [7_coefficients/11_tensors.md](7_coefficients/11_tensors.md) | Recovering a linear comparison from the tensor tags | [`lem::readout`](7_coefficients/11_tensors.md#7_coefficients/11_tensors::lem::readout), [`thm::linear`](7_coefficients/11_tensors.md#7_coefficients/11_tensors::thm::linear) |
| 7·12 | [7_coefficients/12_ascent.md](7_coefficients/12_ascent.md) | Successive affine comparisons at an aligned slot | [`lem::simple`](7_coefficients/12_ascent.md#7_coefficients/12_ascent::lem::simple), [`thm::positions`](7_coefficients/12_ascent.md#7_coefficients/12_ascent::thm::positions) |
| 7·13 | [7_coefficients/13_fine.md](7_coefficients/13_fine.md) | The affine comparison used before medium strings | [`cor::fine`](7_coefficients/13_fine.md#7_coefficients/13_fine::cor::fine) |
| 7·14 | [7_coefficients/14_generated.md](7_coefficients/14_generated.md) | Generated fine kernels and medium strings | [`thm::generated`](7_coefficients/14_generated.md#7_coefficients/14_generated::thm::generated), [`thm::strings`](7_coefficients/14_generated.md#7_coefficients/14_generated::thm::strings) |
| 7·15 | [7_coefficients/15_marginal.md](7_coefficients/15_marginal.md) | Elementary layers at retained prefixes | [`def::level`](7_coefficients/15_marginal.md#7_coefficients/15_marginal::def::level), [`lem::copies`](7_coefficients/15_marginal.md#7_coefficients/15_marginal::lem::copies), [`lem::list`](7_coefficients/15_marginal.md#7_coefficients/15_marginal::lem::list) |
| 7·16 | [7_coefficients/16_medium.md](7_coefficients/16_medium.md) | Medium addresses and a compact palette | [`lem::diagonal`](7_coefficients/16_medium.md#7_coefficients/16_medium::lem::diagonal), [`cor::addresses`](7_coefficients/16_medium.md#7_coefficients/16_medium::cor::addresses) |
| 7·17 | [7_coefficients/17_rows.md](7_coefficients/17_rows.md) | Compact rows with a prescribed medium label | [`def::assignment`](7_coefficients/17_rows.md#7_coefficients/17_rows::def::assignment), [`lem::refine`](7_coefficients/17_rows.md#7_coefficients/17_rows::lem::refine), [`thm::rows`](7_coefficients/17_rows.md#7_coefficients/17_rows::thm::rows) |
| 7·18 | [7_coefficients/18_positions.md](7_coefficients/18_positions.md) | Prescribed positions in a compact and a medium coordinate | [`lem::compact`](7_coefficients/18_positions.md#7_coefficients/18_positions::lem::compact), [`thm::positions`](7_coefficients/18_positions.md#7_coefficients/18_positions::thm::positions) |
| 7·19 | [7_coefficients/19_singleton.md](7_coefficients/19_singleton.md) | A single affine comparison with heavy factors | [`thm::singleton`](7_coefficients/19_singleton.md#7_coefficients/19_singleton::thm::singleton) |
| 7·20 | [7_coefficients/20_cost.md](7_coefficients/20_cost.md) | Uniform cost for coefficient comparisons | [`thm::cost`](7_coefficients/20_cost.md#7_coefficients/20_cost::thm::cost) |
| 8·1 | [8_chart/1_frames.md](8_chart/1_frames.md) | Pointwise stabilizers and perfect restrictions | [`def::frame`](8_chart/1_frames.md#8_chart/1_frames::def::frame), [`def::cover`](8_chart/1_frames.md#8_chart/1_frames::def::cover), [`lem::small_permutation`](8_chart/1_frames.md#8_chart/1_frames::lem::small_permutation) |
| 8·2 | [8_chart/2_literature.md](8_chart/2_literature.md) | Classical inputs to the field chart | [`prop::Steinberg_weights`](8_chart/2_literature.md#8_chart/2_literature::prop::Steinberg_weights), [`prop::elementary`](8_chart/2_literature.md#8_chart/2_literature::prop::elementary) |
| 8·3 | [8_chart/3_thin.md](8_chart/3_thin.md) | Small modules and splitting over a field | [`def::thin`](8_chart/3_thin.md#8_chart/3_thin::def::thin), [`lem::signed_maps`](8_chart/3_thin.md#8_chart/3_thin::lem::signed_maps), [`lem::minimal_kernel`](8_chart/3_thin.md#8_chart/3_thin::lem::minimal_kernel) |
| 8·4 | [8_chart/4_extensions.md](8_chart/4_extensions.md) | Extensions of the scalar and of pointwise stabilizers | [`def::splitting`](8_chart/4_extensions.md#8_chart/4_extensions::def::splitting), [`lem::scalar_extensions`](8_chart/4_extensions.md#8_chart/4_extensions::lem::scalar_extensions), [`lem::coefficient_promotion`](8_chart/4_extensions.md#8_chart/4_extensions::lem::coefficient_promotion) |
| 8·5 | [8_chart/5_orbits.md](8_chart/5_orbits.md) | Relative grades of a point orbit | [`def::grades`](8_chart/5_orbits.md#8_chart/5_orbits::def::grades), [`lem::refinement`](8_chart/5_orbits.md#8_chart/5_orbits::lem::refinement), [`lem::strict_drop`](8_chart/5_orbits.md#8_chart/5_orbits::lem::strict_drop) |
| 8·6 | [8_chart/6_radical.md](8_chart/6_radical.md) | A moving simple in a pointwise stabilizer | [`def::radical`](8_chart/6_radical.md#8_chart/6_radical::def::radical), [`lem::generated`](8_chart/6_radical.md#8_chart/6_radical::lem::generated) |
| 8·7 | [8_chart/7_sections.md](8_chart/7_sections.md) | Extending affine data between pointwise stabilizers | [`def::common`](8_chart/7_sections.md#8_chart/7_sections::def::common), [`lem::displacement`](8_chart/7_sections.md#8_chart/7_sections::lem::displacement), [`lem::affine_mark`](8_chart/7_sections.md#8_chart/7_sections::lem::affine_mark), [`lem::extend`](8_chart/7_sections.md#8_chart/7_sections::lem::extend) |
| 8·8 | [8_chart/8_lie.md](8_chart/8_lie.md) | Brackets and powers for a relative interval | [`lem::identities`](8_chart/8_lie.md#8_chart/8_lie::lem::identities), [`def::relative`](8_chart/8_lie.md#8_chart/8_lie::def::relative), [`lem::evaluations`](8_chart/8_lie.md#8_chart/8_lie::lem::evaluations) |
| 8·9 | [8_chart/9_nodes.md](8_chart/9_nodes.md) | The finite family of perfect subgroups | [`def::rank`](8_chart/9_nodes.md#8_chart/9_nodes::def::rank), [`lem::rank_drop`](8_chart/9_nodes.md#8_chart/9_nodes::lem::rank_drop), [`lem::common_terminal`](8_chart/9_nodes.md#8_chart/9_nodes::lem::common_terminal) |
| 8·10 | [8_chart/10_parents.md](8_chart/10_parents.md) | Immediate overgroups and the fixed-scalar interval | [`lem::atom`](8_chart/10_parents.md#8_chart/10_parents::lem::atom), [`lem::immediate`](8_chart/10_parents.md#8_chart/10_parents::lem::immediate), [`lem::defect`](8_chart/10_parents.md#8_chart/10_parents::lem::defect) |
| 8·11 | [8_chart/11_boundaries.md](8_chart/11_boundaries.md) | Joins of parents and a common normal subgroup | [`def::local`](8_chart/11_boundaries.md#8_chart/11_boundaries::def::local), [`lem::parent_count`](8_chart/11_boundaries.md#8_chart/11_boundaries::lem::parent_count), [`thm::boundary_chart`](8_chart/11_boundaries.md#8_chart/11_boundaries::thm::boundary_chart) |
| 8·12 | [8_chart/12_maps.md](8_chart/12_maps.md) | Whole maps, names and movement | [`def::whole_map`](8_chart/12_maps.md#8_chart/12_maps::def::whole_map), [`def::movement`](8_chart/12_maps.md#8_chart/12_maps::def::movement), [`lem::coefficient`](8_chart/12_maps.md#8_chart/12_maps::lem::coefficient) |
| 8·13 | [8_chart/13_tuples.md](8_chart/13_tuples.md) | Passing tuples and the predecessor relation | [`def::tree`](8_chart/13_tuples.md#8_chart/13_tuples::def::tree), [`def::loop`](8_chart/13_tuples.md#8_chart/13_tuples::def::loop), [`lem::root_lift`](8_chart/13_tuples.md#8_chart/13_tuples::lem::root_lift) |
| 8·14 | [8_chart/14_brackets.md](8_chart/14_brackets.md) | Commutator estimates used for the cone | [`def::series`](8_chart/14_brackets.md#8_chart/14_brackets::def::series), [`lem::normals`](8_chart/14_brackets.md#8_chart/14_brackets::lem::normals) |
| 8·15 | [8_chart/15_simplicial.md](8_chart/15_simplicial.md) | Simplices and simultaneous congruences | [`def::simplex`](8_chart/15_simplicial.md#8_chart/15_simplicial::def::simplex), [`def::grid`](8_chart/15_simplicial.md#8_chart/15_simplicial::def::grid), [`lem::grid_choice`](8_chart/15_simplicial.md#8_chart/15_simplicial::lem::grid_choice) |
| 8·16 | [8_chart/16_finite.md](8_chart/16_finite.md) | Finite corrections on a tree | [`def::restriction`](8_chart/16_finite.md#8_chart/16_finite::def::restriction), [`thm::finite_supply`](8_chart/16_finite.md#8_chart/16_finite::thm::finite_supply) |
| 8·17 | [8_chart/17_gauge.md](8_chart/17_gauge.md) | A common commutator bound at each stage | [`def::flat`](8_chart/17_gauge.md#8_chart/17_gauge::def::flat), [`def::parameters`](8_chart/17_gauge.md#8_chart/17_gauge::def::parameters), [`thm::gauge`](8_chart/17_gauge.md#8_chart/17_gauge::thm::gauge) |
| 8·18 | [8_chart/18_free.md](8_chart/18_free.md) | One word per node in a common free group | [`def::diagram`](8_chart/18_free.md#8_chart/18_free::def::diagram), [`def::edges`](8_chart/18_free.md#8_chart/18_free::def::edges), [`lem::descent`](8_chart/18_free.md#8_chart/18_free::lem::descent) |
| 8·19 | [8_chart/19_intervals.md](8_chart/19_intervals.md) | The rank of a common descendant | [`def::chain`](8_chart/19_intervals.md#8_chart/19_intervals::def::chain), [`lem::meet`](8_chart/19_intervals.md#8_chart/19_intervals::lem::meet), [`cor::modular`](8_chart/19_intervals.md#8_chart/19_intervals::cor::modular) |
| 8·20 | [8_chart/20_correction.md](8_chart/20_correction.md) | Correction along two chains of nodes | [`def::allowance`](8_chart/20_correction.md#8_chart/20_correction::def::allowance), [`lem::centers`](8_chart/20_correction.md#8_chart/20_correction::lem::centers), [`thm::correction`](8_chart/20_correction.md#8_chart/20_correction::thm::correction) |
| 9·1 | [9_flags/1_interval.md](9_flags/1_interval.md) | Flag chains and paired subspaces | [`def::chains`](9_flags/1_interval.md#9_flags/1_interval::def::chains), [`lem::comparison`](9_flags/1_interval.md#9_flags/1_interval::lem::comparison), [`lem::shift`](9_flags/1_interval.md#9_flags/1_interval::lem::shift) |
| 9·2 | [9_flags/2_matching.md](9_flags/2_matching.md) | Signed laws on partial matchings | [`lem::neighbors`](9_flags/2_matching.md#9_flags/2_matching::lem::neighbors), [`lem::signed`](9_flags/2_matching.md#9_flags/2_matching::lem::signed) |
| 9·3 | [9_flags/3_gram.md](9_flags/3_gram.md) | Linear functionals on the paired placement locus | [`def::functions`](9_flags/3_gram.md#9_flags/3_gram::def::functions), [`cor::placements`](9_flags/3_gram.md#9_flags/3_gram::cor::placements) |
| 9·4 | [9_flags/4_injections.md](9_flags/4_injections.md) | Operators on prime-coordinate moments | [`def::moment`](9_flags/4_injections.md#9_flags/4_injections::def::moment), [`lem::operators`](9_flags/4_injections.md#9_flags/4_injections::lem::operators) |
| 9·5 | [9_flags/5_cycles.md](9_flags/5_cycles.md) | Coprime cycles on finite coefficient groups | [`def::width`](9_flags/5_cycles.md#9_flags/5_cycles::def::width), [`lem::exact`](9_flags/5_cycles.md#9_flags/5_cycles::lem::exact), [`lem::controlled_shears`](9_flags/5_cycles.md#9_flags/5_cycles::lem::controlled_shears) |
| 9·6 | [9_flags/6_names.md](9_flags/6_names.md) | Affine coordinates on genuine subgroups | [`def::name`](9_flags/6_names.md#9_flags/6_names::def::name), [`lem::cut`](9_flags/6_names.md#9_flags/6_names::lem::cut), [`lem::exchange`](9_flags/6_names.md#9_flags/6_names::lem::exchange) |
| 9·7 | [9_flags/7_witness.md](9_flags/7_witness.md) | Joint affine witnesses on partial marks | [`def::support`](9_flags/7_witness.md#9_flags/7_witness::def::support), [`lem::affine_origin`](9_flags/7_witness.md#9_flags/7_witness::lem::affine_origin), [`lem::deletions`](9_flags/7_witness.md#9_flags/7_witness::lem::deletions) |
| 9·8 | [9_flags/8_multiview.md](9_flags/8_multiview.md) | Relations among products of linear subspaces | [`lem::independent`](9_flags/8_multiview.md#9_flags/8_multiview::lem::independent), [`lem::slots`](9_flags/8_multiview.md#9_flags/8_multiview::lem::slots) |
| 9·9 | [9_flags/9_covering.md](9_flags/9_covering.md) | A simultaneous cover by additive differences | [`def::differences`](9_flags/9_covering.md#9_flags/9_covering::def::differences), [`lem::tails`](9_flags/9_covering.md#9_flags/9_covering::lem::tails), [`lem::cover`](9_flags/9_covering.md#9_flags/9_covering::lem::cover) |
| 9·10 | [9_flags/10_type.md](9_flags/10_type.md) | Field type and induction through a cut | [`def::field_type`](9_flags/10_type.md#9_flags/10_type::def::field_type), [`lem::type_rules`](9_flags/10_type.md#9_flags/10_type::lem::type_rules), [`lem::coprime`](9_flags/10_type.md#9_flags/10_type::lem::coprime) |
| 9·11 | [9_flags/11_promotion.md](9_flags/11_promotion.md) | Disjoint rotations and pure degree | [`def::probe`](9_flags/11_promotion.md#9_flags/11_promotion::def::probe), [`lem::rotation_degree`](9_flags/11_promotion.md#9_flags/11_promotion::lem::rotation_degree), [`cor::width_degree`](9_flags/11_promotion.md#9_flags/11_promotion::cor::width_degree) |
| 9·12 | [9_flags/12_chains.md](9_flags/12_chains.md) | Horizontal chains and the order of the two flag arguments | [`def::transition`](9_flags/12_chains.md#9_flags/12_chains::def::transition), [`def::vertical`](9_flags/12_chains.md#9_flags/12_chains::def::vertical), [`lem::join_contraction`](9_flags/12_chains.md#9_flags/12_chains::lem::join_contraction) |
| 9·13 | [9_flags/13_arrays.md](9_flags/13_arrays.md) | Flag operators and one unrestricted array | [`def::measures`](9_flags/13_arrays.md#9_flags/13_arrays::def::measures), [`thm::presentation`](9_flags/13_arrays.md#9_flags/13_arrays::thm::presentation) |
| 9·14 | [9_flags/14_rows.md](9_flags/14_rows.md) | Homogeneous rows of a single exposure | [`def::exposure`](9_flags/14_rows.md#9_flags/14_rows::def::exposure), [`def::row_condition`](9_flags/14_rows.md#9_flags/14_rows::def::row_condition), [`lem::residual`](9_flags/14_rows.md#9_flags/14_rows::lem::residual) |
| 9·15 | [9_flags/15_shifts.md](9_flags/15_shifts.md) | Two independent signs and many invisible probes | [`def::invisible`](9_flags/15_shifts.md#9_flags/15_shifts::def::invisible), [`lem::shears`](9_flags/15_shifts.md#9_flags/15_shifts::lem::shears), [`thm::plane_test`](9_flags/15_shifts.md#9_flags/15_shifts::thm::plane_test) |
| 9·16 | [9_flags/16_avoidance.md](9_flags/16_avoidance.md) | Avoidance in a relative quotient | [`def::relative`](9_flags/16_avoidance.md#9_flags/16_avoidance::def::relative), [`thm::avoidance`](9_flags/16_avoidance.md#9_flags/16_avoidance::thm::avoidance) |
| 9·17 | [9_flags/17_private.md](9_flags/17_private.md) | Width on kernel coinvariants | [`def::stationary`](9_flags/17_private.md#9_flags/17_private::def::stationary), [`lem::alignment`](9_flags/17_private.md#9_flags/17_private::lem::alignment), [`lem::columns`](9_flags/17_private.md#9_flags/17_private::lem::columns), [`thm::private_width`](9_flags/17_private.md#9_flags/17_private::thm::private_width) |
| 9·18 | [9_flags/18_pairs.md](9_flags/18_pairs.md) | Width modulo the original stars | [`def::coverage`](9_flags/18_pairs.md#9_flags/18_pairs::def::coverage), [`thm::star_width`](9_flags/18_pairs.md#9_flags/18_pairs::thm::star_width) |
| 9·19 | [9_flags/19_lifts.md](9_flags/19_lifts.md) | Universal starts and the exact decorated interval | [`def::source`](9_flags/19_lifts.md#9_flags/19_lifts::def::source), [`thm::retention`](9_flags/19_lifts.md#9_flags/19_lifts::thm::retention), [`cor::transport`](9_flags/19_lifts.md#9_flags/19_lifts::cor::transport) |
| 9·20 | [9_flags/20_moments.md](9_flags/20_moments.md) | Exactness of ordinary moment systems | [`def::cutoff`](9_flags/20_moments.md#9_flags/20_moments::def::cutoff), [`thm::test`](9_flags/20_moments.md#9_flags/20_moments::thm::test), [`cor::ordinary`](9_flags/20_moments.md#9_flags/20_moments::cor::ordinary) |
| 9·21 | [9_flags/21_normalizer.md](9_flags/21_normalizer.md) | Normalizers and stable coefficients at a fixed vertex | [`lem::persistence`](9_flags/21_normalizer.md#9_flags/21_normalizer::lem::persistence), [`def::intermediate`](9_flags/21_normalizer.md#9_flags/21_normalizer::def::intermediate), [`lem::fixed_vertex`](9_flags/21_normalizer.md#9_flags/21_normalizer::lem::fixed_vertex) |
| 10·1 | [10_horizontal/1_obstruction.md](10_horizontal/1_obstruction.md) | The obstruction to a common prescription | [`def::active`](10_horizontal/1_obstruction.md#10_horizontal/1_obstruction::def::active), [`lem::pointing`](10_horizontal/1_obstruction.md#10_horizontal/1_obstruction::lem::pointing), [`thm::compatibility`](10_horizontal/1_obstruction.md#10_horizontal/1_obstruction::thm::compatibility) |
| 10·2 | [10_horizontal/2_letters.md](10_horizontal/2_letters.md) | Actual placements and a single simple quotient | [`def::pure_interval`](10_horizontal/2_letters.md#10_horizontal/2_letters::def::pure_interval), [`lem::evaluation`](10_horizontal/2_letters.md#10_horizontal/2_letters::lem::evaluation), [`lem::regeneration`](10_horizontal/2_letters.md#10_horizontal/2_letters::lem::regeneration) |
| 10·3 | [10_horizontal/3_pure.md](10_horizontal/3_pure.md) | Positive transitions for pure degree | [`thm::pure_transfer`](10_horizontal/3_pure.md#10_horizontal/3_pure::thm::pure_transfer), [`cor::partial_transfer`](10_horizontal/3_pure.md#10_horizontal/3_pure::cor::partial_transfer) |
| 10·4 | [10_horizontal/4_ordinary.md](10_horizontal/4_ordinary.md) | Projection to ordinary signed flags | [`def::bounds`](10_horizontal/4_ordinary.md#10_horizontal/4_ordinary::def::bounds), [`lem::threshold`](10_horizontal/4_ordinary.md#10_horizontal/4_ordinary::lem::threshold), [`thm::ordinary_transfer`](10_horizontal/4_ordinary.md#10_horizontal/4_ordinary::thm::ordinary_transfer) |
| 10·5 | [10_horizontal/5_germs.md](10_horizontal/5_germs.md) | Germs of actual occurrences | [`def::germ`](10_horizontal/5_germs.md#10_horizontal/5_germs::def::germ), [`lem::predecessors`](10_horizontal/5_germs.md#10_horizontal/5_germs::lem::predecessors), [`thm::first_lists`](10_horizontal/5_germs.md#10_horizontal/5_germs::thm::first_lists) |
| 10·6 | [10_horizontal/6_zero.md](10_horizontal/6_zero.md) | Simultaneous zero conditions on one scalar | [`def::joint`](10_horizontal/6_zero.md#10_horizontal/6_zero::def::joint), [`lem::readings`](10_horizontal/6_zero.md#10_horizontal/6_zero::lem::readings), [`lem::activation`](10_horizontal/6_zero.md#10_horizontal/6_zero::lem::activation) |
| 10·7 | [10_horizontal/7_activation.md](10_horizontal/7_activation.md) | Width of cohomology on literal first lists | [`def::line`](10_horizontal/7_activation.md#10_horizontal/7_activation::def::line), [`def::diagram`](10_horizontal/7_activation.md#10_horizontal/7_activation::def::diagram), [`thm::cohomology`](10_horizontal/7_activation.md#10_horizontal/7_activation::thm::cohomology) |
| 10·8 | [10_horizontal/8_systems.md](10_horizontal/8_systems.md) | The literal and active first-list systems | [`def::literal`](10_horizontal/8_systems.md#10_horizontal/8_systems::def::literal), [`lem::first_diagrams`](10_horizontal/8_systems.md#10_horizontal/8_systems::lem::first_diagrams), [`cor::both_bounds`](10_horizontal/8_systems.md#10_horizontal/8_systems::cor::both_bounds) |
| 10·9 | [10_horizontal/9_affine.md](10_horizontal/9_affine.md) | Activation of the two kernels and the final transition | [`def::cost`](10_horizontal/9_affine.md#10_horizontal/9_affine::def::cost), [`thm::positive_transfer`](10_horizontal/9_affine.md#10_horizontal/9_affine::thm::positive_transfer) |
| 10·10 | [10_horizontal/10_exposure.md](10_horizontal/10_exposure.md) | One abelian exposure | [`def::rate`](10_horizontal/10_exposure.md#10_horizontal/10_exposure::def::rate), [`lem::next`](10_horizontal/10_exposure.md#10_horizontal/10_exposure::lem::next), [`cor::total_output`](10_horizontal/10_exposure.md#10_horizontal/10_exposure::cor::total_output) |
| 11·1 | [11_return/1_sizes.md](11_return/1_sizes.md) | Which classical groups survive a restriction | [`lem::minimal`](11_return/1_sizes.md#11_return/1_sizes::lem::minimal), [`lem::margins`](11_return/1_sizes.md#11_return/1_sizes::lem::margins), [`lem::retained`](11_return/1_sizes.md#11_return/1_sizes::lem::retained) |
| 11·2 | [11_return/2_labels.md](11_return/2_labels.md) | Old matrix labels on a later field block | [`def::letters`](11_return/2_labels.md#11_return/2_labels::def::letters), [`lem::broad`](11_return/2_labels.md#11_return/2_labels::lem::broad), [`lem::word`](11_return/2_labels.md#11_return/2_labels::lem::word) |
| 11·3 | [11_return/3_lift.md](11_return/3_lift.md) | Transferring cycle support between actual lifts | [`def::width`](11_return/3_lift.md#11_return/3_lift::def::width), [`lem::flags`](11_return/3_lift.md#11_return/3_lift::lem::flags), [`thm::change`](11_return/3_lift.md#11_return/3_lift::thm::change) |
| 11·4 | [11_return/4_system.md](11_return/4_system.md) | The actual groups at a field comparison | [`def::side`](11_return/4_system.md#11_return/4_system::def::side), [`lem::compatible`](11_return/4_system.md#11_return/4_system::lem::compatible) |
| 11·5 | [11_return/5_measured.md](11_return/5_measured.md) | The two measured actions and their original readings | [`def::plane`](11_return/5_measured.md#11_return/5_measured::def::plane), [`def::query`](11_return/5_measured.md#11_return/5_measured::def::query), [`lem::raw`](11_return/5_measured.md#11_return/5_measured::lem::raw) |
| 11·6 | [11_return/6_marked.md](11_return/6_marked.md) | Spanning by subsets selected by classical labels | [`lem::outer`](11_return/6_marked.md#11_return/6_marked::lem::outer), [`thm::marked`](11_return/6_marked.md#11_return/6_marked::thm::marked) |
| 11·7 | [11_return/7_decorated.md](11_return/7_decorated.md) | The original pin and one simultaneous correcting map | [`def::pin`](11_return/7_decorated.md#11_return/7_decorated::def::pin), [`lem::prefix`](11_return/7_decorated.md#11_return/7_decorated::lem::prefix), [`thm::coverage`](11_return/7_decorated.md#11_return/7_decorated::thm::coverage) |
| 11·8 | [11_return/8_stars.md](11_return/8_stars.md) | Width of the stationary return and progress of both subset operations | [`lem::width`](11_return/8_stars.md#11_return/8_stars::lem::width), [`lem::ranks`](11_return/8_stars.md#11_return/8_stars::lem::ranks), [`lem::progress`](11_return/8_stars.md#11_return/8_stars::lem::progress) |
| 11·9 | [11_return/9_ordered.md](11_return/9_ordered.md) | Earlier affine equations on their own references | [`def::reference`](11_return/9_ordered.md#11_return/9_ordered::def::reference), [`thm::ordered`](11_return/9_ordered.md#11_return/9_ordered::thm::ordered) |
| 11·10 | [11_return/10_dispatch.md](11_return/10_dispatch.md) | Predetermined list lengths and the field operation | [`def::budget`](11_return/10_dispatch.md#11_return/10_dispatch::def::budget), [`def::charge`](11_return/10_dispatch.md#11_return/10_dispatch::def::charge), [`thm::field_output`](11_return/10_dispatch.md#11_return/10_dispatch::thm::field_output) |
| 12·1 | [12_paths/1_model.md](12_paths/1_model.md) | The two trees at one field entrance | [`def::entrance`](12_paths/1_model.md#12_paths/1_model::def::entrance), [`def::blocks`](12_paths/1_model.md#12_paths/1_model::def::blocks), [`lem::increment`](12_paths/1_model.md#12_paths/1_model::lem::increment) |
| 12·2 | [12_paths/2_schedule.md](12_paths/2_schedule.md) | Occurrences of maps along the address path | [`def::birth`](12_paths/2_schedule.md#12_paths/2_schedule::def::birth), [`lem::separation`](12_paths/2_schedule.md#12_paths/2_schedule::lem::separation), [`lem::root`](12_paths/2_schedule.md#12_paths/2_schedule::lem::root) |
| 12·3 | [12_paths/3_scope.md](12_paths/3_scope.md) | Restrictions and the image of a witness | [`def::stages`](12_paths/3_scope.md#12_paths/3_scope::def::stages), [`lem::order`](12_paths/3_scope.md#12_paths/3_scope::lem::order), [`lem::image`](12_paths/3_scope.md#12_paths/3_scope::lem::image) |
| 12·4 | [12_paths/4_differences.md](12_paths/4_differences.md) | The attainable differences on one source | [`def::homogeneous`](12_paths/4_differences.md#12_paths/4_differences::def::homogeneous), [`lem::composition`](12_paths/4_differences.md#12_paths/4_differences::lem::composition), [`lem::free`](12_paths/4_differences.md#12_paths/4_differences::lem::free) |
| 12·5 | [12_paths/5_conditional.md](12_paths/5_conditional.md) | Conditional cost of a fresh record | [`def::support`](12_paths/5_conditional.md#12_paths/5_conditional::def::support), [`lem::fresh`](12_paths/5_conditional.md#12_paths/5_conditional::lem::fresh), [`cor::repeat`](12_paths/5_conditional.md#12_paths/5_conditional::cor::repeat) |
| 12·6 | [12_paths/6_visibility.md](12_paths/6_visibility.md) | Repeated tests of signed spaces | [`lem::mark`](12_paths/6_visibility.md#12_paths/6_visibility::lem::mark), [`lem::action`](12_paths/6_visibility.md#12_paths/6_visibility::lem::action), [`lem::count`](12_paths/6_visibility.md#12_paths/6_visibility::lem::count) |
| 12·7 | [12_paths/7_locality.md](12_paths/7_locality.md) | The locality induction | [`def::radii`](12_paths/7_locality.md#12_paths/7_locality::def::radii), [`thm::local`](12_paths/7_locality.md#12_paths/7_locality::thm::local) |
| 12·8 | [12_paths/8_rates.md](12_paths/8_rates.md) | The logarithmic allowance for one comparison | [`def::scale`](12_paths/8_rates.md#12_paths/8_rates::def::scale), [`lem::depth`](12_paths/8_rates.md#12_paths/8_rates::lem::depth), [`thm::allowance`](12_paths/8_rates.md#12_paths/8_rates::thm::allowance) |
| 12·9 | [12_paths/9_components.md](12_paths/9_components.md) | Genuine operating transports at a measured comparison | [`def::actual`](12_paths/9_components.md#12_paths/9_components::def::actual), [`def::index`](12_paths/9_components.md#12_paths/9_components::def::index), [`lem::other`](12_paths/9_components.md#12_paths/9_components::lem::other) |
| 12·10 | [12_paths/10_addresses.md](12_paths/10_addresses.md) | The physical tree after taking orbits | [`def::points`](12_paths/10_addresses.md#12_paths/10_addresses::def::points), [`lem::labels`](12_paths/10_addresses.md#12_paths/10_addresses::lem::labels) |
| 12·11 | [12_paths/11_recovery.md](12_paths/11_recovery.md) | Recognizing the root output on the original domains | [`def::length`](12_paths/11_recovery.md#12_paths/11_recovery::def::length), [`lem::decode`](12_paths/11_recovery.md#12_paths/11_recovery::lem::decode), [`thm::recognize`](12_paths/11_recovery.md#12_paths/11_recovery::thm::recognize) |
| 12·12 | [12_paths/12_entry.md](12_paths/12_entry.md) | Returning the row bound to the field calculation | [`thm::rows`](12_paths/12_entry.md#12_paths/12_entry::thm::rows), [`cor::operation`](12_paths/12_entry.md#12_paths/12_entry::cor::operation) |
| 13·1 | [13_assembly/1_scale.md](13_assembly/1_scale.md) | One choice of scale for every comparison | [`def::parameters`](13_assembly/1_scale.md#13_assembly/1_scale::def::parameters), [`lem::absorption`](13_assembly/1_scale.md#13_assembly/1_scale::lem::absorption), [`cor::lengths`](13_assembly/1_scale.md#13_assembly/1_scale::cor::lengths) |
| 13·2 | [13_assembly/2_calls.md](13_assembly/2_calls.md) | Solving the comparison required at small alternating degree | [`lem::terminal`](13_assembly/2_calls.md#13_assembly/2_calls::lem::terminal), [`cor::exit`](13_assembly/2_calls.md#13_assembly/2_calls::cor::exit) |
| 13·3 | [13_assembly/3_theorem.md](13_assembly/3_theorem.md) | A deterministic time bound for graph isomorphism | [`thm::isomorphism`](13_assembly/3_theorem.md#13_assembly/3_theorem::thm::isomorphism) |

## Dependencies

An arrow goes from a prerequisite to a module citing it. The diagram shows the transitive reduction of the 1,156 distinct cross-module pairs, including bibliographic references. All 183 modules are present. The same paths of dependence can be followed through the explicit links in the text.

```mermaid
flowchart TD
    p0["R references"]
    p1["1·1 model"]
    p2["1·2 groups"]
    p3["1·3 kernel"]
    p4["1·4 classical"]
    p5["1·5 cycles"]
    p6["1·6 primitive"]
    p7["1·7 mixed"]
    p8["1·8 linear"]
    p9["1·9 triples"]
    p10["1·10 residual"]
    p11["1·11 implicit"]
    p12["2·1 ports"]
    p13["2·2 encodings"]
    p14["2·3 axes"]
    p15["2·4 palette"]
    p16["2·5 tests"]
    p17["2·6 packing"]
    p18["2·7 rounds"]
    p19["2·8 neighborhoods"]
    p20["2·9 scalar"]
    p21["2·10 decoding"]
    p22["2·11 anchor"]
    p23["2·12 smoothing"]
    p24["2·13 partitions"]
    p25["2·14 exchange"]
    p26["2·15 patterns"]
    p27["2·16 decoration"]
    p28["2·17 completion"]
    p29["2·18 sites"]
    p30["2·19 growth"]
    p31["2·20 closure"]
    p32["2·21 host"]
    p33["2·22 dense"]
    p34["2·23 local"]
    p35["2·24 recursion"]
    p36["2·25 graph"]
    p37["3·1 model"]
    p38["3·2 records"]
    p39["3·3 paths"]
    p40["3·4 products"]
    p41["3·5 hall"]
    p42["3·6 contracts"]
    p43["3·7 cover"]
    p44["4·1 parameters"]
    p45["4·2 geometry"]
    p46["4·3 windows"]
    p47["4·4 cosets"]
    p48["4·5 dimension"]
    p49["4·6 adjoint"]
    p50["4·7 objects"]
    p51["4·8 spans"]
    p52["4·9 graphs"]
    p53["4·10 growth"]
    p54["4·11 entropy"]
    p55["4·12 periods"]
    p56["4·13 density"]
    p57["4·14 cells"]
    p58["4·15 detection"]
    p59["4·16 corrections"]
    p60["4·17 phases"]
    p61["4·18 readings"]
    p62["4·19 reductions"]
    p63["4·20 matrix"]
    p64["5·1 residual"]
    p65["5·2 retained"]
    p66["5·3 auxiliary"]
    p67["5·4 mixed"]
    p68["5·5 charts"]
    p69["5·6 series"]
    p70["5·7 progress"]
    p71["5·8 above"]
    p72["5·9 links"]
    p73["5·10 exhaustion"]
    p74["5·11 second"]
    p75["5·12 controllers"]
    p76["5·13 stars"]
    p77["6·1 prefix"]
    p78["6·2 affine"]
    p79["6·3 packets"]
    p80["6·4 frames"]
    p81["6·5 proper"]
    p82["6·6 links"]
    p83["6·7 state"]
    p84["6·8 field"]
    p85["6·9 physical"]
    p86["6·10 kernel"]
    p87["7·1 products"]
    p88["7·2 unipotents"]
    p89["7·3 frames"]
    p90["7·4 symbols"]
    p91["7·5 slots"]
    p92["7·6 residual"]
    p93["7·7 heavy"]
    p94["7·8 opposite"]
    p95["7·9 sweeps"]
    p96["7·10 centralizer"]
    p97["7·11 tensors"]
    p98["7·12 ascent"]
    p99["7·13 fine"]
    p100["7·14 generated"]
    p101["7·15 marginal"]
    p102["7·16 medium"]
    p103["7·17 rows"]
    p104["7·18 positions"]
    p105["7·19 singleton"]
    p106["7·20 cost"]
    p107["8·1 frames"]
    p108["8·2 literature"]
    p109["8·3 thin"]
    p110["8·4 extensions"]
    p111["8·5 orbits"]
    p112["8·6 radical"]
    p113["8·7 sections"]
    p114["8·8 lie"]
    p115["8·9 nodes"]
    p116["8·10 parents"]
    p117["8·11 boundaries"]
    p118["8·12 maps"]
    p119["8·13 tuples"]
    p120["8·14 brackets"]
    p121["8·15 simplicial"]
    p122["8·16 finite"]
    p123["8·17 gauge"]
    p124["8·18 free"]
    p125["8·19 intervals"]
    p126["8·20 correction"]
    p127["9·1 interval"]
    p128["9·2 matching"]
    p129["9·3 gram"]
    p130["9·4 injections"]
    p131["9·5 cycles"]
    p132["9·6 names"]
    p133["9·7 witness"]
    p134["9·8 multiview"]
    p135["9·9 covering"]
    p136["9·10 type"]
    p137["9·11 promotion"]
    p138["9·12 chains"]
    p139["9·13 arrays"]
    p140["9·14 rows"]
    p141["9·15 shifts"]
    p142["9·16 avoidance"]
    p143["9·17 private"]
    p144["9·18 pairs"]
    p145["9·19 lifts"]
    p146["9·20 moments"]
    p147["9·21 normalizer"]
    p148["10·1 obstruction"]
    p149["10·2 letters"]
    p150["10·3 pure"]
    p151["10·4 ordinary"]
    p152["10·5 germs"]
    p153["10·6 zero"]
    p154["10·7 activation"]
    p155["10·8 systems"]
    p156["10·9 affine"]
    p157["10·10 exposure"]
    p158["11·1 sizes"]
    p159["11·2 labels"]
    p160["11·3 lift"]
    p161["11·4 system"]
    p162["11·5 measured"]
    p163["11·6 marked"]
    p164["11·7 decorated"]
    p165["11·8 stars"]
    p166["11·9 ordered"]
    p167["11·10 dispatch"]
    p168["12·1 model"]
    p169["12·2 schedule"]
    p170["12·3 scope"]
    p171["12·4 differences"]
    p172["12·5 conditional"]
    p173["12·6 visibility"]
    p174["12·7 locality"]
    p175["12·8 rates"]
    p176["12·9 components"]
    p177["12·10 addresses"]
    p178["12·11 recovery"]
    p179["12·12 entry"]
    p180["13·1 scale"]
    p181["13·2 calls"]
    p182["13·3 theorem"]
    p0 --> p1 & p9 & p54 & p107 & p108 & p128 & p129 & p134
    p1 --> p2 & p3 & p12 & p44 & p87
    p2 --> p4 & p13 & p37
    p3 --> p181
    p4 --> p5 & p6 & p45 & p88
    p5 --> p8 & p10
    p6 --> p7 & p10 & p14 & p68
    p7 --> p8 & p65
    p8 --> p11 & p39 & p43
    p9 --> p10 & p11 & p12 & p69
    p10 --> p42 & p64 & p158
    p11 --> p67
    p12 --> p13 & p180
    p13 --> p14 & p15
    p14 --> p16
    p15 --> p19
    p16 --> p17
    p17 --> p18
    p18 --> p35
    p19 --> p20
    p20 --> p21 & p22
    p21 --> p34
    p22 --> p23
    p23 --> p24
    p24 --> p25
    p25 --> p26
    p26 --> p27
    p27 --> p28
    p28 --> p29
    p29 --> p30
    p30 --> p31
    p31 --> p32
    p32 --> p33
    p33 --> p34
    p34 --> p35
    p35 --> p36
    p36 --> p182
    p37 --> p38 & p40
    p38 --> p39 & p41
    p39 --> p69 & p83
    p40 --> p41 & p77
    p41 --> p85
    p42 --> p43 & p77 & p95
    p43 --> p83 & p91
    p44 --> p48 & p64
    p45 --> p46 & p49 & p68
    p46 --> p47
    p47 --> p51 & p61
    p48 --> p49
    p49 --> p50
    p50 --> p51 & p59
    p51 --> p52
    p52 --> p53
    p53 --> p56
    p54 --> p55
    p55 --> p56
    p56 --> p57
    p57 --> p58
    p58 --> p62
    p59 --> p60 & p61
    p60 --> p62
    p61 --> p62
    p62 --> p63
    p63 --> p65
    p64 --> p65
    p65 --> p66 & p95
    p66 --> p67 & p71
    p67 --> p77 & p99
    p68 --> p69 & p81
    p69 --> p70
    p70 --> p71
    p71 --> p72
    p72 --> p73
    p73 --> p74
    p74 --> p75
    p75 --> p76
    p76 --> p100 & p180
    p77 --> p78
    p78 --> p79
    p79 --> p80
    p80 --> p81
    p81 --> p82
    p82 --> p83
    p83 --> p84 & p100
    p84 --> p85 & p161
    p85 --> p86 & p162
    p86 --> p181
    p87 --> p96
    p88 --> p89 & p90
    p89 --> p93
    p90 --> p94
    p91 --> p92 & p96
    p92 --> p93
    p93 --> p94
    p94 --> p97
    p95 --> p96
    p96 --> p97
    p97 --> p98
    p98 --> p99
    p99 --> p100 & p101
    p100 --> p102
    p101 --> p103
    p102 --> p103
    p103 --> p104
    p104 --> p105
    p105 --> p106
    p106 --> p181
    p107 --> p109 & p120 & p127 & p130 & p131
    p108 --> p109 & p137
    p109 --> p110 & p111 & p112
    p110 --> p117 & p132
    p111 --> p114 & p115 & p140 & p159
    p112 --> p113 & p114
    p113 --> p117 & p133
    p114 --> p116
    p115 --> p116
    p116 --> p117 & p118 & p132
    p117 --> p119 & p125
    p118 --> p119
    p119 --> p122 & p168
    p120 --> p121 & p122
    p121 --> p124
    p122 --> p123
    p123 --> p124
    p124 --> p126
    p125 --> p126 & p168
    p126 --> p169
    p127 --> p138 & p145
    p128 --> p147
    p129 --> p130
    p130 --> p146
    p131 --> p136
    p132 --> p133 & p143
    p133 --> p144 & p145
    p134 --> p135
    p135 --> p139
    p136 --> p137 & p139 & p146 & p147 & p149
    p137 --> p141 & p154
    p138 --> p148
    p139 --> p141 & p143
    p140 --> p141 & p143 & p148 & p162
    p141 --> p142
    p142 --> p151
    p143 --> p144 & p153
    p144 --> p164
    p145 --> p146 & p147 & p148
    p146 --> p150
    p147 --> p150
    p148 --> p149 & p152
    p149 --> p150
    p150 --> p151
    p151 --> p155
    p152 --> p153
    p153 --> p154
    p154 --> p155
    p155 --> p156
    p156 --> p157
    p157 --> p173
    p158 --> p159 & p160 & p161
    p159 --> p162 & p168
    p160 --> p165
    p161 --> p162
    p162 --> p163 & p164 & p176
    p163 --> p165
    p164 --> p165
    p165 --> p166
    p166 --> p167
    p167 --> p179
    p168 --> p169 & p176
    p169 --> p170 & p172
    p170 --> p171
    p171 --> p173
    p172 --> p173
    p173 --> p174
    p174 --> p175
    p175 --> p177
    p176 --> p177
    p177 --> p178
    p178 --> p179
    p179 --> p180
    p180 --> p181
    p181 --> p182
```
