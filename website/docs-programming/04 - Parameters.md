<!-- Generated from Z3Prover/z3 release z3-5.5.0. Do not edit manually. -->

Z3 Options

## Global Parameters

 Parameter | Type | Description | Default
 ----------|------|-------------|--------
auto_config | bool  |  use heuristics to automatically select solver and configure it | true
ctrl_c | bool  |  enable interrupts from ctrl-c | true
debug_ref_count | bool  |  debug support for AST reference counting | false
dot_proof_file | string  |  file in which to output graphical proofs | proof.dot
dump_models | bool  |  dump models whenever check-sat returns sat | false
encoding | string  |  string encoding used internally: unicode|bmp|ascii | unicode
memory_high_watermark | unsigned int  |  set high watermark for memory consumption (in bytes), if 0 then there is no limit | 0
memory_high_watermark_mb | unsigned int  |  set high watermark for memory consumption (in megabytes), if 0 then there is no limit | 0
memory_max_alloc_count | unsigned int  |  set hard upper limit for memory allocations, if 0 then there is no limit | 0
memory_max_size | unsigned int  |  set hard upper limit for memory consumption (in megabytes), if 0 then there is no limit | 0
model | bool  |  model generation for solvers, this parameter can be overwritten when creating a solver | true
model_validate | bool  |  validate models produced by solvers | false
proof | bool  |  proof generation, it must be enabled when the Z3 context is created | false
rlimit | unsigned int  |  default resource limit used for solvers. Unrestricted when set to 0. | 0
smtlib2_compliant | bool  |  enable/disable SMT-LIB 2.0 compliance | false
stats | bool  |  enable/disable statistics | false
suppress_platform_verbose | bool  |  suppress memory and time information from verbose output | false
timeout | unsigned int  |  (default: infty) timeout in milliseconds. | 4294967295
trace | bool  |  trace generation for VCC | false
trace_file_name | string  |  trace out file name (see option 'trace') | z3.log
type_check | bool  |  type checker (alias for well_sorted_check) | true
unsat_core | bool  |  unsat-core generation for solvers, this parameter can be overwritten when creating a solver, not every solver in Z3 supports unsat core generation | false
verbose | unsigned int  |  be verbose, where the value is the verbosity level | 0
warning | bool  |  enable/disable warning messages | true
well_sorted_check | bool  |  type checker | false

## pi

pattern inference (heuristics) for universal formulas (without annotation)

 Parameter | Type | Description | Default
 ----------|------|-------------|--------
arith | unsigned int  |  0 - do not infer patterns with arithmetic terms, 1 - use patterns with arithmetic terms if there is no other pattern, 2 - always use patterns with arithmetic terms | 1
arith_weight | unsigned int  |  default weight for quantifiers where the only available pattern has nested arithmetic terms | 5
avoid_skolems | bool  |  avoid skolem functions when computing patterns | true
block_loop_patterns | bool  |  block looping patterns during pattern inference | true
decompose_patterns | bool  |  allow decomposition of patterns into multipatterns | true
enabled | bool  |  enable a heuristic to infer patterns, when they are not provided | true
max_multi_patterns | unsigned int  |  when patterns are not provided, the prover uses a heuristic to infer them, this option sets the threshold on the number of extra multi-patterns that can be created; by default, the prover creates at most one multi-pattern when there is no unary pattern | 0
non_nested_arith_weight | unsigned int  |  default weight for quantifiers where the only available pattern has non nested arithmetic terms | 10
pull_quantifiers | bool  |  pull nested quantifiers, if no pattern was found | true
use_database | bool  |  use pattern database | false
warnings | bool  |  enable/disable warning messages in the pattern inference module | false

## tactic

tactic parameters

 Parameter | Type | Description | Default
 ----------|------|-------------|--------
blast_term_ite.max_inflation | unsigned int  |  multiplicative factor of initial term size. | 4294967295
blast_term_ite.max_steps | unsigned int  |  maximal number of steps allowed for tactic. | 4294967295
default_tactic | symbol  |  overwrite default tactic in strategic solver |
lia2card.max_ite_nesting | unsigned int  |  maximal nesting depth for ite expressions to be compiled into PB constraints | 4
lia2card.max_range | unsigned int  |  maximal range of integers to compilation into Booleans | 100
propagate_values.max_rounds | unsigned int  |  maximal number of rounds to propagate values. | 4
qfbv.aig.max_memory | unsigned int  |  run the steps after bit-blasting (simplify, solve-eqs, aig) only while the process has allocated fewer than this many megabytes | 300
qfbv.postblast.aig.enabled | bool  |  run the aig pass after bit-blasting | true
qfbv.postblast.simp.enabled | bool  |  run the simplify pass after bit-blasting | true
qfbv.postblast.solve_eqs.enabled | bool  |  run solve-eqs after bit-blasting (smt.solve_eqs=false disables it in any case) | true
qfbv.preamble.canonical_sums.enabled | bool  |  run bv-canonical-sums before max-bv-sharing in the QF_BV preamble: write linear sums in a canonical form and balance linear equalities | true
qfbv.preamble.canonical_sums.size_guard | bool  |  keep the rewrite of bv-canonical-sums in the QF_BV preamble only if it shrinks the bit-blasted sums and their context | true
qfbv.preamble.canonical_sums.size_guard_max_bits | unsigned int  |  skip bv-canonical-sums in the QF_BV preamble if its size guard would blast more bits than this | 1000000
qfbv.preamble.hoist.enabled | bool  |  run the hoist_mul simplify pass of the QF_BV preamble | true
qfbv.preamble.hoist.hoist_mul | bool  |  hoist_mul in the hoist simplify pass of the QF_BV preamble | true
qfbv.preamble.hoist.som | bool  |  som in the hoist simplify pass of the QF_BV preamble | false
qfbv.preamble.simp2.enabled | bool  |  run the second simplify pass of the QF_BV preamble | true
qfbv.preamble.simp2.flat | bool  |  flat in the second simplify pass of the QF_BV preamble | true
qfbv.preamble.simp2.hoist_mul | bool  |  hoist_mul in the second simplify pass of the QF_BV preamble (off while som is on) | false
qfbv.preamble.simp2.push_ite_bv | bool  |  push_ite_bv in the second simplify pass of the QF_BV preamble | false
qfbv.preamble.simp2.som | bool  |  som in the second simplify pass of the QF_BV preamble (needs flat) | true
qfbv.preamble.solve_eqs.enabled | bool  |  run solve-eqs in the QF_BV preamble (smt.solve_eqs=false disables it in any case) | true
qfbv.preamble.solve_eqs.max_occs | unsigned int  |  solve_eqs.max_occs in the QF_BV preamble: maximum number of occurrences for considering a variable for gaussian eliminations | 2
randomizer.seed | unsigned int  |  seed for randomizer pre-processor | 0
solve_eqs.context_solve | bool  |  solve equalities within disjunctions. | true
solve_eqs.ite_solver | bool  |  use if-then-else solvers. | true
solve_eqs.max_occs | unsigned int  |  maximum number of occurrences for considering a variable for gaussian eliminations. | 4294967295
solve_eqs.theory_solver | bool  |  use theory solvers. | true

## pp

pretty printer

 Parameter | Type | Description | Default
 ----------|------|-------------|--------
