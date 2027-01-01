# Hi, I'm Maitri Upadhyay

B.Tech Artificial Intelligence student at NIT Surat (2025–2029). I build research tools where the data has to be right before the results mean anything.

**Interests:** evaluation of AI coding agents · document understanding with LLMs · data quality and verification · reproducible empirical finance

## Research
**[When Permissions Change: Do AI Coding Agents Follow the Latest Rule?](https://github.com/maitriupadhyay03-cell/coding-agent-permission-changes)** (Dec 2026): 24 tasks and 912 planned runs with Codex CLI and Claude Code, with and without enforcement by the operating system. Report, code and results are public.

**Point-in-time equity research platform: Indian mid and small caps** (Jul 2026 – present, private repository)
- Reads financial results from exchange filing PDFs with a vision LLM, every value checked against an independent second source
- Tests for look-ahead bias against real exchange release times
- Reproducible builds: SHA-256 manifests for every input and a 1,000+ entry design log
- Write-ups on LinkedIn: [checking an LLM PDF reader against a second source](https://www.linkedin.com/feed/update/urn:li:activity:7528309964621291520/) · [from a parser bug report to merged xbrlkit fixes](https://www.linkedin.com/feed/update/urn:li:activity:7534142967801012225/) · [why free price APIs break reproducible backtests](https://www.linkedin.com/feed/update/urn:li:activity:7482271291270549504/)

## Open source
- **xbrlkit:** found and reported a silent data-loss bug on Indian NSE filings, fixed by the maintainer in v0.23.0, and I tested the fix ([#111](https://github.com/RoboFinSystems/xbrlkit/issues/111)); then eighteen merged pull requests: re-dating mis-dated XBRL contexts ([#122](https://github.com/RoboFinSystems/xbrlkit/pull/122), released in v0.26.0), Windows portability ([#129](https://github.com/RoboFinSystems/xbrlkit/pull/129), released in v0.26.1), an export-encoding fix and a time limit for a test that could hang ([#131](https://github.com/RoboFinSystems/xbrlkit/pull/131)), a Windows CI job ([#132](https://github.com/RoboFinSystems/xbrlkit/pull/132)), offline loading of Indian NSE results filings through a hash-checked taxonomy registry ([#140](https://github.com/RoboFinSystems/xbrlkit/pull/140), released in v0.27.0), resolving that taxonomy for a filing loaded by URL ([#142](https://github.com/RoboFinSystems/xbrlkit/pull/142), released in v0.27.1), registering NSE's integrated-filing taxonomies ([#146](https://github.com/RoboFinSystems/xbrlkit/pull/146), released in v0.27.2), refusing a load that would leave facts undefined ([#149](https://github.com/RoboFinSystems/xbrlkit/pull/149), released in v0.29.0), a test switch that turns a skipped database-engine test into a failure ([#155](https://github.com/RoboFinSystems/xbrlkit/pull/155)), and keeping segment members that the taxonomy never declares, counted by axis ([#158](https://github.com/RoboFinSystems/xbrlkit/pull/158)). I also found and [reported a bug](https://github.com/RoboFinSystems/xbrlkit/issues/162) that could leave a filing with all its facts undefined. [The fix](https://github.com/RoboFinSystems/xbrlkit/pull/163) (released in v0.30.0) raises a clear error when a taxonomy package points to a missing schema file. Two more followed: undeclared members keep their member role and unreadable members are counted ([#166](https://github.com/RoboFinSystems/xbrlkit/pull/166), released in v0.30.1), and only genuine dimension members are marked as domain members ([#170](https://github.com/RoboFinSystems/xbrlkit/pull/170), released in v0.30.2). On 21 December two more were merged: NSE results and balance sheets are now found as primary statements by their role names ([#174](https://github.com/RoboFinSystems/xbrlkit/pull/174)), and the Tavi export keeps axes and members that sit outside any table ([#175](https://github.com/RoboFinSystems/xbrlkit/pull/175)). On 30 December two more were merged: when one element is the domain of one axis and a member of another, the Tavi export now writes it only once ([#189](https://github.com/RoboFinSystems/xbrlkit/pull/189)), and NSE filings now get their period end and fiscal year from their own facts ([#188](https://github.com/RoboFinSystems/xbrlkit/pull/188), released in v0.33.7).
- **HoloViz Lumen:** four merged pull requests. I found and reported that the AI evaluation checks accepted wrong numeric answers, for example 135 when 35 was expected ([#2579](https://github.com/holoviz/lumen/issues/2579)); I fixed the comparison ([#2613](https://github.com/holoviz/lumen/pull/2613)) and brought the fix to the 2.0 branch ([#2646](https://github.com/holoviz/lumen/pull/2646)). I also found and reported a month filter that returned 10 instead of 30 for January ([#2634](https://github.com/holoviz/lumen/issues/2634)); my fix is merged with changes by the maintainer ([#2647](https://github.com/holoviz/lumen/pull/2647)). I also found and reported that date filters inside And dropped January without an error ([#2725](https://github.com/holoviz/lumen/issues/2725)); my fix is merged, with a small follow-up by the maintainer ([#2726](https://github.com/holoviz/lumen/pull/2726)).
- **Darnit:** added a test case showing that one check step passes a workflow with write access on 13 permission scopes; the project's report now counts this false PASS ([#1250](https://github.com/darnitdevorg/darnit/pull/1250), merged)
- **TheAlgorithms/Python:** fixed the comparison in the treap `split()` ([#14762](https://github.com/TheAlgorithms/Python/pull/14762), merged)
- **VirtualiZarr:** added an `nrefs()` method to the dataset accessor ([#1029](https://github.com/zarr-developers/VirtualiZarr/pull/1029), merged)
- **Terminal-Arcade:** added a dungeon door game ([#52](https://github.com/Yugo206/Terminal-Arcade/pull/52), merged)
- **DepGraph** (team project with classmates): authentication, users and teams; dependency graph and analytics; an index benchmark ([3 merged PRs](https://github.com/HemaAkshita-code/DepGraph/pulls?q=is%3Apr+author%3Amaitriupadhyay03-cell))

## Course projects
- [NexaBank](https://github.com/maitriupadhyay03-cell/Banking-System): Flask + SQLite banking web app (DBMS course) with triggers, a view and ACID transfers
- [Smart Parking System](https://github.com/maitriupadhyay03-cell/Smart-Parking-System): Java Swing + SQLite (JDBC), using the Singleton, Factory and Strategy patterns
- [University Management System](https://github.com/maitriupadhyay03-cell/University-Management-System): Java terminal app with role-based access for four user types

## Skills
Python · SQL · pandas/NumPy · SQLite · MySQL · XBRL · LLM APIs · pytest · Git · C++ · Java · C

Member of Nexus (technical club, NIT Surat). Open to research internships in AI/ML, document understanding and quantitative finance.

<!-- last-updated: 2027-01-01T07:58:35Z -->
