## Open Source Bug Reports (Resolved Upstream)

Confirmed bug reports verified with minimal reproducers and resolved upstream by project maintainers:

| Project | Issue | Summary |
| --- | --- | --- |
| **SQLAlchemy** | [sqlalchemy/sqlalchemy#13910](https://github.com/sqlalchemy/sqlalchemy/issues/13910) | `URL.set(port=...)` left `port` as `str` instead of converting to `int` (`_assert_replace()` discarded `_assert_port()` return value) |
| **Playwright** | [microsoft/playwright-python#3459](https://github.com/microsoft/playwright-python/issues/3459) | Consecutive quotes in regex locators were not escaped properly (core fix in [microsoft/playwright#45227](https://github.com/microsoft/playwright/pull/45227)) |
| **MLflow** | [mlflow/mlflow#29733](https://github.com/mlflow/mlflow/issues/29733) | `dbfs_hdfs_uri_to_fuse_path` rejected valid unnormalized absolute POSIX paths (e.g., trailing slashes or `/./`) because it checked `dbfs_uri == posixpath.abspath(dbfs_uri)` (fix in [mlflow/mlflow#29734](https://github.com/mlflow/mlflow/pull/29734)) |


## Formalized Mathematics (Lean 4)

- **Formal Conjectures / Mathlib (v4.36.0)**: **71** audited public repositories with passing CI (**7** registered on Palomar)
- **Open pull requests**: **8** (`formal-conjectures` × 6, `formal-papers`, `formal-papers-1600s`)
- **OEIS (pure Lean 4, no Mathlib)**: **100** proofs, **17** disproofs (13 substantive, 4 small-n/boundary), and **1** standalone proof (`oeis-a351933-proof`)

### Palomar Registry (Registered)

| Repository | Topic | Palomar Entry | Upstream PR |
| --- | --- | --- | --- |
| [wowii-180-bipartite](https://github.com/nakanoh/wowii-180-bipartite) | Written on the Wall II, Conjecture 180 for bipartite graphs and trees | [PALOMAR-2027-01-01-000167](https://palomar-registry.org/entry.html?id=PALOMAR-2027-01-01-000167&version=1) | [formal-conjectures#13412](https://github.com/google-deepmind/formal-conjectures/pull/13412) |
| [wowii-183](https://github.com/nakanoh/wowii-183) | Written on the Wall II, Conjecture 183 | [PALOMAR-2027-01-01-000168](https://palomar-registry.org/entry.html?id=PALOMAR-2027-01-01-000168&version=1) | — |
| [green-open-problems-lean](https://github.com/nakanoh/green-open-problems-lean) (`green50`) | Green’s Problem 50 for downsets | [PALOMAR-2027-01-01-000169](https://palomar-registry.org/entry.html?id=PALOMAR-2027-01-01-000169&version=1) | [formal-conjectures#13418](https://github.com/google-deepmind/formal-conjectures/pull/13418) |
| [kourovka-17-118-sharp-bound](https://github.com/nakanoh/kourovka-17-118-sharp-bound) | Kourovka 17.118 for finite p-groups of nilpotency class at most p | [PALOMAR-2027-01-01-000170](https://palomar-registry.org/entry.html?id=PALOMAR-2027-01-01-000170&version=1) | [formal-conjectures#13426](https://github.com/google-deepmind/formal-conjectures/pull/13426) |
| [green-74-dim4-order](https://github.com/nakanoh/green-74-dim4-order) | Green’s Problem 74 (dimension-four order of growth) | [PALOMAR-2027-01-02-000062](https://palomar-registry.org/entry.html?id=PALOMAR-2027-01-02-000062&version=1) | [formal-conjectures#13462](https://github.com/google-deepmind/formal-conjectures/pull/13462) |
| [gtz-rank3-bound](https://github.com/nakanoh/gtz-rank3-bound) | Goreinov–Tyrtyshnikov–Zamarashkin submatrix inverse-norm bounds (ranks 3–6) | [PALOMAR-2027-01-02-000063](https://palomar-registry.org/entry.html?id=PALOMAR-2027-01-02-000063&version=1) | [formal-conjectures#13463](https://github.com/google-deepmind/formal-conjectures/pull/13463) |
| [stinson1984-td46](https://github.com/nakanoh/stinson1984-td46) | Non-existence of TD(4, 6) and orthogonal Latin squares of order 6 (Stinson 1984) | [PALOMAR-2027-01-02-000064](https://palomar-registry.org/entry.html?id=PALOMAR-2027-01-02-000064&version=1) | [formal-conjectures#13461](https://github.com/google-deepmind/formal-conjectures/pull/13461) |

### Open pull requests (Formal Papers)

- [google-deepmind/formal-papers#226](https://github.com/google-deepmind/formal-papers/pull/226) — Zaharescu’s uniform quadratic bound (1995)
- [google-deepmind/formal-papers-1600s#1](https://github.com/google-deepmind/formal-papers-1600s/pull/1) — Newton’s problems on the brachistochrone and power sums (1697)

### Selected public repositories with passing CI

Below are 27 selected audited, CI-green repositories (in addition to the 7 Palomar-registered repositories above and 37 other CI-green repositories).

| Repository | Formalized result |
| --- | --- |
| [busy-beaver-l5-4run-exact](https://github.com/nakanoh/busy-beaver-l5-4run-exact) | Exact formula for $S_2(n, 4)$ for all $n \ge 1$ (self-contained, explicit) |
| [piltz-l5-explicit-bounds](https://github.com/nakanoh/piltz-l5-explicit-bounds) | Unconditional initial-interval and global logarithmic bounds (with conditional full extension) for the Piltz divisor problem |
| [eds-l5-exact-classification](https://github.com/nakanoh/eds-l5-exact-classification) | Unconditional partial exact classification (983 / 4,096 cases) |
| [cereceda-l5-exact-diameter](https://github.com/nakanoh/cereceda-l5-exact-diameter) | Exact diameter bounds related to Cereceda’s conjecture for $r = 1, 2, \ge 3$ and all $n \ge 5$ |
| [froberg-l5-linear-threshold](https://github.com/nakanoh/froberg-l5-linear-threshold) | Partial explicit threshold and prime-characteristic gap results related to Fröberg’s conjecture |
| [eternal-domination-l5-exact](https://github.com/nakanoh/eternal-domination-l5-exact) | Exact eternal domination number $e(B_{k,1} \square C_5) = 13k$ |
| [busy-beaver-l4-reversal-bounds](https://github.com/nakanoh/busy-beaver-l4-reversal-bounds) | Reversal bounds related to the Busy Beaver problem |
| [piltz-l4-explicit-bounds](https://github.com/nakanoh/piltz-l4-explicit-bounds) | Explicit bounds for the Piltz divisor problem |
| [feit-thompson-l4-descent-bounds](https://github.com/nakanoh/feit-thompson-l4-descent-bounds) | Descent bounds related to the Feit–Thompson conjecture |
| [nakai-l4-finite-linear-quotients](https://github.com/nakanoh/nakai-l4-finite-linear-quotients) | Partial formalization of finite linear quotient obstructions and binary dihedral exact length formulas related to the Nakai conjecture (83 theorems; Hilbert identity assumption explicit) |
| [hajos-l4-blowup-bounds](https://github.com/nakanoh/hajos-l4-blowup-bounds) | Blow-up bounds related to Hajós’s conjecture |
| [brauer-kb-l4-dihedral-threshold](https://github.com/nakanoh/brauer-kb-l4-dihedral-threshold) | Dihedral threshold bounds related to Brauer’s $k(B)$ problem |
| [multimahler-directed-walk-bounds](https://github.com/nakanoh/multimahler-directed-walk-bounds) | Directed walk bounds related to multi-Mahler measures |
| [agrawal-congruence-exponents](https://github.com/nakanoh/agrawal-congruence-exponents) | Congruence exponent bounds related to Agrawal’s conjecture |
| [ratdist-conic-obstructions](https://github.com/nakanoh/ratdist-conic-obstructions) | Conic obstruction results related to the rational distance problem |
| [pebbling-minimal-obstructions](https://github.com/nakanoh/pebbling-minimal-obstructions) | Minimal obstruction results related to graph pebbling |
| [akr-decision-tree-bounds](https://github.com/nakanoh/akr-decision-tree-bounds) | Exact decision tree bounds for 4-vertex / threshold-2 cases and boundary results |
| [invsubsp-hyperinvariant-bounds](https://github.com/nakanoh/invsubsp-hyperinvariant-bounds) | Self-contained explicit power bounds related to hyperinvariant subspaces (18 theorems) |
| [balanced-primes-finite-windows](https://github.com/nakanoh/balanced-primes-finite-windows) | Finite window forcing thresholds and local admissibility results for balanced primes (25 theorems) |
| [buchi5-omega6-bound](https://github.com/nakanoh/buchi5-omega6-bound) | Büchi’s problem bounds for $\omega(b) \ge 6$ (4/21 bound) |
| [total-coloring-cycle-powers-asymptotic](https://github.com/nakanoh/total-coloring-cycle-powers-asymptotic) | Asymptotic total coloring bounds for cycle powers (all $k \ge K^*$) |
| [cohen-lenstra-weight-ranks](https://github.com/nakanoh/cohen-lenstra-weight-ranks) | Weight and rank results related to Cohen–Lenstra heuristics |
| [agoh-giuga-weak-count-bound](https://github.com/nakanoh/agoh-giuga-weak-count-bound) | Weak count bounds related to the Agoh–Giuga conjecture |
| [odd-perfect-p10-3-bound](https://github.com/nakanoh/odd-perfect-p10-3-bound) | Conditional explicit lower bound ($b > 2.3 \times 10^{24}$) and composite-count results related to odd perfect numbers |
| [dedekind-m10-mod-2520](https://github.com/nakanoh/dedekind-m10-mod-2520) | Congruence results for the Dedekind number $M(10) \bmod 2520$ |
| [finite-lattice-distributive-index](https://github.com/nakanoh/finite-lattice-distributive-index) | Distributive index bounds $2^h 3^{n-h}$ for finite lattices |
| [leinster-group-odd-orders](https://github.com/nakanoh/leinster-group-odd-orders) | Odd-order constraints for Leinster groups (9-digit range) |
| *+ 37 other repositories* | *Additional audited, CI-green Formal Conjectures repositories* |

### OEIS (pure Lean 4, no Mathlib)

- [oeis-lean4-proofs](https://github.com/nakanoh/oeis-lean4-proofs) — 100 proofs
- [oeis-lean4-disproofs](https://github.com/nakanoh/oeis-lean4-disproofs) — 17 disproofs (13 substantive, 4 small-n/boundary)
- [oeis-a351933-proof](https://github.com/nakanoh/oeis-a351933-proof) — Standalone proof for OEIS A351933
### ✏ Available as a Docs-Only Typo-Fix Collaborator  
Even small typo fixes can take up valuable time for maintainers—I completely understand that.  
If your project could use some help cleaning up documentation or comments, I'd be happy to support.

So far, I’ve been contributing on a PR basis proactively,  
but I'd also be open to helping more consistently—  
for example, as a **docs-only collaborator focused on typo corrections and minor language improvements**.

Of course, I understand that collaborator access comes with a level of trust.  
If there’s something specific you’d like me to take a look at, feel free to mention me on GitHub,  
and I’ll gladly review it. Please feel free to reach out anytime!
### 👋 Working towards becoming an OSS contributor  
I started by fixing typos and have been learning how to contribute step by step.

🔹 **Typo Fixes – PRs merged or approved (awaiting merge):**  
- [Next.js #80181](https://github.com/vercel/next.js/pull/80181)  (`them` → `it`)  
- [Tailwind CSS #18227](https://github.com/tailwindlabs/tailwindcss/pull/18227), [#18223](https://github.com/tailwindlabs/tailwindcss/pull/18223)   (`a arbitrary` → `an arbitrary`) / (`a the` → `the`)  
- [PyTorch #155301](https://github.com/pytorch/pytorch/pull/155301)  (`intialize` → `initialize`)  
- [LangChain #31509](https://github.com/langchain-ai/langchain/pull/31509)  (`practicies` → `practices`)  
- [Scrapy #6875](https://github.com/scrapy/scrapy/pull/6875)  (`a argument` → `an argument`)  
- [Chart.js #12084](https://github.com/chartjs/Chart.js/pull/12084)  (`an segment` → `a segment`)  
- [Matplotlib #30151](https://github.com/matplotlib/matplotlib/pull/30151)  (`them scale them` → `then scale them`)  
- [XGBoost #11503](https://github.com/dmlc/xgboost/pull/11503)   (`a open` → `an open`) / (`Committers comes` → `Committers come`)  
- [Flutter #170206](https://github.com/flutter/flutter/pull/170206) (`disabeling` → `disabling`)  
- [Django #19537](https://github.com/django/django/pull/19537) (`Geodjango` → `GeoDjango`)  
- [Gensim #3613](https://github.com/piskvorky/gensim/pull/3613) (`Replaceed` → `Replaced`) 

🔍 **Insights from 13 typo cases:**  
- **Types of mistakes**  
  - Incorrect articles (e.g., `a` → `an`, `an` → `a`, `a the` → `the`): **5 cases (38.5%)**  
  - Spelling errors (e.g., `practicies` → `practices`, `intialize` → `initialize`, `disabeling` → `disabling`, `Replaceed` → `Replaced`, `them` → `then`): **5 cases (38.5%)**  
  - Subject-verb agreement (e.g., `Committers comes` → `Committers come`): **1 case (7.7%)**  
  - Pronoun misuse (e.g., `them` → `it`): **1 case (7.7%)**  
  - Capitalization inconsistency (e.g., `Geodjango` → `GeoDjango`): **1 case (7.7%)**

- **Where typos appeared**  
  - Markdown files (README, SECURITY.md, CONTRIBUTORS.md, CHANGELOG.md): **4 cases (30.8%)**  
  - TypeScript files (tests, compatibility code): **3 cases (23.1%)**  
  - Python files (comments, docstrings, test files): **3 cases (23.1%)**  
  - JavaScript files (plugin logic): **1 case (7.7%)**  
  - YAML config files: **1 case (7.7%)**  
  - Test scripts (GeoDjango-specific): **1 case (7.7%)**

🧠 Initially, I assumed that spelling errors would be the most common type of typo.  
However, it turns out that **incorrect articles (a/an/the)** were the most frequent.  
These subtle grammatical mistakes often **slip through standard Linters and CI checks**,  
so I'm interested in researching this area further—and hopefully building tools to help catch these kinds of issues.  
Also, I’ve noticed that **spelling errors often occur in words that contain the letter “i”**—this might be an interesting pattern worth exploring!

💡 Analyzing these patterns can help improve review and CI processes.  
Next, I’m planning to take on flaky test fixes and contribute more actively.

🛠 Building tools for reviewers:
https://github.com/nakanoh/github-merge-analytics
I'm also developing OSS tools to help reviewers and maintainers. Currently working on github-merge-analytics — a CI tool that generates merge count visualizations just by specifying a URL. This helps track project activity and contribution patterns over time.
<img width="1230" alt="daily_merge_count" src="https://github.com/user-attachments/assets/00f024e9-96fd-4a6f-bce7-04f602da16ca" />
