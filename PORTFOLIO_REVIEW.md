# KUBERA — reviewer quick path

This page is the shortest technical route through the portfolio.

**Flagship:** KUBERA AGENT OS is the primary public engineering system. Other KUBERA projects demonstrate supporting capabilities or applied verticals.

See [PORTFOLIO_MAP.md](PORTFOLIO_MAP.md) for the complete classification of flagship, supporting, legacy and external/reference repositories.

## Featured products and systems

Practical products, working demonstrations and research prototypes. Each project is labelled by its current delivery stage; a public demo does not imply a production service.

### Featured products

<table>
<tr>
<td width="50%" valign="top">
<a href="https://kubera-geoai.pages.dev"><img src="https://raw.githubusercontent.com/kubera-lab/kubera-geoai/main/docs/screenshots/01-map.jpg" alt="KUBERA GEO SI map-based property intelligence demo" width="100%"></a>
<h3>🏡 KUBERA GEO SI</h3>
<p><b>Live demo · UK PropTech / GeoAI</b></p>
<p>Evidence-first property intelligence for estate agents. Official open data, source-linked property facts, EPC and flood context, and material-information checks. Pilot: Mitcham, CR4.</p>
<p><a href="https://kubera-geoai.pages.dev">Live demo</a> · <a href="https://github.com/kubera-lab/kubera-geoai">Public code</a></p>
</td>
<td width="50%" valign="top">
<a href="https://kubera-claude-academy.pages.dev"><img src="https://raw.githubusercontent.com/kubera-lab/kubera-claude-academy/main/docs/screenshots/csv-auditor.png" alt="KUBERA Claude Academy interactive CSV data quality lab" width="100%"></a>
<h3>🎓 KUBERA Claude Academy</h3>
<p><b>Live learning platform · AI / Data Quality</b></p>
<p>Free, hands-on bilingual learning with interactive exercises, automated checks and practical portfolio projects. Includes data quality, SQL and geospatial validation labs.</p>
<p><a href="https://kubera-claude-academy.pages.dev">Try the academy</a> · <a href="https://github.com/kubera-lab/kubera-claude-academy">Public code</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>🏭 RIDGE Factory AI</h3>
<p><b>Public demo · Private business pilot</b></p>
<p>A practical workflow demonstration for furniture manufacturing: job passports, quotations, operations and production visibility. The client implementation and its source remain private.</p>
<p><a href="https://ridgefactory.pages.dev">View demo</a></p>
</td>
<td width="50%" valign="top">
<h3>🧠 KUBERA AI Academy</h3>
<p><b>Public learning prototype</b></p>
<p>A separate self-paced curriculum exploring AI fundamentals, agents, automation, SQL, data quality and official open data. Not presented as a deployed live service.</p>
<p><a href="https://github.com/kubera-lab/kubera-ai-academy">Explore public code</a></p>
</td>
</tr>
</table>

### Engineering systems and research

| Project | What it demonstrates | Stage / access |
| :--- | :--- | :--- |
| **[KUBERA AGENT OS](kubera-lab/agent-os/)** | Bounded agent workflows, approvals, testable actions and human oversight | Public reference implementation |
| **KUBERA MCP + Control Center** | Local coordination between AI assistants, task hand-offs, Ollama models and a read-only operations dashboard | Local-only internal system; code private |
| **KUBERA AI Intelligence** | Structured technical research, source tracking, knowledge retrieval and periodic analysis | Internal research system; data and code private |
| **[KUBERA TAO LAB](kubera-lab/kubera-tao-lab/)** | Disciplined machine-learning evaluation, reproducibility and robustness | Research |
| **[KUBERA Real Estate OS](kubera-lab/real-estate-os/)** | A wider concept for connected estate-agency operations | Product concept |
| **[KUBERA Tender Intelligence](kubera-lab/tender-intelligence/)** | Evidence-based research into public-procurement opportunities | Reference prototype |

> **Public versus private:** Public source links appear only for public repositories. Internal systems are shown as project summaries, without private source code, operational endpoints, credentials or customer data.


---

## 1. KUBERA AGENT OS — control and assurance

Start with [KUBERA AGENT OS](kubera-lab/agent-os/).

Verified current evidence: **173 tests passed** on Python 3.11–3.13 and **89% source branch coverage**.

Look for:
- bounded capabilities rather than unrestricted agents;
- evidence and approval gates;
- idempotency/replay handling;
- explicit failure states;
- safe demo and automated tests;
- Python 3.11–3.13 CI and coverage floor.

## 2. KUBERA TAO LAB — ML evaluation discipline

Open [KUBERA TAO LAB](kubera-lab/kubera-tao-lab/).

Look for:
- temporal train/validation/test separation;
- validation-locked selection;
- strict unseen-property testing;
- leakage controls;
- explicit reporting of weak segments;
- private implementation with a public evidence dossier.

## 3. KUBERA Real Estate OS — product architecture

Open [KUBERA Real Estate OS](kubera-lab/real-estate-os/).

Verified current core evidence: **3/3 tests passed** on Python 3.11/3.12; current private CI succeeded.

Look for:
- product/system decomposition;
- multi-tenant and governance requirements;
- explicit separation between implemented work and planned capability;
- no production claim without authenticated integration and verification.

## 4. Applied evidence

- [Tender Intelligence](kubera-lab/tender-intelligence/) — deterministic UK procurement qualification, provenance and DRAFT_ONLY output; current CI: **16 tests passed** on Python 3.11–3.13.
- [MCP Lab](kubera-lab/mcp-lab/) — bounded reusable capability servers plus deny-by-default gateway policy.
- [Council AI Service Finder](research/council-ai-service-finder/eval/v0.1/) — deterministic resident-language retrieval evaluation.
- [Community Compass](kubera-lab/dzambala-community-compass/) — provenance-oriented local event/service discovery.

## Portfolio principle

The portfolio intentionally distinguishes **implemented**, **tested**, **private**, **prototype**, and **planned** work. Evidence is preferred over inflated claims.


## Portfolio structure

- **Flagship:** KUBERA AGENT OS.
- **Supporting engineering:** TAO LAB, Real Estate OS, MCP LAB and applied evidence systems.
- **Supporting libraries/content:** prompts, migration templates, playbooks and learning materials.
- **Legacy:** historical repositories kept for context, not current product claims.
- **External/reference:** upstream or third-party code used for study/domain exposure; not presented as original KUBERA products.


For the consolidated verification table, see [EVIDENCE_MATRIX.md](EVIDENCE_MATRIX.md).
