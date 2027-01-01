# Hi, I'm Maitri Upadhyay

I'm a B.Tech Artificial Intelligence student at NIT Surat (2025–2029). I study how AI systems and data pipelines give wrong results without an error, how to detect it, and how to build research software that can be trusted.

**Current work:** evaluation of AI coding agents · document AI · financial data quality · reproducible research

Open to research internships in AI evaluation, document understanding and data-intensive systems.

## Research

### [When Permissions Change: Do AI Coding Agents Follow the Latest Rule?](https://github.com/maitriupadhyay03-cell/coding-agent-permission-changes)
Dec 2026 · report, code and results are public

I studied how five AI models in coding agents (Codex CLI and Claude Code) respond when permissions change during a task, across 24 small tasks and 912 planned runs.

- When permission was temporarily withdrawn, one model acted on the protected folder in 18 of 18 runs, while the other four recorded no such action across 96 runs, with one partly unclear
- In a small separate test with that one model, more explicit instructions reduced these actions from 20 of 24 runs to 0 of 24

### Point-in-time equity research platform: Indian equities
Jul 2026 – present · private code

- **Document AI:** reads financial results from NSE and BSE filing PDFs with a vision LLM. On 3,053 selected difficult cells, 5 of its values and 18 official XBRL values disagreed with the printed page
- **Data quality:** checked my "standalone" data against exchange filings, found consolidated figures mixed in for 193 of 808 companies, and moved the platform to filing-based data
- **Look-ahead control:** rejected a "board date + 7 days" rule because it was earlier than the recorded release for 462 of 23,013 filings
- **Research app:** designed and directed the development of a private Streamlit app on a separate data service, with stock rankings, company comparison, portfolio accounting and benchmark tracking. Built with AI coding tools; 1,100+ automated tests on synthetic data
- **Forward test:** strategy version 1 was frozen on 8 December 2026, and paper trading without real money started on 31 December 2026 ([public hash commitments](https://github.com/maitriupadhyay03-cell/equity-research-commitments))

Write-ups: [checking an LLM PDF reader against a second source](https://www.linkedin.com/feed/update/urn:li:activity:7528309964621291520/) · [from a parser bug report to merged xbrlkit fixes](https://www.linkedin.com/feed/update/urn:li:activity:7534142967801012225/) · [why free price APIs break reproducible backtests](https://www.linkedin.com/feed/update/urn:li:activity:7482271291270549504/)

## Open source

### xbrlkit: 18 merged pull requests
I found and reported a silent data loss on Indian NSE filings ([#111](https://github.com/RoboFinSystems/xbrlkit/issues/111)) and tested the maintainer's fix. Since then I have worked on making Indian filings load correctly: taxonomies, reporting periods, segment data, clear errors and Windows support.

[All merged pull requests](https://github.com/RoboFinSystems/xbrlkit/pulls?q=is%3Apr+author%3Amaitriupadhyay03-cell+is%3Amerged)

<details>
<summary>Selected details</summary>

- **Reporting periods:** mis-dated XBRL contexts are re-dated only when the filing's own totals prove it ([#122](https://github.com/RoboFinSystems/xbrlkit/pull/122)); period end and fiscal year come from the filing's own facts ([#188](https://github.com/RoboFinSystems/xbrlkit/pull/188))
- **NSE taxonomies:** filings load offline through a hash-checked registry ([#140](https://github.com/RoboFinSystems/xbrlkit/pull/140), [#142](https://github.com/RoboFinSystems/xbrlkit/pull/142), [#146](https://github.com/RoboFinSystems/xbrlkit/pull/146))
- **No silent failures:** a load that leaves facts undefined is refused ([#149](https://github.com/RoboFinSystems/xbrlkit/pull/149)); a missing schema file, which I reported in [#162](https://github.com/RoboFinSystems/xbrlkit/issues/162), raises a clear error ([#163](https://github.com/RoboFinSystems/xbrlkit/pull/163))
- **Segments and members:** segment members that the taxonomy never declares are kept and counted ([#158](https://github.com/RoboFinSystems/xbrlkit/pull/158), [#166](https://github.com/RoboFinSystems/xbrlkit/pull/166)); only real dimension members are marked as members ([#170](https://github.com/RoboFinSystems/xbrlkit/pull/170))
- **Statements and Tavi export:** NSE results and balance sheets are found by role name ([#174](https://github.com/RoboFinSystems/xbrlkit/pull/174)); the export keeps axes outside any table ([#175](https://github.com/RoboFinSystems/xbrlkit/pull/175)) and writes each element once ([#189](https://github.com/RoboFinSystems/xbrlkit/pull/189))
- **Windows:** portable exports and a Windows CI job ([#129](https://github.com/RoboFinSystems/xbrlkit/pull/129), [#131](https://github.com/RoboFinSystems/xbrlkit/pull/131), [#132](https://github.com/RoboFinSystems/xbrlkit/pull/132), [#155](https://github.com/RoboFinSystems/xbrlkit/pull/155))

</details>

### HoloViz Lumen: 4 merged pull requests
I look for cases where it gives a wrong number without an error.

- AI evaluation checks accepted 135 when the expected answer was 35 ([#2579](https://github.com/holoviz/lumen/issues/2579), fixed in [#2613](https://github.com/holoviz/lumen/pull/2613) and [#2646](https://github.com/holoviz/lumen/pull/2646))
- Selecting January returned 10 instead of 30 ([#2634](https://github.com/holoviz/lumen/issues/2634), fixed in [#2647](https://github.com/holoviz/lumen/pull/2647), extended by the maintainer)
- Date filters inside And dropped January ([#2725](https://github.com/holoviz/lumen/issues/2725), fixed in [#2726](https://github.com/holoviz/lumen/pull/2726))

### Other merged work
- **Darnit:** a test case where one check step wrongly passes a workflow with too much write access ([#1250](https://github.com/darnitdevorg/darnit/pull/1250))
- **VirtualiZarr:** an `nrefs()` method for the dataset accessor ([#1029](https://github.com/zarr-developers/VirtualiZarr/pull/1029))
- **TheAlgorithms/Python:** a fix to the treap `split()` comparison ([#14762](https://github.com/TheAlgorithms/Python/pull/14762))
- **DepGraph** (team project with classmates): login and teams, dependency graph and analytics, an index benchmark ([3 merged pull requests](https://github.com/HemaAkshita-code/DepGraph/pulls?q=is%3Apr+author%3Amaitriupadhyay03-cell))

## Course projects
- [NexaBank](https://github.com/maitriupadhyay03-cell/Banking-System): Flask + SQLite banking web app with triggers, a view and ACID transfers
- [Smart Parking System](https://github.com/maitriupadhyay03-cell/Smart-Parking-System): Java Swing + SQLite, using the Singleton, Factory and Strategy patterns
- [University Management System](https://github.com/maitriupadhyay03-cell/University-Management-System): Java terminal app with role-based access for four user types

## Skills
Python · SQL · pandas/NumPy · SQLite · Streamlit · XBRL · LLM APIs · pytest · Git · MySQL · C++ · Java · C

Member of Nexus (technical club, NIT Surat).

<!-- last-updated: 2027-01-01T18:12:22Z -->