bounded | bool  |  ignore characters exceeding max width | false
bv_literals | bool  |  use Bit-Vector literals (e.g, #x0F and #b0101) during pretty printing | true
bv_neg | bool  |  use bvneg when displaying Bit-Vector literals where the most significant bit is 1 | false
decimal | bool  |  pretty print real numbers using decimal notation (the output may be truncated). Z3 adds a ? if the value is not precise | false
decimal_precision | unsigned int  |  maximum number of decimal places to be used when pp.decimal=true | 10
fixed_indent | bool  |  use a fixed indentation for applications | false
flat_assoc | bool  |  flat associative operators (when pretty printing SMT2 terms/formulas) | true
fp_real_literals | bool  |  use real-numbered floating point literals (e.g, +1.0p-1) during pretty printing | false
max_depth | unsigned int  |  max. term depth (when pretty printing SMT2 terms/formulas) | 5
max_indent | unsigned int  |  max. indentation in pretty printer | 4294967295
max_num_lines | unsigned int  |  max. number of lines to be displayed in pretty printer | 4294967295
max_ribbon | unsigned int  |  max. ribbon (width - indentation) in pretty printer | 80
max_width | unsigned int  |  max. width in pretty printer | 80
min_alias_size | unsigned int  |  min. size for creating an alias for a shared term (when pretty printing SMT2 terms/formulas) | 10
no_lets | bool  |  dont print lets in low level SMT printer | false
pretty_proof | bool  |  use slower, but prettier, printer for proofs | false
simplify_implies | bool  |  simplify nested implications for pretty printing | true
single_line | bool  |  ignore line breaks when true | false

## sat

propositional SAT solver

 Parameter | Type | Description | Default
 ----------|------|-------------|--------
abce | bool  |  eliminate blocked clauses using asymmetric literals | false
acce | bool  |  eliminate covered clauses using asymmetric added literals | false
anf | bool  |  enable ANF based simplification in-processing | false
anf.delay | unsigned int  |  delay ANF simplification by in-processing round | 2
anf.exlin | bool  |  enable extended linear simplification | false
asymm_branch | bool  |  asymmetric branching | true
asymm_branch.all | bool  |  asymmetric branching on all literals per clause | false
asymm_branch.delay | unsigned int  |  number of simplification rounds to wait until invoking asymmetric branch simplification | 1
asymm_branch.limit | unsigned int  |  approx. maximum number of literals visited during asymmetric branching | 100000000
asymm_branch.rounds | unsigned int  |  maximal number of rounds to run asymmetric branch simplifications if progress is made | 2
asymm_branch.sampled | bool  |  use sampling based asymmetric branching based on binary implication graph | true
ate | bool  |  asymmetric tautology elimination | true
backtrack.conflicts | unsigned int  |  number of conflicts before enabling chronological backtracking | 4000
backtrack.scopes | unsigned int  |  number of scopes to enable chronological backtracking | 100
bca | bool  |  blocked clause addition - add blocked binary clauses | false
bce | bool  |  eliminate blocked clauses | false
bce_at | unsigned int  |  eliminate blocked clauses only once at the given simplification round | 2
bce_delay | unsigned int  |  delay eliminate blocked clauses until simplification round | 2
blocked_clause_limit | unsigned int  |  maximum number of literals visited during blocked clause elimination | 100000000
branching.anti_exploration | bool  |  apply anti-exploration heuristic for branch selection | false
branching.heuristic | symbol  |  branching heuristic vsids, chb | vsids
branching.stale_lowest | bool  |  vsids only: once there has been a conflict, when the best variable by activity is stale (activity below the activity increment divided by 2^10), decide the lowest-index unassigned variable instead | true
burst_search | unsigned int  |  number of conflicts before first global simplification | 100
cardinality.encoding | symbol  |  encoding used for at-most-k constraints: grouped, bimander, ordered, unate, circuit | grouped
cardinality.solver | bool  |  use cardinality solver | true
cce | bool  |  eliminate covered clauses | false
core.minimize | bool  |  minimize computed core | false
core.minimize_partial | bool  |  apply partial (cheap) core minimization | false
ddfw.init_clause_weight | unsigned int  |  initial clause weight for DDFW local search | 8
ddfw.reinit_base | unsigned int  |  increment basis for geometric backoff scheme of re-initialization of weights | 10000
ddfw.restart_base | unsigned int  |  number of flips used a starting point for hesitant restart backoff | 100000
ddfw.threads | unsigned int  |  number of ddfw threads to run in parallel with sat solver | 0
ddfw.use_reward_pct | unsigned int  |  percentage to pick highest reward variable when it has reward 0 | 15
ddfw_search | bool  |  use ddfw local search instead of CDCL | false
dimacs.core | bool  |  extract core from DIMACS benchmarks | false
drat.activity | bool  |  dump variable activities | false
drat.binary | bool  |  use Binary DRAT output format | false
drat.check_sat | bool  |  build up internal trace, check satisfying model | false
drat.check_unsat | bool  |  build up internal proof and check | false
drat.disable | bool  |  override anything that enables DRAT | false
drat.file | symbol  |  file to dump DRAT proofs |
dyn_sub_res | bool  |  dynamic subsumption resolution for minimizing learned clauses | true
elim_vars | bool  |  enable variable elimination using resolution during simplification | true
enable_pre_simplify | bool  |  enable pre simplifications before the bounded search | false
euf | bool  |  enable euf solver (this feature is preliminary and not ready for general consumption) | false
force_cleanup | bool  |  force cleanup to remove tautologies and simplify clauses | false
gc | symbol  |  garbage collection strategy: psm, glue, glue_psm, dyn_psm | glue_psm
gc.burst | bool  |  perform eager garbage collection during initialization | false
gc.defrag | bool  |  defragment clauses when garbage collecting | true
gc.increment | unsigned int  |  increment to the garbage collection threshold | 500
gc.initial | unsigned int  |  learned clauses garbage collection frequency | 20000
gc.k | unsigned int  |  learned clauses that are inactive for k gc rounds are permanently deleted (only used in dyn_psm) | 7
gc.small_lbd | unsigned int  |  learned clauses with small LBD are never deleted (only used in dyn_psm) | 3
inprocess.max | unsigned int  |  maximal number of inprocessing passes | 4294967295
inprocess.out | symbol  |  file to dump result of the first inprocessing step and exit |
local_search | bool  |  use local search instead of CDCL | false
local_search_dbg_flips | bool  |  write debug information for number of flips | false
local_search_mode | symbol  |  local search algorithm, either default wsat or qsat | wsat
local_search_threads | unsigned int  |  number of local search threads to find satisfiable solution | 0
lookahead.cube.cutoff | symbol  |  cutoff type used to create lookahead cubes: depth, freevars, psat, adaptive_freevars, adaptive_psat | depth
lookahead.cube.depth | unsigned int  |  cut-off depth to create cubes. Used when lookahead.cube.cutoff is depth. | 1
lookahead.cube.fraction | double  |  adaptive fraction to create lookahead cubes. Used when lookahead.cube.cutoff is adaptive_freevars or adaptive_psat | 0.4
lookahead.cube.freevars | double  |  cube free variable fraction. Used when lookahead.cube.cutoff is freevars | 0.8
lookahead.cube.psat.clause_base | double  |  clause base for PSAT cutoff | 2
lookahead.cube.psat.trigger | double  |  trigger value to create lookahead cubes for PSAT cutoff. Used when lookahead.cube.cutoff is psat | 5
lookahead.cube.psat.var_exp | double  |  free variable exponent for PSAT cutoff | 1
lookahead.delta_fraction | double  |  number between 0 and 1, the smaller the more literals are selected for double lookahead | 1.0
lookahead.double | bool  |  enable double lookahead | true
lookahead.global_autarky | bool  |  prefer to branch on variables that occur in clauses that are reduced | false
lookahead.preselect | bool  |  use pre-selection of subset of variables for branching | false
lookahead.reward | symbol  |  select lookahead heuristic: ternary, heule_schur (Heule Schur), heuleu (Heule Unit), unit, or march_cu | march_cu
lookahead.use_learned | bool  |  use learned clauses when selecting lookahead literal | false
lookahead_scores | bool  |  extract lookahead scores. A utility that can only be used from the DIMACS front-end | false
lookahead_simplify | bool  |  use lookahead solver during simplification | false
lookahead_simplify.bca | bool  |  add learned binary clauses as part of lookahead simplification | true
max_conflicts | unsigned int  |  maximum number of conflicts | 4294967295
max_memory | unsigned int  |  maximum amount of memory in megabytes | 4294967295
minimize_lemmas | bool  |  minimize learned clauses | true
override_incremental | bool  |  override incremental safety gaps. Enable elimination of blocked clauses and variables even if solver is reused | false
pb.lemma_format | symbol  |  generate either cardinality or pb lemmas | cardinality
pb.min_arity | unsigned int  |  minimal arity to compile pb/cardinality constraints to CNF | 9
pb.resolve | symbol  |  resolution strategy for boolean algebra solver: cardinality, rounding | cardinality
pb.solver | symbol  |  method for handling Pseudo-Boolean constraints: circuit (arithmetical circuit), sorting (sorting circuit), totalizer (use totalizer encoding), binary_merge, segmented, solver (use native solver) | solver
phase | symbol  |  phase selection strategy: always_false, always_true, basic_caching, random, caching, local_search | caching
phase.sticky | bool  |  use sticky phase caching | true
prob_search | bool  |  use probsat local search instead of CDCL | false
probing | bool  |  apply failed literal detection during simplification | true
probing_binary | bool  |  probe binary clauses | true
probing_cache | bool  |  add binary literals as lemmas | true
probing_cache_limit | unsigned int  |  cache binaries unless overall memory usage exceeds cache limit | 1024
probing_limit | unsigned int  |  limit to the number of probe calls | 5000000
propagate.prefetch | bool  |  prefetch watch lists for assigned literals | true
random_freq | double  |  frequency of random case splits | 0.01
random_seed | unsigned int  |  random seed | 0
reorder.activity_scale | unsigned int  |  scaling factor for activity update | 100
reorder.base | unsigned int  |  number of conflicts per random reorder  | 4294967295
reorder.itau | double  |  inverse temperature for softmax | 4.0
rephase.base | unsigned int  |  number of conflicts per rephase  | 1000
resolution.cls_cutoff1 | unsigned int  |  limit1 - total number of problems clauses for the second cutoff of Boolean variable elimination | 100000000
resolution.cls_cutoff2 | unsigned int  |  limit2 - total number of problems clauses for the second cutoff of Boolean variable elimination | 700000000
resolution.limit | unsigned int  |  approx. maximum number of literals visited during variable elimination | 500000000
resolution.lit_cutoff_range1 | unsigned int  |  second cutoff (total number of literals) for Boolean variable elimination, for problems containing less than res_cls_cutoff1 clauses | 700
resolution.lit_cutoff_range2 | unsigned int  |  second cutoff (total number of literals) for Boolean variable elimination, for problems containing more than res_cls_cutoff1 and less than res_cls_cutoff2 | 400
resolution.lit_cutoff_range3 | unsigned int  |  second cutoff (total number of literals) for Boolean variable elimination, for problems containing more than res_cls_cutoff2 | 300
resolution.occ_cutoff | unsigned int  |  first cutoff (on number of positive/negative occurrences) for Boolean variable elimination | 10
resolution.occ_cutoff_range1 | unsigned int  |  second cutoff (number of positive/negative occurrences) for Boolean variable elimination, for problems containing less than res_cls_cutoff1 clauses | 8
resolution.occ_cutoff_range2 | unsigned int  |  second cutoff (number of positive/negative occurrences) for Boolean variable elimination, for problems containing more than res_cls_cutoff1 and less than res_cls_cutoff2 | 5
resolution.occ_cutoff_range3 | unsigned int  |  second cutoff (number of positive/negative occurrences) for Boolean variable elimination, for problems containing more than res_cls_cutoff2 | 3
restart | symbol  |  restart strategy: static, luby, ema or geometric | ema
restart.emafastglue | double  |  ema alpha factor for fast moving average | 0.03
restart.emaslowglue | double  |  ema alpha factor for slow moving average | 1e-05
restart.factor | double  |  restart increment factor for geometric strategy | 1.5
restart.fast | bool  |  use fast restart approach only removing less active literals. | true
restart.initial | unsigned int  |  initial restart (number of conflicts) | 2
restart.margin | double  |  margin between fast and slow restart factors. For ema | 1.1
restart.max | unsigned int  |  maximal number of restarts. | 4294967295
retain_blocked_clauses | bool  |  retain blocked clauses as lemmas | true
scc | bool  |  eliminate Boolean variables by computing strongly connected components | true
scc.tr | bool  |  apply transitive reduction, eliminate redundant binary clauses | true
search.sat.conflicts | unsigned int  |  period for solving for sat (in number of conflicts) | 400
search.unsat.conflicts | unsigned int  |  period for solving for unsat (in number of conflicts) | 400
simplify.delay | unsigned int  |  set initial delay of simplification by a conflict count | 0
smt | bool  |  use the SAT solver based incremental SMT core | false
smt.proof.check | bool  |  check proofs on the fly during SMT search | false
subsumption | bool  |  eliminate subsumed clauses | true
subsumption.limit | unsigned int  |  approx. maximum number of literals visited during subsumption (and subsumption resolution) | 100000000
threads | unsigned int  |  number of parallel threads to use | 1
variable_decay | unsigned int  |  multiplier (divided by 100) for the VSIDS activity increment | 110

## model


 Parameter | Type | Description | Default
 ----------|------|-------------|--------
compact | bool  |  try to compact function graph (i.e., function interpretations that are lookup tables) | true
completion | bool  |  enable/disable model completion | false
inline_def | bool  |  inline local function definitions ignoring possible expansion | false
partial | bool  |  enable/disable partial function interpretations | false
user_functions | bool  |  include user defined functions in model | true
v1 | bool  |  use Z3 version 1.x pretty printer | false
v2 | bool  |  use Z3 version 2.x (x &lt;= 16) pretty printer | false

## solver

solver parameters

 Parameter | Type | Description | Default
 ----------|------|-------------|--------
axioms2files | bool  |  print negated theory axioms to separate files during search | false
cancel_backup_file | symbol  |  file to save partial search state if search is canceled |
instantiations2console | bool  |  print quantifier instantiations to the console | false
lemmas2console | bool  |  print lemmas during search | false
proof.check | bool  |  check proof logs | true
proof.check_rup | bool  |  check proof RUP inference in proof logs | true
proof.log | symbol  |  log clause proof trail into a file |
proof.save | bool  |  save proof log into a proof object that can be extracted using (get-proof) | false
proof.trim | bool  |  trim and save proof into a proof object that an be extracted using (get-proof) | false
slice | bool  |  use slice solver that filters assertions to use symbols occuring in @query formulas | false
smtlib2_log | symbol  |  file to save solver interaction |
timeout | unsigned int  |  timeout on the solver object; overwrites a global timeout | 4294967295

## tptp

TPTP frontend parameters

 Parameter | Type | Description | Default
 ----------|------|-------------|--------
dump_smt2 | symbol  |  if non-empty, file path to dump the parsed TPTP goal as an SMT-LIB2 benchmark (replaces the Z3_TPTP_DUMP_SMT2 environment variable) |
leibniz_instantiation | bool  |  pre-process the goal by synthesizing and adding Leibniz-equality style instantiations of universally quantified predicate variables applied to distinct argument terms | false
root | symbol  |  root directory for resolving TPTP include() axiom paths (replaces the TPTP environment variable) |
unfold_lambda_macros | bool  |  pre-process the goal by unfolding constants that are defined as lambda terms (shallow embeddings of higher-order/modal operators), inlining and beta-reducing their occurrences | true

## factor


 Parameter | Type | Description | Default
 ----------|------|-------------|--------
max_prime | unsigned int  |  (default: infty) Z3 polynomial factorization is composed of three steps: factorization in GF(p), lifting and search. This parameter limits the maximum prime number p to be used in the first step. |
max_search_size | unsigned int  |  (default: infty) Z3 polynomial factorization is composed of three steps: factorization in GF(p), lifting and search. This parameter can be used to limit the search space. |
num_primes | unsigned int  |  (default: 4) Z3 polynomial factorization is composed of three steps: factorization in GF(p), lifting and search. The search space may be reduced by factoring the polynomial in different GF(p)'s. This parameter specifies the maximum number of finite factorizations to be considered, before lifting and searching. |

## parallel

parameters for parallel solver

 Parameter | Type | Description | Default
 ----------|------|-------------|--------
ablate_backtracking | bool  |  ablation: pass entire cube as core instead of unsat core during backtracking | false
conquer.backtrack_frequency | unsigned int  |  frequency to apply core minimization during conquer | 10
conquer.batch_size | unsigned int  |  number of cubes to batch together for fast conquer | 100
conquer.delay | unsigned int  |  delay of cubes until applying conquer | 10
conquer.restart.max | unsigned int  |  maximal number of restarts during conquer phase | 5
core_minimize | bool  |  minimize unsat cores used for parallel cube backtracking | true
cube.lookahead | bool  |  use lookahead cubing in the parallel solver; when false, use VSIDS activity to select one split literal | false
enable | bool  |  enable parallel solver by default on selected tactics (for QF_BV) | false
num_bb_threads | unsigned int  |  run Janota-style chunking backbone worker threads; default is 2 (negative and positive mode), supported values are 0 (off), 1 (negative mode only) or 2 (negative and positive mode) | 2
simplify.exp | double  |  restart and inprocess max is multiplied by simplify.exp ^ depth | 1
simplify.inprocess.max | unsigned int  |  maximal number of inprocessing steps during simplification | 2
simplify.max_conflicts | unsigned int  |  maximal number of conflicts during simplification phase | 4294967295
simplify.restart.max | unsigned int  |  maximal number of restarts during simplification phase | 5000
threads.max | unsigned int  |  caps maximal number of threads below the number of processors | 10000

## opt

optimization parameters

 Parameter | Type | Description | Default
 ----------|------|-------------|--------
dump_benchmarks | bool  |  dump benchmarks for profiling | false
dump_models | bool  |  display intermediary models to stdout | false
elim_01 | bool  |  eliminate 01 variables | true
elim_quantifiers_rlimit | unsigned int  |  resource limit for replacing hard constraints that quantify over linear integer or linear real arithmetic by equivalent quantifier-free constraints before optimization (0 disables it) | 1000000
enable_core_rotate | bool  |  enable core rotation to both sample cores and correction sets | false
enable_lns | bool  |  enable LNS during weighted maxsat | false
enable_sat | bool  |  enable the new SAT core for propositional constraints | true
enable_sls | bool  |  enable SLS tuning during weighted maxsat | false
incremental | bool  |  set incremental mode. It disables pre-processing and enables adding constraints in model event handler | false
lns_conflicts | unsigned int  |  initial conflict count for LNS search | 1000
maxlex.enable | bool  |  enable maxlex heuristic for lexicographic MaxSAT problems | true
maxres.add_upper_bound_block | bool  |  restrict upper bound with constraint | false
maxres.hill_climb | bool  |  give preference for large weight cores | true
maxres.lp_relaxation | bool  |  bound the cost of core-guided MaxSMT from below by the linear relaxation of the hard constraints over the soft literals, and try the relaxation's integral soft literals as the first assignment | true
maxres.lp_relaxation_rlimit | unsigned int  |  resource limit for solving the linear relaxation (0 disables the limit) | 1000000
maxres.max_core_size | unsigned int  |  break batch of generated cores if size reaches this number | 3
maxres.max_correction_set_size | unsigned int  |  allow generating correction set constraints up to maximal size | 3
maxres.max_num_cores | unsigned int  |  maximal number of cores per round | 200
maxres.maximize_assignment | bool  |  find an MSS/MCS to improve current assignment | false
maxres.pivot_on_correction_set | bool  |  reduce soft constraints if the current correction set is smaller than current core | true
maxres.wmax | bool  |  use weighted theory solver to constrain upper bounds | false
maxsat_engine | symbol  |  select engine for maxsat: 'core_maxsat', 'wmax', 'maxres', 'maxresw', 'pd-maxres', 'maxres-bin', 'rc2' | maxres
optsmt_bisect_rounds | unsigned int  |  maximal number of solver calls spent bisecting the interval between the best model value and the refuted arithmetic bound of a real-valued objective (e.g. under nonlinear constraints); when exhausted the objective is reported as unknown with that interval | 64
optsmt_dual_bound_rlimit | unsigned int  |  resource limit for a cross-branch nonlinear bound probe while no finite upper bound is known (0 disables the extra check) | 100
optsmt_dual_bounds | bool  |  retain exact rational nonlinear relaxation upper bounds, independently of hint attainability | true
optsmt_engine | symbol  |  select optimization engine: 'basic', 'symba' | basic
optsmt_lex_after_unbounded | bool  |  after an unbounded lexicographic objective, determine later arithmetic objectives as the limits of their optima; false leaves them as unrestricted intervals | true
optsmt_nlsat | bool  |  optimize real objectives under nonlinear constraints exactly over nlsat cells (algebraic optima print as root-obj; unboundedness proven by native nlsat projection under an escalating rlimit budget) | true
optsmt_nlsat_supremum_rlimit | unsigned int  |  resource limit for certifying finite open suprema with native nlsat projection (0 disables the extra check) | 100000
optsmt_unbounded_curve | bool  |  certify an unbounded objective along a polynomial curve through recent models (a ray, a quadratic, a cubic, or a unit direction) whose points all satisfy the hard constraints; applies to integer and mixed objectives as well | true
pareto_cone_rlimit | unsigned int  |  resource limit for the step that, once a Pareto climb finds a dominating model, maximizes the objectives in turn over the models that are at least as good as that one, so that a continuous front yields a point (0 disables it) | 1000000
pareto_nlsat | bool  |  enumerate Pareto fronts of pure NRA problems over an nlsat-backed solver, comparing objectives against exact algebraic model values instead of rounded isolating-interval endpoints | true
pareto_nlsat_max_lemmas | unsigned int  |  maximum number of independent learned clauses retained between Pareto climbs; shorter clauses are preferred | 128
pareto_nlsat_reuse | bool  |  reuse nlsat clauses across Pareto checks on polynomial real problems; false keeps the exact solver that starts each check from scratch | true
pb.compile_equality | bool  |  compile arithmetical equalities into pseudo-Boolean equality (instead of two inequalites) | false
pp.neat | bool  |  use neat (as opposed to less readable, but faster) pretty printer when displaying context | true
pp.wcnf | bool  |  print maxsat benchmark into wcnf format | false
priority | symbol  |  select how to prioritize objectives: 'lex' (lexicographic), 'pareto', 'box' | lex
rc2.totalizer | bool  |  use totalizer for rc2 encoding | true
rlimit | unsigned int  |  resource limit (0 means no limit) | 0
solution_prefix | symbol  |  path prefix to dump intermediary, but non-optimal, solutions |
timeout | unsigned int  |  timeout (in milliseconds) (UINT_MAX and 0 mean no timeout) | 4294967295

## lp

linear programming parameters

 Parameter | Type | Description | Default
 ----------|------|-------------|--------
dio | bool  |  use Diophantine equalities | true
dio_branching_period | unsigned int  |  Period of calling branching on undef in Diophantine handler | 100
dio_calls_period | unsigned int  |  Period of calling the Diophantine handler in the final_check() | 1
dio_calls_period_decrease | unsigned int  |  Amount by which dio_calls_period is decreased on each final_check() call where the Diophantine handler is not triggered, until it returns to its initial value | 2
dio_cuts_enable_gomory | bool  |  enable Gomory cuts together with Diophantine cuts, only relevant when dioph_eq is true | false
dio_cuts_enable_hnf | bool  |  enable hnf cuts together with Diophantine cuts, only relevant when dioph_eq is true | true
dio_gomory_enable_period | unsigned int  |  number of consecutive unproductive (undef) Diophantine-handler calls after which the controller starts running Gomory cuts and the gcd test alongside dio; a dio conflict resets the count and stops them; set very large to never start them this way so Gomory follows dio_cuts_enable_gomory only | 16
dio_ignore_big_nums | bool  |  Ignore the terms with big numbers in the Diophantine handler, only relevant when dioph_eq is true | true
dio_run_gcd | bool  |  Run the GCD heuristic if dio is on, if dio is disabled the option is not used | false
dio_undo_max_work | unsigned int  |  work budget, in machine words, for eliminating the columns of the retired terms from the certificate matrix of the Diophantine handler; when a scope pop exceeds it the Diophantine state is discarded and rebuilt lazily on the next check instead of being updated incrementally; 0 means no budget | 1000000
int_hammer_period | unsigned int  |  period (in final_check calls) for the integer cut/cube heuristics (find_cube, hnf, gomory); a smaller value calls them more often | 4
lcube | bool  |  use the largest cube test for integer feasibility | true
lcube_flips | unsigned int  |  maximal number of coordinate flips when repairing the rounded largest cube center, only relevant when lcube is true | 16
random_hammers | bool  |  draw the periodic integer heuristic gates (find_cube, lcube, hnf, gomory, dio) at random with the same 1/period rate instead of a deterministic every-k-th-call modulus | true

## nnf

negation normal form

 Parameter | Type | Description | Default
 ----------|------|-------------|--------
ignore_labels | bool  |  remove/ignore labels in the input formula, this option is ignored if proofs are enabled | false
max_memory | unsigned int  |  maximum amount of memory in megabytes | 4294967295
mode | symbol  |  NNF translation mode: skolem (skolem normal form), quantifiers (skolem normal form + quantifiers in NNF), full | skolem
sk_hack | bool  |  hack for VCC | false

## combined_solver

combines two solvers: non-incremental (solver1) and incremental (solver2)

 Parameter | Type | Description | Default
 ----------|------|-------------|--------
ignore_solver1 | bool  |  if true, solver 2 is always used | false
solver2_timeout | unsigned int  |  fallback to solver 1 after timeout even when in incremental model | 4294967295
solver2_unknown | unsigned int  |  what should be done when solver 2 returns unknown: 0 - just return unknown, 1 - execute solver 1 if quantifier free problem, 2 - execute solver 1 | 1

## algebraic

real algebraic number package. Non-default parameter settings are not supported

 Parameter | Type | Description | Default
 ----------|------|-------------|--------
factor | bool  |  use polynomial factorization to simplify polynomials representing algebraic numbers | true
factor_max_prime | unsigned int  |  parameter for the polynomial factorization procedure in the algebraic number module. Z3 polynomial factorization is composed of three steps: factorization in GF(p), lifting and search. This parameter limits the maximum prime number p to be used in the first step | 31
factor_num_primes | unsigned int  |  parameter for the polynomial factorization procedure in the algebraic number module. Z3 polynomial factorization is composed of three steps: factorization in GF(p), lifting and search. The search space may be reduced by factoring the polynomial in different GF(p)'s. This parameter specify the maximum number of finite factorizations to be considered, before lifting and searching | 1
factor_search_size | unsigned int  |  parameter for the polynomial factorization procedure in the algebraic number module. Z3 polynomial factorization is composed of three steps: factorization in GF(p), lifting and search. This parameter can be used to limit the search space | 5000
min_mag | unsigned int  |  Z3 represents algebraic numbers using a (square-free) polynomial p and an isolating interval (which contains one and only one root of p). This interval may be refined during the computations. This parameter specifies whether to cache the value of a refined interval or not. It says the minimal size of an interval for caching purposes is 1/2^16 | 16
zero_accuracy | unsigned int  |  one of the most time-consuming operations in the real algebraic number module is determining the sign of a polynomial evaluated at a sample point with non-rational algebraic number values. Let k be the value of this option. If k is 0, Z3 uses precise computation. Otherwise, the result of a polynomial evaluation is considered to be 0 if Z3 can show it is inside the interval (-1/2^k, 1/2^k) | 0

## rcf

real closed fields

 Parameter | Type | Description | Default
 ----------|------|-------------|--------
clean_denominators | bool  |  clean denominators before root isolation | true
inf_precision | unsigned int  |  a value k that is the initial interval size (i.e., (0, 1/2^l)) used as an approximation for infinitesimal values | 24
initial_precision | unsigned int  |  a value k that is the initial interval size (as 1/2^k) when creating transcendentals and approximated division | 24
lazy_algebraic_normalization | bool  |  during sturm-seq and square-free polynomial computations, only normalize algebraic polynomial expressions when the defining polynomial is monic | true
max_precision | unsigned int  |  during sign determination we switch from interval arithmetic to complete methods when the interval size is less than 1/2^k, where k is the max_precision | 128
use_prem | bool  |  use pseudo-remainder instead of remainder when computing GCDs and Sturm-Tarski sequences | true

## model_evaluator


 Parameter | Type | Description | Default
 ----------|------|-------------|--------
array_as_stores | bool  |  return array as a set of stores | true
array_equalities | bool  |  evaluate array equalities | true
completion | bool  |  assigns an interptetation to symbols that do not have one in the current model, when evaluating expressions in the current model | false
max_memory | unsigned int  |  maximum amount of memory in megabytes | 4294967295
max_steps | unsigned int  |  maximum number of steps | 4294967295

## ackermannization

solving UF via ackermannization

 Parameter | Type | Description | Default
 ----------|------|-------------|--------
eager | bool  |  eagerly instantiate all congruence rules | true
inc_sat_backend | bool  |  use incremental SAT | false
sat_backend | bool  |  use SAT rather than SMT in qfufbv_ackr_tactic | false

## sls

Stochastic Local Search Solver (invoked by sls-qfbv and sls-smt tactics or enabled by smt.sls.enable=true)

 Parameter | Type | Description | Default
 ----------|------|-------------|--------
arith_allow_plateau | bool  |  allow plateau moves during NIRA solving | false
arith_use_clausal_lookahead | bool  |  use clause based lookahead for NIRA | false
arith_use_lookahead | bool  |  use lookahead solver for NIRA | true
bv_allow_rotation | bool  |  allow model rotation when repairing literal assignment | true
bv_use_lookahead | bool  |  use lookahead solver for BV | true
bv_use_top_level_assertions | bool  |  use top-level assertions for BV lookahead solver | true
dt_axiomatic | bool  |  use axiomatic mode or model reduction for datatype solver | true
early_prune | bool  |  use early pruning for score prediction | true
max_memory | unsigned int  |  maximum amount of memory in megabytes | 4294967295
max_repairs | unsigned int  |  maximum number of repairs before restart | 1000
max_restarts | unsigned int  |  maximum number of restarts | 4294967295
paws_init | unsigned int  |  initial/minimum assertion weights | 40
paws_sp | unsigned int  |  smooth assertion weights with probability paws_sp / 1024 | 52
random_offset | bool  |  use random offset for candidate evaluation | true
random_seed | unsigned int  |  random seed | 0
rescore | bool  |  rescore/normalize top-level score every base restart interval | true
restart_base | unsigned int  |  base restart interval given by moves per run | 100
restart_init | bool  |  initialize to 0 or random value (= 1) after restart | false
scale_unsat | double  |  scale score of unsat expressions by this factor | 0.5
str_update_strategy | unsigned int  |  string update candidate selection: 0 - single character based update, 1 - subsequence based update, 2 - combined | 2
track_unsat | bool  |  keep a list of unsat assertions as done in SAT - currently disabled internally | false
vns_mc | unsigned int  |  in local minima, try Monte Carlo sampling vns_mc many 2-bit-flips per bit | 0
vns_repick | bool  |  in local minima, try picking a different assertion (only for walksat) | false
walksat | bool  |  use walksat assertion selection (instead of gsat) | true
walksat_repick | bool  |  repick assertion if randomizing in local minima | true
walksat_ucb | bool  |  use bandit heuristic for walksat assertion selection (instead of random) | true
walksat_ucb_constant | double  |  the ucb constant c in the term score + c * f(touched) | 20.0
walksat_ucb_forget | double  |  scale touched by this factor every base restart interval | 1.0
walksat_ucb_init | bool  |  initialize total ucb touched to formula size | false
walksat_ucb_noise | double  |  add noise 0 &lt;= 256 * ucb_noise to ucb score for assertion selection | 0.0002
wp | unsigned int  |  random walk with probability wp / 1024 | 100

## nlsat

nonlinear solver

 Parameter | Type | Description | Default
 ----------|------|-------------|--------
add_all_coeffs | bool  |  add all polynomial coefficients during projection. | false
canonicalize | bool  |  canonicalize polynomials. | true
check_lemmas | bool  |  check lemmas on the fly using an independent nlsat solver | false
dump_mathematica | bool  |  display lemmas as matematica | false
factor | bool  |  factor polynomials produced during conflict resolution. | true
inline_vars | bool  |  inline variables that can be isolated from equations (not supported in incremental mode) | false
known_sat_assignment_file_name | string  |  the file name of a known solution: used for debugging only |
lazy | unsigned int  |  how lazy the solver is. | 0
log_lemma_smtrat | bool  |  log lemmas to be readable by smtrat | false
log_lemmas | bool  |  display lemmas as self-contained SMT formulas | false
lws | bool  |  apply levelwise. | true
lws_spt_threshold | unsigned int  |  minimum both-side polynomial count to apply spanning tree optimization; &lt; 2 disables spanning tree | 4
lws_witness_subs_disc | bool  |  try substitute the non-nullified witness by the discriminant | true
lws_witness_subs_lc | bool  |  try substitute the non-nullified witness by the lc | true
max_conflicts | unsigned int  |  maximum number of conflicts. | 4294967295
max_memory | unsigned int  |  maximum amount of memory in megabytes | 4294967295
minimize_conflicts | bool  |  minimize conflicts | false
randomize | bool  |  randomize selection of a witness in nlsat. | true
reorder | bool  |  reorder variables. | true
seed | unsigned int  |  random seed. | 0
shuffle_vars | bool  |  use a random variable order. | false
simple_check | bool  |  precheck polynomials using variables sign | false
simplify_conflicts | bool  |  simplify conflicts using equalities before resolving them in nlsat solver. | true
variable_ordering_strategy | unsigned int  |  Variable Ordering Strategy, 0 for none, 1 for BROWN, 2 for TRIANGULAR, 3 for ONLYPOLY | 0
zero_disc | bool  |  add_zero_assumption to the vanishing discriminant. | false

## fp

fixedpoint parameters

 Parameter | Type | Description | Default
 ----------|------|-------------|--------
bmc.linear_unrolling_depth | unsigned int  |  Maximal level to explore | 4294967295
datalog.all_or_nothing_deltas | bool  |  compile rules so that it is enough for the delta relation in union and widening operations to determine only whether the updated relation was modified or not | false
datalog.check_relation | symbol  |  name of default relation to check. operations on the default relation will be verified using SMT solving | null
datalog.compile_with_widening | bool  |  widening will be used to compile recursive rules | false
datalog.dbg_fpr_nonempty_relation_signature | bool  |  if true, finite_product_relation will attempt to avoid creating inner relation with empty signature by putting in half of the table columns, if it would have been empty otherwise | false
datalog.default_relation | symbol  |  default relation implementation: external_relation, pentagon | pentagon
datalog.default_table | symbol  |  default table implementation: sparse, hashtable, bitvector, interval | sparse
datalog.default_table_checked | bool  |  if true, the default table will be default_table inside a wrapper that checks that its results are the same as of default_table_checker table | false
datalog.default_table_checker | symbol  |  see default_table_checked | null
datalog.explanations_on_relation_level | bool  |  if true, explanations are generated as history of each relation, rather than per fact (generate_explanations must be set to true for this option to have any effect) | false
datalog.generate_explanations | bool  |  produce explanations for produced facts when using the datalog engine | false
datalog.initial_restart_timeout | unsigned int  |  length of saturation run before the first restart (in ms), zero means no restarts | 0
datalog.magic_sets_for_queries | bool  |  magic set transformation will be used for queries | false
datalog.output_profile | bool  |  determines whether profile information should be output when outputting Datalog rules or instructions | false
datalog.print.tuples | bool  |  determines whether tuples for output predicates should be output | true
datalog.profile_timeout_milliseconds | unsigned int  |  instructions and rules that took less than the threshold will not be printed when printed the instruction/rule list | 0
datalog.similarity_compressor | bool  |  rules that differ only in values of constants will be merged into a single rule | true
datalog.similarity_compressor_threshold | unsigned int  |  if similarity_compressor is on, this value determines how many similar rules there must be in order for them to be merged | 11
datalog.subsumption | bool  |  if true, removes/filters predicates with total transitions | true
datalog.timeout | unsigned int  |  Time limit used for saturation | 0
datalog.unbound_compressor | bool  |  auxiliary relations will be introduced to avoid unbound variables in rule heads | true
datalog.use_map_names | bool  |  use names from map files when displaying tuples | true
engine | symbol  |  Select: auto-config, datalog, bmc, spacer | auto-config
generate_proof_trace | bool  |  trace for 'sat' answer as proof object | false
print_aig | symbol  |  Dump clauses in AIG text format (AAG) to the given file name |
print_answer | bool  |  print answer instance(s) to query | false
print_boogie_certificate | bool  |  print certificate for reachability or non-reachability using a format understood by Boogie | false
print_certificate | bool  |  print certificate for reachability or non-reachability | false
print_fixedpoint_extensions | bool  |  use SMT-LIB2 fixedpoint extensions, instead of pure SMT2, when printing rules | true
print_low_level_smt2 | bool  |  use (faster) low-level SMT2 printer (the printer is scalable but the result may not be as readable) | false
print_statistics | bool  |  print statistics | false
print_with_variable_declarations | bool  |  use variable declarations when displaying rules (instead of attempting to use original names) | true
rlimit | unsigned int  |  deterministic resource limit (0 means no limit) | 0
spacer.arith.solver | unsigned int  |  arithmetic solver: 0 - no solver, 1 - bellman-ford based solver (diff. logic only), 2 - simplex based solver, 3 - floyd-warshall based solver (diff. logic only) and no theory combination 4 - utvpi, 5 - infinitary lra, 6 - lra solver | 2
spacer.blast_term_ite_inflation | unsigned int  |  Maximum inflation for non-Boolean ite-terms expansion: 0 (none), k (multiplicative) | 3
spacer.ctp | bool  |  Enable counterexample-to-pushing | true
spacer.dump_benchmarks | bool  |  Dump SMT queries as benchmarks | false
spacer.dump_threshold | double  |  Threshold in seconds on dumping benchmarks | 5.0
spacer.elim_aux | bool  |  Eliminate auxiliary variables in reachability facts | true
spacer.eq_prop | bool  |  Enable equality and bound propagation in arithmetic | true
spacer.expand_bnd | bool  |  Enable expand-bound lemma generalization | false
spacer.gg.concretize | bool  |  Enable global guidance concretize | true
spacer.gg.conjecture | bool  |  Enable global guidance conjecture | true
spacer.gg.subsume | bool  |  Enable global guidance subsume | true
spacer.global | bool  |  Enable global guidance | false
spacer.gpdr | bool  |  Use GPDR solving strategy for non-linear CHC | false
spacer.gpdr.bfs | bool  |  Use BFS exploration strategy for expanding model search | true
spacer.ground_pobs | bool  |  Ground pobs by using values from a model | true
spacer.iuc | unsigned int  |  0 = use old implementation of unsat-core-generation, 1 = use new implementation of IUC generation, 2 = use new implementation of IUC + min-cut optimization | 1
spacer.iuc.arith | unsigned int  |  0 = use simple Farkas plugin, 1 = use simple Farkas plugin with constant from other partition (like old unsat-core-generation),2 = use Gaussian elimination optimization (broken), 3 = use additive IUC plugin | 1
spacer.iuc.debug_proof | bool  |  prints proof used by unsat-core-learner for debugging purposes (debugging) | false
spacer.iuc.old_hyp_reducer | bool  |  use old hyp reducer instead of new implementation, for debugging only | false
spacer.iuc.print_farkas_stats | bool  |  prints for each proof how many Farkas lemmas it contains and how many of these participate in the cut (for debugging) | false
spacer.iuc.split_farkas_literals | bool  |  Split Farkas literals | false
spacer.keep_proxy | bool  |  keep proxy variables (internal parameter) | true
spacer.logic | symbol  |  SMT-LIB logic to configure internal SMT solvers |
spacer.max_level | unsigned int  |  Maximum level to explore | 4294967295
spacer.max_num_contexts | unsigned int  |  maximal number of contexts to create | 500
spacer.mbqi | bool  |  Enable mbqi | true
spacer.min_level | unsigned int  |  Minimal level to explore | 0
spacer.native_mbp | bool  |  Use native mbp of Z3 | true
spacer.order_children | unsigned int  |  SPACER: order of enqueuing children in non-linear rules : 0 (original), 1 (reverse), 2 (random) | 0
spacer.p3.share_invariants | bool  |  Share invariants lemmas | false
spacer.p3.share_lemmas | bool  |  Share frame lemmas | false
spacer.propagate | bool  |  Enable propagate/pushing phase | true
spacer.push_pob | bool  |  push blocked pobs to higher level | false
spacer.push_pob_max_depth | unsigned int  |  Maximum depth at which push_pob is enabled | 4294967295
spacer.q3 | bool  |  Allow quantified lemmas in frames | true
spacer.q3.instantiate | bool  |  Instantiate quantified lemmas | true
spacer.q3.qgen.normalize | bool  |  normalize cube before quantified generalization | true
spacer.q3.use_qgen | bool  |  use quantified lemma generalizer | false
spacer.random_seed | unsigned int  |  Random seed to be used by SMT solver | 0
spacer.reach_dnf | bool  |  Restrict reachability facts to DNF | true
spacer.reset_pob_queue | bool  |  SPACER: reset pob obligation queue when entering a new level | true
spacer.restart_initial_threshold | unsigned int  |  Initial threshold for restarts | 10
spacer.restarts | bool  |  Enable resetting obligation queue | false
spacer.simplify_lemmas_post | bool  |  simplify derived lemmas after inductive propagation | false
spacer.simplify_lemmas_pre | bool  |  simplify derived lemmas before inductive propagation | false
spacer.simplify_pob | bool  |  simplify pobs by removing redundant constraints | false
spacer.trace_file | symbol  |  Log file for progress events |
spacer.use_array_eq_generalizer | bool  |  SPACER: attempt to generalize lemmas with array equalities | true
spacer.use_bg_invs | bool  |  Enable external background invariants | false
spacer.use_derivations | bool  |  SPACER: using derivation mechanism to cache intermediate results for non-linear rules | true
spacer.use_euf_gen | bool  |  Generalize lemmas and pobs using implied equalities | false
spacer.use_inc_clause | bool  |  Use incremental clause to represent trans | true
spacer.use_inductive_generalizer | bool  |  generalize lemmas using induction strengthening | true
spacer.use_iuc | bool  |  Enable Interpolating Unsat Core(IUC) for lemma generalization | true
spacer.use_lemma_as_cti | bool  |  SPACER: use a lemma instead of a CTI in flexible_trace | false
spacer.use_lim_num_gen | bool  |  Enable limit numbers generalizer to get smaller numbers | false
spacer.validate_lemmas | bool  |  Validate each lemma after generalization | false
spacer.weak_abs | bool  |  Weak abstraction | true
tab.selection | symbol  |  selection method for tabular strategy: weight (default), first, var-use | weight
validate | bool  |  validate result (by proof checking or model checking) | false
xform.array_blast | bool  |  try to eliminate local array terms using Ackermannization -- some array terms may remain | false
xform.array_blast_full | bool  |  eliminate all local array variables by QE | false
xform.bit_blast | bool  |  bit-blast bit-vectors | false
xform.coalesce_rules | bool  |  coalesce rules | false
xform.coi | bool  |  use cone of influence simplification | true
xform.compress_unbound | bool  |  compress tails with unbound variables | true
xform.elim_term_ite | bool  |  Eliminate term-ite expressions | false
xform.elim_term_ite.inflation | unsigned int  |  Maximum inflation for non-Boolean ite-terms blasting: 0 (none), k (multiplicative) | 3
xform.fix_unbound_vars | bool  |  fix unbound variables in tail | false
xform.inline_eager | bool  |  try eager inlining of rules | true
xform.inline_linear | bool  |  try linear inlining method | true
xform.inline_linear_branch | bool  |  try linear inlining method with potential expansion | false
xform.instantiate_arrays | bool  |  Transforms P(a) into P(i, a[i] a) | false
xform.instantiate_arrays.enforce | bool  |  Transforms P(a) into P(i, a[i]), discards a from predicate | false
xform.instantiate_arrays.nb_quantifier | unsigned int  |  Gives the number of quantifiers per array | 1
xform.instantiate_arrays.slice_technique | symbol  |  &lt;no-slicing&gt;=&gt; GetId(i) = i, &lt;smash&gt; =&gt; GetId(i) = true | no-slicing
xform.instantiate_quantifiers | bool  |  instantiate quantified Horn clauses using E-matching heuristic | false
xform.magic | bool  |  perform symbolic magic set transformation | false
xform.quantify_arrays | bool  |  create quantified Horn clauses from clauses with arrays | false
xform.scale | bool  |  add scaling variable to linear real arithmetic clauses | false
xform.slice | bool  |  simplify clause set using slicing | true
xform.subsumption_checker | bool  |  Enable subsumption checker (no support for model conversion) | true
xform.tail_simplifier_pve | bool  |  propagate_variable_equivalences | true
xform.transform_arrays | bool  |  Rewrites arrays equalities and applies select over store | false
xform.unfold_rules | unsigned int  |  unfold rules statically using iterative squaring | 0

## rewriter

new formula simplification module used in the tactic framework, and new solvers

 Parameter | Type | Description | Default
 ----------|------|-------------|--------
algebraic_number_evaluator | bool  |  simplify/evaluate expressions containing (algebraic) irrational numbers. | true
arith_ineq_lhs | bool  |  rewrite inequalities so that right-hand-side is a constant. | false
arith_lhs | bool  |  all monomials are moved to the left-hand-side, and the right-hand-side is just a constant. | false
bit2bool | bool  |  try to convert bit-vector terms of size 1 into Boolean terms | true
blast_distinct | bool  |  expand a distinct predicate into a quadratic number of disequalities | false
blast_distinct_threshold | unsigned int  |  when blast_distinct is true, only distinct expressions with less than this number of arguments are blasted | 4294967295
blast_eq_value | bool  |  blast (some) Bit-vector equalities into bits | false
blast_select_store | bool  |  eagerly replace all (select (store ..) ..) term by an if-then-else term | false
bv_extract_prop | bool  |  attempt to partially propagate extraction inwards | false
bv_ineq_consistency_test_max | unsigned int  |  max size of conjunctions on which to perform consistency test based on inequalities on bitvectors. | 0
bv_ite2id | bool  |  rewrite ite that can be simplified to identity | false
bv_le2extract | bool  |  disassemble bvule to extract | true
bv_le_extra | bool  |  additional bu_(u/s)le simplifications | false
bv_not_simpl | bool  |  apply simplifications for bvnot | false
bv_sort_ac | bool  |  sort the arguments of all AC operators | true
cache_all | bool  |  cache all intermediate results. | false
coalesce_chars | bool  |  coalesce characters into strings | true
div0_ackermann_limit | unsigned int  |  a bound for number of congruence Ackermann lemmas for div0 modelling | 1000
elim_and | bool  |  conjunctions are rewritten using negation and disjunctions | false
elim_ite | bool  |  eliminate ite in favor of and/or | true
elim_rem | bool  |  replace (rem x y) with (ite (&gt;= y 0) (mod x y) (- (mod x y))). | false
elim_sign_ext | bool  |  expand sign-ext operator using concat and extract | true
elim_to_real | bool  |  eliminate to_real from arithmetic predicates that contain only integers. | false
enable_der | bool  |  enable destructive equality resolution to quantifiers. | true
eq2ineq | bool  |  expand equalities into two inequalities | false
expand_nested_stores | bool  |  replace nested stores by a lambda expression | false
expand_power | bool  |  expand (^ t k) into (* t ... t) if  1 &lt; k &lt;= max_degree. | false
expand_select_ite | bool  |  expand select over ite expressions | false
expand_select_store | bool  |  conservatively replace a (select (store ...) ...) term by an if-then-else term | false
expand_store_eq | bool  |  reduce (store ...) = (store ...) with a common base into selects | false
expand_tan | bool  |  replace (tan x) with (/ (sin x) (cos x)). | false
flat | bool  |  create nary applications for +,*,bvadd,bvmul,bvand,bvor,bvxor | true
flat_and_or | bool  |  create nary applications for and,or | true
gcd_rounding | bool  |  use gcd rounding on integer arithmetic atoms. | false
hi_div0 | bool  |  use the 'hardware interpretation' for division by zero (for bit-vector terms) | true
hi_fp_unspecified | bool  |  use the 'hardware interpretation' for unspecified values in fp.min, fp.max, fp.to_ubv, fp.to_sbv, and fp.to_real | false
hoist_ite | bool  |  hoist shared summands under ite expressions | false
hoist_mul | bool  |  hoist multiplication over summation to minimize number of multiplications | false
ignore_patterns_on_ground_qbody | bool  |  ignores patterns on quantifiers that don't mention their bound variables. | true
ite_extra_rules | bool  |  extra ite simplifications, these additional simplifications may reduce size locally but increase globally | true
local_ctx | bool  |  perform local (i.e., cheap) context simplifications | false
local_ctx_limit | unsigned int  |  limit for applying local context simplifier | 4294967295
max_degree | unsigned int  |  max degree of algebraic numbers (and power operators) processed by simplifier. | 64
max_memory | unsigned int  |  maximum amount of memory in megabytes | 4294967295
max_power_expansion | unsigned int  |  maximal exponent of a sequence power that is expanded into a concatenation | 2
max_recfun_unfoldings | unsigned int  |  maximum number of recursive function unfoldings when simplifying a term. Applications beyond the limit are not unfolded by the simplifier. | 100000
max_steps | unsigned int  |  maximum number of steps | 4294967295
mul2concat | bool  |  replace multiplication by a power of two into a concatenation | false
mul_to_power | bool  |  collpase (* t ... t) into (^ t k), it is ignored if expand_power is true. | false
pull_cheap_ite | bool  |  pull if-then-else terms when cheap. | false
push_ite_arith | bool  |  push if-then-else over arithmetic terms. | false
push_ite_bv | bool  |  push if-then-else over bit-vector terms. | false
push_to_real | bool  |  distribute to_real over * and +. | true
rewrite_patterns | bool  |  rewrite patterns. | false
som | bool  |  put polynomials in sum-of-monomials form | false
som_blowup | unsigned int  |  maximum increase of monomials generated when putting a polynomial in sum-of-monomials normal form | 10
sort_disjunctions | bool  |  sort subterms in disjunctions | true
sort_store | bool  |  sort nested stores when the indices are known to be different | false
sort_sums | bool  |  sort the arguments of + application. | false
split_concat_eq | bool  |  split equalities of the form (= (concat t1 t2) t3) | false
unfold_recursive_functions | bool  |  apply simplification recursively on recursive functions. | false

## parser


 Parameter | Type | Description | Default
 ----------|------|-------------|--------
error_for_visual_studio | bool  |  display error messages in Visual Studio format | false
ignore_bad_patterns | bool  |  ignore malformed patterns | true
ignore_user_patterns | bool  |  ignore patterns provided by the user | false

## smt

smt solver based on lazy smt

 Parameter | Type | Description | Default
 ----------|------|-------------|--------
arith.auto_config_simplex | bool  |  force simplex solver in auto_config | false
arith.bprop_on_pivoted_rows | bool  |  propagate bounds on rows changed by the pivot operation | true
arith.branch_cut_ratio | unsigned int  |  branch/cut ratio for linear integer arithmetic | 2
arith.dump_bound_lemmas | bool  |  dump linear solver bounds to files in smt2 format | false
arith.dump_lemmas | bool  |  dump arithmetic theory lemmas to files | false
arith.eager_eq_axioms | bool  |  eager equality axioms | true
arith.enable_hnf | bool  |  enable hnf (Hermite Normal Form) cuts | true
arith.epsilon | double  |  initial value of epsilon used for model generation of infinitesimals | 1.0
arith.greatest_error_pivot | bool  |  Pivoting strategy | false
arith.ignore_int | bool  |  treat integer variables as real | false
arith.int_eq_branch | bool  |  branching using derived integer equations | false
arith.min | bool  |  minimize cost | false
arith.nl | bool  |  (incomplete) nonlinear arithmetic support based on Groebner basis and interval propagation, relevant only if smt.arith.solver=2 | true
arith.nl.branching | bool  |  branching on integer variables in non linear clusters | true
arith.nl.cross_nested | bool  |  enable cross-nested consistency checking | true
arith.nl.delay | unsigned int  |  number of calls to final check before invoking bounded nlsat check | 10
arith.nl.expensive_patching | bool  |  use the expensive of monomials | false
arith.nl.expp | bool  |  expensive patching | false
arith.nl.gr_q | unsigned int  |  grobner's quota | 10
arith.nl.grobner | bool  |  run grobner's basis heuristic | true
arith.nl.grobner_adaptive | bool  |  scale grobner growth knobs (eqs/size/degree/max_simplified) up on productive runs and down on misses | false
arith.nl.grobner_cnfl_to_report | unsigned int  |  grobner's maximum number of conflicts to report | 1
arith.nl.grobner_eqs_growth | unsigned int  |  grobner's number of equalities growth  | 10
arith.nl.grobner_exp_delay | bool  |  use exponential delay between grobner basis attempts | true
arith.nl.grobner_expand_terms | bool  |  expand terms before computing grobner basis | true
arith.nl.grobner_expr_degree_growth | unsigned int  |  grobner's maximum expr degree growth | 2
arith.nl.grobner_expr_size_growth | unsigned int  |  grobner's maximum expr size growth | 2
arith.nl.grobner_frequency | unsigned int  |  grobner's call frequency | 4
arith.nl.grobner_gcd_test | bool  |  detect gcd conflicts for polynomial powers x^k - y = 0 | true
arith.nl.grobner_max_simplified | unsigned int  |  grobner's maximum number of simplifications | 10000
arith.nl.grobner_perfect_squares | bool  |  expand perfect squares with Grobner | true
arith.nl.grobner_propagate_quotients | bool  |  detect conflicts x*y + z = 0 where x doesn't divide z | true
arith.nl.grobner_row_length_limit | unsigned int  |  row is disregarded by the heuristic if its length is longer than the value | 10
arith.nl.grobner_subs_fixed | unsigned int  |  0 - no subs, 1 - substitute, 2 - substitute fixed zeros only | 1
arith.nl.horner | bool  |  run horner's heuristic | true
arith.nl.horner_frequency | unsigned int  |  horner's call frequency | 4
arith.nl.horner_row_length_limit | unsigned int  |  row is disregarded by the heuristic if its length is longer than the value | 10
arith.nl.horner_subs_fixed | unsigned int  |  0 - no subs, 1 - substitute, 2 - substitute fixed zeros only | 2
arith.nl.linearize_violated_monomials | bool  |  in final check, install the defining row m = k*w for violated monomials with at most one non-fixed factor before resorting to case splits and horner/grobner | true
arith.nl.log | bool  |  Log lemmas sent to nra solver | false
arith.nl.monomial_binomial_sign | bool  |  derive bound on a binomial-monomial factor anchored on the current LP value of the monomial; replaces order_lemma_on_binomial_sign with a deterministic factor bound conditioned on a one-sided snapshot of the monomial value | false
arith.nl.monomial_sandwich | bool  |  derive bound on a monomial factor by pairing two LP rows that share the other factor | false
arith.nl.monomial_sandwich.max_fanout | unsigned int  |  skip monomial sandwich when the conclusion factor appears in more than this many monomials (0 = no limit) | 0
arith.nl.nra | bool  |  call nra_solver when incremental linearization does not produce a lemma, this option is ignored when arith.nl=false, relevant only if smt.arith.solver=6 | true
arith.nl.nra_check_assignment | bool  |  call check_assignment in nra_solver to verify current assignment against nlsat constraints | true
arith.nl.nra_check_assignment_max_fail | unsigned int  |  maximum consecutive check_assignment failures before disabling it | 7
arith.nl.optimize_bounds | bool  |  enable bounds optimization | true
arith.nl.optimize_bounds_lp_max_vars | unsigned int  |  skip LP-based nonlinear bounds optimization when the number of candidate monomial variables exceeds this threshold (0 = unlimited) | 120
arith.nl.order | bool  |  run order lemmas | true
arith.nl.order.binomial_sign | bool  |  run order_lemma_on_binomial_sign; disabling it keeps the structural order-lemma splitting | true
arith.nl.propagate_linear_monomials | bool  |  propagate linear monomials | true
arith.nl.reduce_pseudo_linear | bool  |  create incremental linearization axioms for pseudo-linear monomials | true
arith.nl.rounds | unsigned int  |  threshold for number of (nested) final checks for non linear arithmetic, relevant only if smt.arith.solver=2 | 1024
arith.nl.tangents | bool  |  run tangent lemmas | true
arith.nl.tangents.box_corners | bool  |  choose tangent-plane points at the bound-box corners instead of the model-centered val(x) +/- delta; produces the McCormick under/over envelope and is deterministic and snapshot-independent | false
arith.nl.transcendental | bool  |  delta-check transcendental function applications (sin/cos/tan/asin/acos/atan/sinh/cosh/tanh/asinh/acosh/atanh) registered by theory_lra against the current assignment using floating point evaluation | true
arith.nl.transcendental_tolerance | double  |  delta tolerance used when delta-checking transcendental function applications against the current assignment | 0.0000001
arith.print_ext_var_names | bool  |  print external variable names | false
arith.print_stats | bool  |  print statistic | false
arith.propagate_eqs | bool  |  propagate (cheap) equalities | true
arith.propagation_mode | unsigned int  |  0 - no propagation, 1 - propagate existing literals, 2 - refine finite bounds | 1
arith.random_initial_value | bool  |  use random initial values in the simplex-based procedure for linear arithmetic | false
arith.rep_freq | unsigned int  |  the report frequency, in how many iterations print the cost and other info | 0
arith.simplex_strategy | unsigned int  |  simplex strategy for the solver | 0
arith.solver | unsigned int  |  arithmetic solver: 0 - no solver, 1 - bellman-ford based solver (diff. logic only), 2 - simplex based solver, 3 - floyd-warshall based solver (diff. logic only) and no theory combination 4 - utvpi, 5 - infinitary lra, 6 - lra solver | 6
arith.validate | bool  |  validate lemmas generated by arithmetic solver | false
array.extensional | bool  |  extensional array theory | true
array.weak | bool  |  weak array theory | false
auto_config | bool  |  automatically configure solver | true
bound_simplifier | bool  |  apply bounds simplification during pre-processing | true
bv.delay | bool  |  delay internalize expensive bit-vector operations | false
bv.enable_int2bv | bool  |  enable support for int2bv and bv2int operators | true
bv.reflect | bool  |  create enode for every bit-vector term | true
bv.size_reduce | bool  |  pre-processing; turn assertions that set the upper bits of a bit-vector to constants into a substitution that replaces the bit-vector with constant bits. Useful for minimizing circuits as many input bits to circuits are constant | false
bv.solver | unsigned int  |  bit-vector solver engine: 0 - bit-blasting, 1 - polysat, 2 - intblast, requires sat.smt=true | 0
bv.watch_diseq | bool  |  use watch lists instead of eager axioms for bit-vectors | false
candidate_models | bool  |  create candidate models even when quantifier or theory reasoning is incomplete | false
case_split | unsigned int  |  0 - case split based on variable activity, 1 - similar to 0, but delay case splits created during the search, 2 - similar to 0, but cache the relevancy, 3 - case split based on relevancy (structural splitting), 4 - case split on relevancy and activity, 5 - case split on relevancy and current goal, 6 - activity-based case split with theory-aware branching activity | 1
case_split_relevant_first | bool  |  prefer relevant variables in activity-based case splits (case_split=0,1,2) when relevancy is enabled | false
clause_proof | bool  |  record a clausal proof; with proof=true, replace learned-clause proof DAGs by a clause trail | false
core.extend_nonlocal_patterns | bool  |  extend unsat cores with literals that have quantifiers with patterns that contain symbols which are not in the quantifier's body | false
core.extend_patterns | bool  |  extend unsat core with literals that trigger (potential) quantifier instances | false
core.extend_patterns.max_distance | unsigned int  |  limits the distance of a pattern-extended unsat core | 4294967295
core.minimize | bool  |  minimize unsat core produced by SMT context | false
core.validate | bool  |  [internal] validate unsat core produced by SMT context. This option is intended for debugging | false
cube_depth | unsigned int  |  cube depth. | 1
dack | unsigned int  |  0 - disable dynamic ackermannization, 1 - expand Leibniz's axiom if a congruence is the root of a conflict, 2 - expand Leibniz's axiom if a congruence is used during conflict resolution | 1
dack.eq | bool  |  enable dynamic ackermannization for transitivity of equalities | false
dack.factor | double  |  number of instance per conflict | 0.1
dack.gc | unsigned int  |  Dynamic ackermannization garbage collection frequency (per conflict) | 2000
dack.gc_inv_decay | double  |  Dynamic ackermannization garbage collection decay | 0.8
dack.threshold | unsigned int  |   number of times the congruence rule must be used before Leibniz's axiom is expanded | 10
delay_units | bool  |  if true then z3 will not restart when a unit clause is learned | false
delay_units_threshold | unsigned int  |  maximum number of learned unit clauses before restarting, ignored if delay_units is false | 32
distribute_forall | bool  |  distribute unpatterned universal conjunctions | false
dt_lazy_splits | unsigned int  |  How lazy datatype splits are performed: 0- eager, 1- lazy for infinite types, 2- lazy | 1
elim_unconstrained | bool  |  pre-processing: eliminate unconstrained subterms | true
ematching | bool  |  E-Matching based quantifier instantiation | true
ff.adaptive_basis | bool  |  admit larger bases within storage bounds and compact retired pair records | false
ff.adaptive_matrix | bool  |  allow more symbolic matrix reducers within a bounded storage allowance | false
ff.adaptive_reduction | bool  |  fall back to scalar basis reduction when a matrix exceeds its storage budget | false
ff.basis_bits | bool  |  recover Boolean domains and digit equalities from basis consequences | false
ff.basis_cache | bool  |  reuse exact bounded finite-field bases across native checks | true
ff.basis_max_bytes | unsigned int  |  estimated retained basis storage with adaptive_basis (capped at 1 GiB) | 16777216
ff.batch | bool  |  batch small-field critical pairs using sparse modular elimination | true
ff.bit_bounds | bool  |  propagate Boolean digits using no-wrap signed interval bounds | true
ff.bit_propagation | bool  |  repeat no-wrap bit-sum propagation after algebraic elimination | true
ff.boolean_split | bool  |  expose Boolean field domains to SAT (may change branching substantially) | false
ff.bounded_elimination | bool  |  retain nonlinear definitions when substitution predicts polynomial growth | false
ff.bv_fallback_limit | unsigned int  |  give up (unknown) instead of bit-blasting a field when the estimated size of the exact BV fallback (bits, plus width^2 per nonlinear product) exceeds this (0 = no limit) | 0
ff.compact_encoding | bool  |  retain compact definitions when polynomial expansion would grow | true
ff.compact_matrix | bool  |  use packed sparse matrix rows and smaller critical-pair batches | false
ff.compact_retry | bool  |  retry the algebra tactic with compact definitions after an encoding size limit | true
ff.disjunctive_bits | bool  |  rewrite disjunctive Boolean field domains as polynomial equations | true
ff.div_masks | bool  |  filter reducer divisibility tests using support masks | false
ff.f4 | bool  |  use the fixed-width F4 backend with zero-dimensional model construction | true
ff.f4_budget | unsigned int  |  F4 work units allowed per unit of ff.max_steps | 40
ff.f4_max_quotient | unsigned int  |  largest quotient-ring dimension explored by F4 model construction | 1024
ff.f4_short_budget | unsigned int  |  F4 work units per unit of ff.max_steps on circuit-like systems (many Boolean variables) | 1
ff.f4_slice | unsigned int  |  random x = r slices tried per level on positive-dimensional ideals in F4 model construction (SAT only) | 4
ff.f4_value_split | bool  |  in F4 model construction over small fields, enumerate the values of a free variable | false
ff.factor_split | bool  |  case-split equations whose monomials share a common symbolic factor, generalizing the literal top-level product-is-zero rule (may change branching substantially) | true
ff.fused_reduction | bool  |  add scalar reducer multiples directly without temporary polynomials | false
ff.geobucket | bool  |  accumulate scalar polynomial reductions in geometric buckets | false
ff.gm_pairs | bool  |  install critical pairs using minimal lcm and strict chain criteria | true
ff.lazy_matrix | bool  |  retain matrix reducers as basis references and monomial multipliers | false
ff.linear_split | bool  |  exchange bounded linear and nonlinear basis consequences before elimination | false
ff.max_factor_splits | unsigned int  |  maximum factor-split clauses emitted in one SMT search (0 disables factor splitting) | 4
ff.max_steps | unsigned int  |  maximum native finite-field algebra operations before exact BV fallback | 2000000
ff.max_terms | unsigned int  |  maximum terms in an expanded finite-field polynomial | 4096
ff.model_search | bool  |  derive bounded quotient minimal polynomials and diversify witness probes | true
ff.quotient_field | bool  |  adjoin bounded quotient reductions of finite-field Frobenius axioms | false
ff.root_completion | bool  |  derive bounded quotient minimal polynomials without extra witness probes | false
ff.root_split | bool  |  emit bounded finite-field factor and square-root case splits | true
ff.small_coefficients | bool  |  use exact machine arithmetic for small-field polynomial coefficients | false
ff.sparse_matrix_reducers | bool  |  prefer fewer-term basis rows during matrix symbolic preprocessing | false
ff.sparse_witness | bool  |  try bounded univariate slices for underdetermined systems | true
ff.sugar_pairs | bool  |  rank critical pairs by propagated sugar degree in all field sizes | true
ff.tiny | bool  |  complete finite-domain search with forward checking over fields with p &lt; 64 | true
ff.tiny_budget | unsigned int  |  tiny-field search work units per unit of ff.max_steps | 200
ff.unique | bool  |  bounded uniqueness propagation before field solving | true
ff.unique_depth | unsigned int  |  maximum Boolean split depth in uniqueness search (capped at 64) | 16
ff.unique_equalities | bool  |  add derived root equalities after uniqueness propagation | false
ff.unique_nodes | unsigned int  |  maximum nodes in uniqueness search | 50000
ff.unique_work | unsigned int  |  local work allowance for the entire uniqueness attempt | 1000000
finite_set.reuse_witness | bool  |  reuse known distinguishing members instead of introducing finite-set extensionality witnesses (may change branching) | false
ho_matching | bool  |  higher-order matching for quantifier instantiation | false
ho_matching_bound | unsigned int  |  per-problem expansion-step budget of the higher-order matching search; bounds the (undecidable) HO unification to guarantee termination | 10000
ho_qmatcher | bool  |  higher-order matching and term-enumeration quantifier engine | false
induction | bool  |  enable generation of induction lemmas | false
lemma_gc_strategy | unsigned int  |  lemma garbage collection strategy: 0 - fixed, 1 - geometric, 2 - at restart, 3 - none | 0
logic | symbol  |  logic used to setup the SMT solver |
macro_finder | bool  |  try to find universally quantified formulas that can be viewed as macros | false
max_conflicts | unsigned int  |  maximum number of conflicts before giving up. | 4294967295
mbqi | bool  |  model based quantifier instantiation (MBQI) | true
mbqi.force_template | unsigned int  |  some quantifiers can be used as templates for building interpretations for functions. Z3 uses heuristics to decide whether a quantifier will be used as a template or not. Quantifiers with weight &gt;= mbqi.force_template are forced to be used as a template | 10
mbqi.id | string  |  Only use model-based instantiation for quantifiers with id's beginning with string |
mbqi.max_cexs | unsigned int  |  initial maximal number of counterexamples used in MBQI, each counterexample generates a quantifier instantiation | 1
mbqi.max_cexs_incr | unsigned int  |  increment for MBQI_MAX_CEXS, the increment is performed after each round of MBQI | 0
mbqi.max_iterations | unsigned int  |  maximum number of rounds of MBQI | 1000
mbqi.trace | bool  |  generate tracing messages for Model Based Quantifier Instantiation (MBQI). It will display a message before every round of MBQI, and the quantifiers that were not satisfied | false
pb.conflict_frequency | unsigned int  |  conflict frequency for Pseudo-Boolean theory | 1000
pb.learn_complements | bool  |  learn complement literals for Pseudo-Boolean theory | true
phase_caching_off | unsigned int  |  number of conflicts while phase caching is off | 100
phase_caching_on | unsigned int  |  number of conflicts while phase caching is on | 400
phase_selection | unsigned int  |  phase selection heuristic: 0 - always false, 1 - always true, 2 - phase caching, 3 - phase caching conservative, 4 - phase caching conservative 2, 5 - random, 6 - number of occurrences, 7 - theory | 3
propagate_values | bool  |  pre-processing: propagate values | true
pull_nested_quantifiers | bool  |  pre-processing: pull nested quantifiers | false
q.lift_ite | unsigned int  |  0 - don not lift non-ground if-then-else, 1 - use conservative ite lifting, 2 - use full lifting of if-then-else under quantifiers | 0
q.lite | bool  |  Use cheap quantifier elimination during pre-processing | false
qi.cost | string  |  expression specifying what is the cost of a given quantifier instantiation | (+ weight generation)
qi.eager_threshold | double  |  threshold for eager quantifier instantiation | 10.0
qi.lazy_threshold | double  |  threshold for lazy quantifier instantiation | 20.0
qi.max_instances | unsigned int  |  maximum number of quantifier instantiations | 4294967295
qi.max_multi_patterns | unsigned int  |  specify the number of extra multi patterns | 0
qi.max_persistent_instances | unsigned int  |  maximal number of pattern-based quantifier instances re-asserted on a re-search when qi.persist_instances is set | 1000
qi.persist_instances | bool  |  re-assert the quantifier instances produced by model-based instantiation (and up to qi.max_persistent_instances pattern-based ones) at base level when a theory requests a re-search, e.g. after a recursive function unfolding depth increase | false
qi.profile | bool  |  profile quantifier instantiation | false
qi.profile_freq | unsigned int  |  how frequent results are reported by qi.profile | 4294967295
qi.quick_checker | unsigned int  |  specify quick checker mode, 0 - no quick checker, 1 - using unsat instances, 2 - using both unsat and no-sat instances | 0
qi.update_generation | bool  |  lower the generation of an already-internalized term when it is re-internalized at a lower generation (e.g., by a quantifier instantiation). when false, a term keeps the generation assigned at its first internalization | true
qsat_use_qel | bool  |  Use QEL for lite quantifier elimination and model-based projection in QSAT | true
quasi_macros | bool  |  try to find universally quantified formulas that are quasi-macros | false
random_seed | unsigned int  |  random seed for the smt solver | 0
recfun_finder | bool  |  detect (mutually) recursive function definitions among universally quantified axioms of the form (forall X (= (f X) body)) and register them as recursive function definitions | false
refine_inj_axioms | bool  |  pre-processing: refine injectivity axioms | true
relevancy | unsigned int  |  relevancy propagation heuristic: 0 - disabled, 1 - relevancy is tracked by only affects quantifier instantiation, 2 - relevancy is tracked, and an atom is only asserted if it is relevant | 2
restart.max | unsigned int  |  maximal number of restarts. | 4294967295
restart_factor | double  |  when using geometric (or inner-outer-geometric) progression of restarts, it specifies the constant used to multiply the current restart threshold | 1.1
restart_strategy | unsigned int  |  0 - geometric, 1 - inner-outer-geometric, 2 - luby, 3 - fixed, 4 - arithmetic | 1
restricted_quasi_macros | bool  |  try to find universally quantified formulas that are restricted quasi-macros | false
seq.block_compression | unsigned int  |  nseq: split a variable against a whole character block at once; 0 means unlimited | 0
seq.eq_approx | bool  |  nseq: enable eq_approx_split (c3's opt-in rule) | false
seq.mem_monadic_endgame | bool  |  nseq: use seq_monadic with ambient length bounds as the end-game witness solver | false
seq.mem_parikh | bool  |  nseq: enable mem_parikh_split (c3's Parikh feasibility check) | false
seq.monadic_leaf | bool  |  nseq: enable mem_leaf_split, the whole-language monadic decision over plain regex memberships | true
seq.monadic_leaf_budget | unsigned int  |  nseq: work budget for mem_leaf_split's per-node ask | 300000
seq.monadic_leaf_budget_root | unsigned int  |  nseq: work budget for mem_leaf_split's root-only ask | 50000
seq.monadic_leaf_root | bool  |  nseq: run one refutation-only mem_leaf_split ask at the search root | true
seq.monadic_leaf_root_period | unsigned int  |  nseq: while equations are pending, retry the root-only mem_leaf_split ask every N split() visits (0 = ask once only) | 64
seq.power_trichotomy | bool  |  nseq: enable decomposition of power terms based on each other | true
seq.regex_budget | unsigned int  |  work budget (search nodes and product expansions) for a single decision of the monadic regular-expression solver, after which it gives up. A budget of 0 makes it give up immediately | 1000000
seq.regex_orientation | symbol  |  direction the monadic regular-expression solver reads memberships in. options are: 'forward', 'reversed' (solve rev(t) in rev(R), which is equisatisfiable and can have a far smaller derivative automaton), 'retry' (read forwards and, if the search runs out of budget, read the same decision backwards) | retry
seq.regex_precheck | bool  |  nseq: incremental single-variable regex-intersection feasibility check | true
seq.regex_split | unsigned int  |  maximum refinement rounds the monadic regular-expression solver spends decomposing a membership in an intersection of regexes, once reading the decision in both directions has run out of budget. Each round decides a relaxation that keeps only some of the intersected regexes: a relaxation that is unsatisfiable refutes the original, and a model accepted by every dropped regex satisfies it. 0 disables the decomposition | 10
seq.regex_transition_mode | symbol  |  transition mode of the monadic regular-expression solver. options are: 'light-ant' (split derivative targets over top-level unions), 'brz' (keep derivative targets in Brzozowski normal form) | light-ant
seq.regular | bool  |  nseq: group regular string observations and take exact preimages before general rewriting | true
seq.regular_max_steps | unsigned int  |  nseq: work limit for transactional grouped regular preprocessing | 100000
sls.enable | bool  |  enable sls co-processor with SMT engine | false
sls.parallel | bool  |  use sls co-processor in parallel or sequential with SMT engine | true
solve_eqs | bool  |  pre-processing: solve equalities | true
solve_eqs.linear | bool  |  allow only linear substitutions where a variable is replaced by a term having at most one non-constant argument | false
solve_eqs.non_ground | bool  |  pre-processing: solve equalities. Allow eliminating variables by non-ground solutions which can break behavior for model evaluation. | true
string_solver | symbol  |  string/sequence solver: nseq (also seq or auto), empty, char, or none | nseq
term_enumeration | bool  |  use term enumeration to populate instantiation sets for higher-order variables during model-based quantifier instantiation | false
theory_aware_branching | bool  |  Allow the context to use extra information from theory solvers regarding literal branching prioritization. | false
theory_case_split | bool  |  Allow the context to use heuristics involving theory case splits, which are a set of literals of which exactly one can be assigned True. If this option is false, the context will generate extra axioms to enforce this instead. | false
threads | unsigned int  |  maximal number of parallel threads. | 1
threads.cube_frequency | unsigned int  |  frequency for using cubing | 2
threads.max_conflicts | unsigned int  |  maximal number of conflicts between rounds of cubing for parallel SMT | 400
up.persist_clauses | bool  |  replay propagated clauses below the levels they are asserted | false
