## Open Source Bug Reports (Resolved Upstream)

Confirmed bug reports verified with minimal reproducers and resolved upstream by project maintainers:

| Project | Issue | Summary |
| --- | --- | --- |
| **SQLAlchemy** | [sqlalchemy/sqlalchemy#13910](https://github.com/sqlalchemy/sqlalchemy/issues/13910) | `URL.set(port=...)` left `port` as `str` instead of converting to `int` (`_assert_replace()` discarded `_assert_port()` return value) |
| **Playwright** | [microsoft/playwright-python#3459](https://github.com/microsoft/playwright-python/issues/3459) | Consecutive quotes in regex locators were not escaped properly (core fix in [microsoft/playwright#45227](https://github.com/microsoft/playwright/pull/45227)) |
| **MLflow** | [mlflow/mlflow#29733](https://github.com/mlflow/mlflow/issues/29733) | `dbfs_hdfs_uri_to_fuse_path` rejected valid unnormalized absolute POSIX paths (e.g., trailing slashes or `/./`) because it checked `dbfs_uri == posixpath.abspath(dbfs_uri)` (fix in [mlflow/mlflow#29734](https://github.com/mlflow/mlflow/pull/29734)) |


## Formalized Mathematics (Lean 4)

- **Formal Conjectures / Mathlib (v4.36.0)**: **61** audited public repositories with passing CI (**10** submitted to Palomar, **51** ready for submission)
- **Open pull requests**: **2** (`formal-papers`, `formal-papers-1600s`)
- **OEIS (pure Lean 4, no Mathlib)**: **100** proofs, **17** disproofs (13 substantive, 4 small-n/boundary), and **1** standalone proof (`oeis-a351933-proof`)

### Public repositories with passing CI

Below are the 16 unsubmitted repositories in the highest-difficulty tier (`wall`, $d \ge 12.2$) and 7 earlier featured repositories (the 17th `wall`-tier repository, `brauer-kb-l4-dihedral-threshold`, is listed under Palomar Registry below).

| Repository | Formalized result |
| --- | --- |
| [busy-beaver-l5-4run-exact](https://github.com/nakanoh/busy-beaver-l5-4run-exact) | Exact formula for $S_2(n, 4)$ for all $n \ge 1$ (self-contained, explicit) |
| [piltz-l5-explicit-bounds](https://github.com/nakanoh/piltz-l5-explicit-bounds) | Unconditional initial-interval and global logarithmic bounds (with conditional full extension) for the Piltz divisor problem |
| [busy-beaver-l4-reversal-bounds](https://github.com/nakanoh/busy-beaver-l4-reversal-bounds) | Reversal bounds related to the Busy Beaver problem (L4) |
| [piltz-l4-explicit-bounds](https://github.com/nakanoh/piltz-l4-explicit-bounds) | Explicit bounds for the Piltz divisor problem (L4) |
| [eds-l5-exact-classification](https://github.com/nakanoh/eds-l5-exact-classification) | Unconditional partial exact classification (983 / 4,096 cases) |
| [feit-thompson-l4-descent-bounds](https://github.com/nakanoh/feit-thompson-l4-descent-bounds) | Descent bounds related to the Feit–Thompson conjecture (L4) |
| [cereceda-l5-exact-diameter](https://github.com/nakanoh/cereceda-l5-exact-diameter) | Exact diameter bounds related to Cereceda’s conjecture for $r = 1, 2, \ge 3$ and all $n \ge 5$ |
| [nakai-l4-finite-linear-quotients](https://github.com/nakanoh/nakai-l4-finite-linear-quotients) | Partial formalization of finite linear quotient obstructions and binary dihedral exact length formulas related to the Nakai conjecture (83 theorems; Hilbert identity assumption explicit) |
| [froberg-l5-linear-threshold](https://github.com/nakanoh/froberg-l5-linear-threshold) | Partial explicit threshold and prime-characteristic gap results related to Fröberg’s conjecture |
| [buchi5-omega6-bound](https://github.com/nakanoh/buchi5-omega6-bound) | Büchi’s problem bounds for $\omega(b) \ge 6$ (4/21 bound, L3) |
| [total-coloring-cycle-powers-asymptotic](https://github.com/nakanoh/total-coloring-cycle-powers-asymptotic) | Asymptotic total coloring bounds for cycle powers (all $k \ge K^*$, L3) |
| [eternal-domination-l5-exact](https://github.com/nakanoh/eternal-domination-l5-exact) | Exact eternal domination number $e(B_{k,1} \square C_5) = 13k$ |
| [hajos-l4-blowup-bounds](https://github.com/nakanoh/hajos-l4-blowup-bounds) | Blow-up bounds related to Hajós’s conjecture (L4) |
| [dedekind-m10-mod-2520](https://github.com/nakanoh/dedekind-m10-mod-2520) | Congruence results for the Dedekind number $M(10) \bmod 2520$ |
| [finite-lattice-distributive-index](https://github.com/nakanoh/finite-lattice-distributive-index) | Distributive index bounds $2^h 3^{n-h}$ for finite lattices |
| [leinster-group-odd-orders](https://github.com/nakanoh/leinster-group-odd-orders) | Odd-order constraints for Leinster groups (9-digit range) |
| [hilbert21-bolibrukh](https://github.com/nakanoh/hilbert21-bolibrukh) | Bolibrukh’s rank-four counterexample to the strong form of Hilbert’s 21st problem for Fuchsian systems |
| [fourier-weight-1261-2000](https://github.com/nakanoh/fourier-weight-1261-2000) | In every dimension, linear threshold functions have Fourier weight of at least 1261/2000 up to degree one |
| [weighing-matrix-196](https://github.com/nakanoh/weighing-matrix-196) | Weighing matrices for all 197 weights at order 196 and 19 weights at order 180 |
| [bailey-stevens-decomposition](https://github.com/nakanoh/bailey-stevens-decomposition) | Existence or nonexistence of tight Hamilton cycle decompositions for all 44 pairs with 5 ≤ n ≤ 12 and 2 ≤ k ≤ n − 2 |
| [eswarathasan-levine-wolstenholme](https://github.com/nakanoh/eswarathasan-levine-wolstenholme) | Every Wolstenholme prime divides the numerators of at least seven harmonic numbers. The bound is sharp. |
| [rado-covering-81-647](https://github.com/nakanoh/rado-covering-81-647) | A lower bound of 81/647 for Radó’s covering problem for axis-parallel squares |
| [newton-brachistochrone-1697](https://github.com/nakanoh/newton-brachistochrone-1697) | Global minimality of the brachistochrone and Newton’s power sum identities (1697) |
| *+ 29 other repositories* | *Additional audited, CI-green Formal Conjectures repositories ready for Palomar submission* |

### Open pull requests

- [google-deepmind/formal-papers#226](https://github.com/google-deepmind/formal-papers/pull/226) — Zaharescu’s uniform quadratic bound (1995)
- [google-deepmind/formal-papers-1600s#1](https://github.com/google-deepmind/formal-papers-1600s/pull/1) — Newton’s problems on the brachistochrone and power sums (1697)

### Palomar Registry

I submitted ten formalizations to the Palomar Registry. Nine are queued for automated review and one (`brauer-kb-l4-dihedral-threshold`) is preparing verification results.

| Repository | Topic |
| --- | --- |
| [wowii-180-bipartite](https://github.com/nakanoh/wowii-180-bipartite) | Written on the Wall II, Conjecture 180 for bipartite graphs and trees |
| [wowii-183](https://github.com/nakanoh/wowii-183) | Written on the Wall II, Conjecture 183 |
| [wowii-177](https://github.com/nakanoh/wowii-177) | Written on the Wall II, Conjecture 177 for trees and complete graphs |
| [green-open-problems-lean](https://github.com/nakanoh/green-open-problems-lean) | Green’s Problem 50 for downsets |
| [green-74-dim4-order](https://github.com/nakanoh/green-74-dim4-order) | Green’s Problem 74 (dimension 4 order) |
| [kourovka-17-118-sharp-bound](https://github.com/nakanoh/kourovka-17-118-sharp-bound) | Kourovka 17.118 for finite p-groups of nilpotency class at most p |
| [erdos-195-growth-bound](https://github.com/nakanoh/erdos-195-growth-bound) | Growth and counting bounds for Erdős Problem 195 |
| [gtz-rank3-bound](https://github.com/nakanoh/gtz-rank3-bound) | Real GTZ bounds for ranks three through six |
| [stinson1984-td46](https://github.com/nakanoh/stinson1984-td46) | Stinson’s 1984 proof that no pair of orthogonal Latin squares of order six exists |
| [brauer-kb-l4-dihedral-threshold](https://github.com/nakanoh/brauer-kb-l4-dihedral-threshold) | Brauer’s k(B) problem, dihedral threshold (L4) |

### OEIS (pure Lean 4, no Mathlib)

- [oeis-lean4-proofs](https://github.com/nakanoh/oeis-lean4-proofs) — 100 proofs
- [oeis-lean4-disproofs](https://github.com/nakanoh/oeis-lean4-disproofs) — 17 disproofs (13 substantive, 4 small-n/boundary)
- [oeis-a351933-proof](https://github.com/nakanoh/oeis-a351933-proof) — Standalone proof for OEIS A351933

---

### ✏️ Available as a Docs-Only Typo-Fix Collaborator  
Even small typo fixes can take up valuable time for maintainers—I completely understand that.  
If your project could use some help cleaning up documentation or comments, I'd be happy to support.

So far, I’ve been contributing on a PR basis proactively,  
but I'd also be open to helping more consistently—  
for example, as a **docs-only collaborator focused on typo corrections and minor language improvements**.

Of course, I understand that collaborator access comes with a level of trust.  
If there’s something specific you’d like me to take a look at, feel free to mention me on GitHub,  
and I’ll gladly review it. Please feel free to reach out anytime!

---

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

🛠️ Building tools for reviewers:
https://github.com/nakanoh/github-merge-analytics
I'm also developing OSS tools to help reviewers and maintainers. Currently working on github-merge-analytics — a CI tool that generates merge count visualizations just by specifying a URL. This helps track project activity and contribution patterns over time.
<img width="1230" alt="daily_merge_count" src="https://github.com/user-attachments/assets/00f024e9-96fd-4a6f-bce7-04f602da16ca" />

